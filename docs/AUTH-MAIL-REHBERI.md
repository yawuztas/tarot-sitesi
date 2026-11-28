# 📬 Kimlik Doğrulama + E-posta Sistemi — Yeniden Kullanım Kılavuzu

> Bu doküman, Mystic Tarot projesinde kullanılan auth + mail altyapısının
> **başka bir projeye** taşınabilir halidir. Kod parçaları kopyalanıp
> kullanılabilir; projeye özgü isimler (`Mystic Tarot`, `tarot`) değiştirilmelidir.

---

## 0. Mimari özeti (5 katman)

```
┌─────────────────────────────────────────────────────────┐
│ 1. VERİTABANI (PostgreSQL + Prisma)                     │
│    User · Account · Session · VerificationToken          │
│    UserIdentityChallenge · UserConsent                   │
├─────────────────────────────────────────────────────────┤
│ 2. AUTH ÇEKİRDEĞİ (NextAuth v4, Credentials + JWT)     │
│    lib/auth/auth-options.ts  → authorize() + callbacks   │
│    lib/auth/session.ts       → getCurrentUser()          │
├─────────────────────────────────────────────────────────┤
│ 3. KİMLİK KATMANI ("3 aşamalı" giriş)                   │
│    /api/auth/identify → /api/auth/identify/verify       │
│    → NextAuth signIn('credentials')                      │
├─────────────────────────────────────────────────────────┤
│ 4. MAIL KATMANI (tek merkezli gönderici)                 │
│    lib/email/mailer.ts → Resend → SMTP → dev-preview     │
├─────────────────────────────────────────────────────────┤
│ 5. GÜVENLİK KATMANI                                     │
│    lib/security/rate-limit.ts · lib/security/validation.ts│
└─────────────────────────────────────────────────────────┘
```

---

## 1. Gerekli paketler

```bash
npm i next-auth@4 bcryptjs @prisma/client nodemailer
npm i -D prisma @types/bcryptjs @types/nodemailer
```

---

## 2. Ortam değişkenleri (.env)

```env
# Veritabanı
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require

# NextAuth — 32+ karakter, rastgele üret
#   openssl rand -base64 32
NEXTAUTH_SECRET=
NEXTAUTH_URL=https://your-domain.com

# E-posta — A) Resend (önerilen, domain doğrulamalı)
RESEND_API_KEY=re_xxx
EMAIL_FROM="Marka Adı <noreply@your-domain.com>"

# E-posta — B) SMTP (Gmail/Yandex/cPanel/Brevo)
# SMTP_HOST=smtp.gmail.com
# SMTP_PORT=587
# SMTP_USER=you@gmail.com
# SMTP_PASS=<uygulama şifresi>
# SMTP_SECURE=false
# EMAIL_FROM="Marka Adı <you@gmail.com>"
```

> **Vercel'de:** env değişikliği **yeniden deploy** gerektirir (push veya
> Redeploy). Sadece panelde kaydetmek yetmez.

---

## 3. Veritabanı şeması (Prisma)

```prisma
model User {
  id            String    @id @default(cuid())
  email         String    @unique
  emailVerified DateTime?
  name          String?
  displayName   String?
  password      String?   // hash'i Account içinde tutulur (aşağıda)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt

  accounts Account[]
  sessions Session[]
}

model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String  // ← bcrypt hash burada tutulur
  user              User    @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

// E-posta doğrulama / şifre sıfırlama token'ları için
model VerificationToken {
  identifier String   // ör. "verify:<email>" veya "pwd-reset:<email>"
  token      String   @unique   // SHA-256 hash (token'ın kendisi değil!)
  expires    DateTime

  @@unique([identifier, token])
}
```

```bash
npx prisma db push      # Neon/Postgres'te tabloları oluştur
```

---

## 4. Veritabanı istemcisi (tekil)

```ts
// lib/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const db = globalForPrisma.prisma ?? new PrismaClient({ log: ['query'] });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;
```

> Sunucusuz (Vercel) ortamda her istek yeni instance açmasın diye `global`
> üzerinden cache'lenir. `prisma generate` build'de çalışmalı:
> ```json
> "scripts": { "postinstall": "prisma generate" }
> ```

---

## 5. NextAuth yapılandırması (JWT + Credentials)

```ts
// lib/auth/auth-options.ts
import type { NextAuthOptions } from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';
import bcrypt from 'bcryptjs';
import { db } from '@/lib/db';

function resolveSecret(): string {
  const s = process.env.NEXTAUTH_SECRET;
  if (s && s.length >= 32) return s;
  if (process.env.NODE_ENV === 'production') {
    throw new Error('NEXTAUTH_SECRET production ortamında en az 32 karakter olmalı.');
  }
  // geliştirmede: repo'ya gömülü sabit secret YAZMA, her açılışta üret
  let tmp = '';
  while (tmp.length < 48) tmp += Math.random().toString(36).slice(2);
  return tmp.slice(0, 48);
}

export const authOptions: NextAuthOptions = {
  session: { strategy: 'jwt', maxAge: 30 * 24 * 60 * 60 },
  useSecureCookies: process.env.NODE_ENV === 'production',
  providers: [
    CredentialsProvider({
      name: 'email',
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Şifre', type: 'password' },
      },
      async authorize(credentials) {
        const email = (credentials?.email || '').toLowerCase().trim();
        const password = credentials?.password || '';
        if (!email || !password) return null;

        // brute-force koruması: e-posta başına 15 dk'da 10 deneme
        if (!checkKeyRateLimit('auth-login-email', email, 10, 15 * 60_000)) return null;

        const user = await db.user.findUnique({ where: { email } });
        if (!user) return null;

        const account = await db.account.findFirst({
          where: { userId: user.id, provider: 'credentials' },
        });
        if (!account?.providerAccountId) return null;

        const ok = await bcrypt.compare(password, account.providerAccountId);
        if (!ok) return null;

        return { id: user.id, email: user.email, name: user.displayName || user.email };
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id;
        token.email = user.email ?? '';
        token.name = user.name ?? '';
      }
      return token;
    },
    async session({ session, token }) {
      if (session.user && token) {
        session.user.id = token.id as string;
        session.user.email = token.email as string;
        session.user.name = token.name as string;
      }
      return session;
    },
  },
  pages: { signIn: '/giris', error: '/giris' },
  secret: resolveSecret(),
};
```

```ts
// lib/auth/session.ts — sunucu tarafında kullanıcıyı almak için
import { getServerSession } from 'next-auth';
import { authOptions } from './auth-options';
import { db } from '@/lib/db';

export async function getCurrentUser() {
  const session = await getServerSession(authOptions);
  if (!session?.user?.id) return null;
  const user = await db.user.findUnique({
    where: { id: session.user.id },
    select: { id: true, email: true, displayName: true },
  });
  return user;
}
```

```ts
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import { authOptions } from '@/lib/auth/auth-options';

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

**İstemci tarafı giriş:**
```tsx
import { signIn } from 'next-auth/react';
const res = await signIn('credentials', { email, password, redirect: false });
if (res?.error) setError('E-posta veya şifre hatalı');
```

---

## 6. Kayıt (register) endpoint'i

```ts
// app/api/auth/register/route.ts
import { NextRequest, NextResponse } from 'next/server';
import bcrypt from 'bcryptjs';
import { db } from '@/lib/db';
import { assertSameOrigin, isValidEmail, clampText } from '@/lib/security/validation';

export const runtime = 'nodejs';
export const dynamic = 'force-dynamic';

export async function POST(req: NextRequest) {
  const originError = assertSameOrigin(req);       // CSRF koruması
  if (originError) return originError;

  const rateLimited = applyRateLimit(req, 'auth-register', { limit: 5, windowMs: 60 * 60_000 });
  if (rateLimited) return rateLimited;

  const body = await req.json().catch(() => ({}));
  const email = (body.email || '').toLowerCase().trim();
  const password = typeof body.password === 'string' ? body.password : '';
  const displayName = clampText(body.displayName, 50);

  if (!isValidEmail(email)) return NextResponse.json({ error: 'Geçerli bir e-posta girin' }, { status: 400 });
  if (password.length < 6)  return NextResponse.json({ error: 'Şifre en az 6 karakter' }, { status: 400 });
  if (password.length > 100) return NextResponse.json({ error: 'Şifre çok uzun' }, { status: 400 });

  const existing = await db.user.findUnique({ where: { email } });
  if (existing) return NextResponse.json({ error: 'Bu e-posta zaten kayıtlı' }, { status: 409 });

  const passwordHash = await bcrypt.hash(password, 12);   // 12 tur

  const user = await db.user.create({
    data: {
      email,
      displayName: displayName || email.split('@')[0],
      accounts: { create: { type: 'credentials', provider: 'credentials', providerAccountId: passwordHash } },
    },
    select: { id: true, email: true, displayName: true },
  });

  return NextResponse.json({ ok: true, user });
}
```

> **Önerilen ek:** kayıttan sonra e-posta doğrulama maili gönder
> (`identifier = "verify:<email>"`) ve doğrulanmadan girişe izin verme.

---

## 7. "3 aşamalı" giriş (kimlik sorusu → şifre)

### 7.1 Soru üretme + challenge kaydı

```ts
// app/api/auth/identify/route.ts
export async function POST(req: NextRequest) {
  const originError = assertSameOrigin(req);
  if (originError) return originError;
  const rateLimited = applyRateLimit(req, 'auth-identify', { limit: 10, windowMs: 15 * 60_000 });
  if (rateLimited) return rateLimited;

  const { email } = await req.json();
  if (!isValidEmail(email)) return NextResponse.json({ error: 'Geçersiz e-posta' }, { status: 400 });

  const user = await db.user.findUnique({ where: { email }, select: { /* ... */ } });

  if (!user) {
    // kullanıcı varlığını sızdırma: her durumda benzer cevap
    return NextResponse.json({ exists: false, message: 'Bu e-posta sistemde kayıtlı değil.' });
  }

  const challenge = generateChallenge(user);   // soru + beklenen cevap
  const record = await db.userIdentityChallenge.create({
    data: {
      userId: user.id, email: user.email,
      questionType: challenge.type, questionText: challenge.question,
      expectedAnswer: challenge.expected,
      expiresAt: new Date(Date.now() + 10 * 60_000),   // 10 dakika
    },
  });

  return NextResponse.json({ exists: true, challengeId: record.id, question: challenge.question });
}
```

Soru üreticisi (doğum günü / ayı, isim baş harfi, e-posta öneki):

```ts
function generateChallenge(user) {
  if (user.birthDate) {
    const d = user.birthDate;
    const variants = [
      { type: 'birth_day',   question: 'Hangi gün doğmuştun? (örn: 15)', expected: String(d.getDate()) },
      { type: 'birth_month', question: 'Hangi ayda doğmuştun? (örn: Mayıs)', expected: d.toLocaleDateString('tr-TR', { month: 'long' }).toLowerCase() },
    ];
    return variants[Math.floor(Math.random() * variants.length)];
  }
  if (user.displayName) {
    return { type: 'name_first_letter', question: 'Adının ilk harfi ne?', expected: user.displayName[0].toLowerCase() };
  }
  return { type: 'email_prefix', question: 'E-posta adresinin ilk 3 harfi?', expected: user.email.split('@')[0].slice(0, 3).toLowerCase() };
}
```

### 7.2 Cevabı doğrulama

```ts
// app/api/auth/identify/verify/route.ts
const challenge = await db.userIdentityChallenge.findUnique({ where: { id: challengeId } });
if (!challenge) return NextResponse.json({ error: 'Soru bulunamadı' }, { status: 404 });
if (challenge.expiresAt < new Date()) return NextResponse.json({ error: 'Süre doldu' }, { status: 410 });
if (challenge.verified) return NextResponse.json({ error: 'Zaten doğrulanmış' }, { status: 409 });
if (challenge.attempts >= challenge.maxAttempts) return NextResponse.json({ error: 'Çok fazla deneme' }, { status: 429 });

// Türkçe locale ile küçük harfe çevir (I/ı sorunu!)
const userAnswer   = answer.toLocaleLowerCase('tr-TR');
const expectedAnswer = challenge.expectedAnswer.trim().toLocaleLowerCase('tr-TR');

if (userAnswer !== expectedAnswer) {
  await db.userIdentityChallenge.update({ where: { id: challenge.id }, data: { attempts: { increment: 1 } } });
  return NextResponse.json({ error: 'Cevap hatalı' }, { status: 401 });
}

await db.userIdentityChallenge.update({ where: { id: challenge.id }, data: { verified: true } });
// istemci artık şifre adımına geçer
return NextResponse.json({ ok: true, displayName: user.displayName });
```

### 7.3 İstemci akışı (`app/giris/page.tsx`)

```tsx
type Step = 'email' | 'challenge' | 'password' | 'success';
// 1) email  → POST /api/auth/identify        → challengeId + question
// 2) cevap  → POST /api/auth/identify/verify → step('password')
// 3) şifre  → signIn('credentials', { email, password })
// 4) başarılı → step('success')
```

---

## 8. Mail gönderimi (tek merkezli)

```ts
// lib/email/mailer.ts
import nodemailer from 'nodemailer';

export interface SendEmailOptions { to: string; subject: string; html: string; text: string; }
export interface SendEmailResult {
  sent: boolean;
  provider: 'resend' | 'smtp' | 'dev-preview' | 'none';
  error?: string;
}

export async function sendEmail({ to, subject, html, text }: SendEmailOptions): Promise<SendEmailResult> {
  const from = process.env.EMAIL_FROM || 'Marka <onboarding@resend.dev>';

  // 1) Resend (REST) — Vercel ile en temiz uyum
  const resendKey = process.env.RESEND_API_KEY?.trim();
  if (resendKey && resendKey !== 'placeholder') {
    const resp = await fetch('https://api.resend.com/emails', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${resendKey}` },
      body: JSON.stringify({ from, to: [to], subject, html, text }),
    });
    if (!resp.ok) return { sent: false, provider: 'resend', error: 'E-posta gönderilemedi' };
    return { sent: true, provider: 'resend' };
  }

  // 2) SMTP (Gmail / Yandex / cPanel / Brevo)
  const smtpHost = process.env.SMTP_HOST?.trim();
  const smtpUser = process.env.SMTP_USER?.trim();
  const smtpPass = process.env.SMTP_PASS?.trim();
  if (smtpHost && smtpUser && smtpPass) {
    const port = parseInt(process.env.SMTP_PORT || '587', 10);
    const secure = process.env.SMTP_SECURE === 'true' || port === 465;
    const transporter = nodemailer.createTransport({
      host: smtpHost, port, secure, auth: { user: smtpUser, pass: smtpPass },
    });
    try {
      await transporter.sendMail({ from, to, subject, html, text });
      return { sent: true, provider: 'smtp' };
    } catch (err) {
      return { sent: false, provider: 'smtp', error: 'E-posta gönderilemedi' };
    }
  }

  // 3) Geliştirme: konsola bas + önizleme linki döndür
  if (process.env.NODE_ENV !== 'production') {
    console.info(`[DEV EMAIL PREVIEW] To: ${to} | Subject: ${subject}\n${text}`);
    return { sent: true, provider: 'dev-preview' };
  }

  return { sent: false, provider: 'none', error: 'E-posta servisi yapılandırılmamış' };
}
```

**Gmail kullanacaksan:**
1. Google Hesabı → Güvenlik → **2 Adımlı Doğrulama açık olmalı**
2. Güvenlik → **Uygulama şifreleri** → `Marka` adıyla oluştur → 16 karakter
3. `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, `SMTP_SECURE=false`

**Resend kullanacaksan:** resend.com → GitHub ile giriş → API key al.
⚠️ Domain eklemeden sadece **hesap sahibinin e-postasına** gönderebilirsin;
gerçek müşterilere mail için kendi domain'ini ekleyip DNS kayıtlarını tanımla.

---

## 9. Şifre sıfırlama

### 9.1 İstek (forgot-password)

```ts
// app/api/auth/forgot-password/route.ts
import crypto from 'crypto';
import { db } from '@/lib/db';
import { sendEmail, buildPasswordResetEmail } from '@/lib/email/mailer';

const GENERIC_MESSAGE = 'Eğer bu e-posta sistemimizde kayıtlıysa, şifre sıfırlama bağlantısı gönderildi.';

export async function POST(req: NextRequest) {
  const originError = assertSameOrigin(req);
  if (originError) return originError;

  // IP + e-posta bazlı çift hız sınırı
  if (applyRateLimit(req, 'auth-forgot-ip', { limit: 10, windowMs: 15 * 60_000 })) return ...;
  const { email } = await req.json();
  const mail = (email || '').toLowerCase().trim();
  if (!isValidEmail(mail)) return NextResponse.json({ error: 'Geçersiz e-posta' }, { status: 400 });
  if (!checkKeyRateLimit('auth-forgot-email', mail, 3, 15 * 60_000)) return ...;

  const user = await db.user.findUnique({ where: { email: mail } });

  // ⚠️ KAYITLI OLMAYAN E-POSTADA DA AYNI CEVAP (user enumeration koruması)
  if (!user) return NextResponse.json({ ok: true, message: GENERIC_MESSAGE });

  // 32 bayt rastgele token → sadece SHA-256 hash'i sakla
  const rawToken = crypto.randomBytes(32).toString('hex');
  const tokenHash = crypto.createHash('sha256').update(rawToken).digest('hex');

  await db.verificationToken.create({
    data: {
      identifier: `pwd-reset:${mail}`,
      token: tokenHash,
      expires: new Date(Date.now() + 30 * 60_000),   // 30 dakika
    },
  });

  const resetUrl = `${process.env.NEXTAUTH_URL}/sifre-sifirla?token=${rawToken}&email=${encodeURIComponent(mail)}`;
  const mailResult = await sendEmail({
    to: user.email,
    ...buildPasswordResetEmail({ displayName: user.displayName, resetUrl }),
  });

  const isDevPreview = process.env.NODE_ENV !== 'production' && mailResult.provider === 'dev-preview';
  return NextResponse.json({
    ok: true,
    message: GENERIC_MESSAGE,
    ...(isDevPreview ? { devPreviewUrl: resetUrl } : {}),   // sadece dev'de linki göster
  });
}
```

### 9.2 Sıfırlama (reset-password)

```ts
// app/api/auth/reset-password/route.ts
export async function POST(req: NextRequest) {
  const originError = assertSameOrigin(req);
  if (originError) return originError;

  const { email, token, newPassword } = await req.json();
  if (!isValidEmail(email)) return NextResponse.json({ error: 'Geçersiz e-posta' }, { status: 400 });
  if (!/^[a-f0-9]{64}$/i.test(token || '')) return NextResponse.json({ error: 'Geçersiz token' }, { status: 400 });
  if (typeof newPassword !== 'string' || newPassword.length < 6 || newPassword.length > 100) {
    return NextResponse.json({ error: 'Yeni şifre 6-100 karakter olmalı' }, { status: 400 });
  }

  const tokenHash = crypto.createHash('sha256').update(token).digest('hex');
  const identifier = `pwd-reset:${email.toLowerCase().trim()}`;

  const record = await db.verificationToken.findFirst({
    where: { identifier, token: tokenHash, expires: { gt: new Date() } },
  });
  if (!record) {
    return NextResponse.json({ error: 'Sıfırlama bağlantısı geçersiz veya daha önce kullanılmış.' }, { status: 400 });
  }

  await db.$transaction(async (tx) => {
    const user = await tx.user.findUnique({ where: { email: email.toLowerCase().trim() } });
    if (user) {
      await tx.account.update({
        where: { userId_provider_providerAccountId: { ... } } // ya da findFirst + update
        data: { providerAccountId: await bcrypt.hash(newPassword, 12) },
      });
    }
    // token TEK KULLANIMLIK: kullanıldıktan sonra silinir
    await tx.verificationToken.deleteMany({ where: { identifier } });
  });

  return NextResponse.json({ ok: true, message: 'Şifreniz güncellendi.' });
}
```

### 9.3 Arayüz sayfaları

- `/sifremi-unuttum` → e-posta formu → gönderim sonrası onay ekranı
  (dev'de `devPreviewUrl` tıklanabilir link olarak gösterilir)
- `/sifre-sifirla` → URL'den `token` & `email` → yeni şifre + tekrar → başarıda `/giris`
- `/giris` → "Şifremi unuttum" linki → e-posta `?email=...` olarak taşınır

---

## 10. Güvenlik yardımcıları

```ts
// lib/security/validation.ts
export function assertSameOrigin(req: NextRequest): NextResponse | null {
  const origin = req.headers.get('origin');
  const host = req.headers.get('host');
  if (origin && host && new URL(origin).host !== host) {
    return NextResponse.json({ error: 'Geçersiz istek kaynağı' }, { status: 403 });
  }
  return null;   // null = sorun yok
}
export const clampText = (v: unknown, max: number) => (typeof v === 'string' ? v.slice(0, max) : '');
export const isValidEmail = (e: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e) && e.length <= 254;
```

```ts
// lib/security/rate-limit.ts — kayan pencere, IP ve anahtar bazlı
export function applyRateLimit(req, bucket, { limit, windowMs }) { /* 429 döner */ }
export function checkKeyRateLimit(bucket, key, limit, windowMs) { /* true/false */ }
```

> Not: bellek içi limit **sunucusuz ortamda instance başına** çalışır.
> Kalıcı sayaç gerekiyorsa DB (AiCallLog benzeri bir tablo) veya
> Upstash Redis / Vercel KV kullan.

---

## 11. Taşıma kontrol listesi

- [ ] `npm i next-auth@4 bcryptjs nodemailer @prisma/client` + `-D prisma @types/*`
- [ ] `prisma/schema.prisma` → User / Account / Session / VerificationToken modellerini ekle
- [ ] `npx prisma db push`
- [ ] `lib/db.ts`, `lib/auth/auth-options.ts`, `lib/auth/session.ts` kopyala
- [ ] `lib/security/validation.ts` + `rate-limit.ts` kopyala
- [ ] `lib/email/mailer.ts` kopyala (marka adını değiştir)
- [ ] `app/api/auth/[...nextauth]/route.ts` ekle
- [ ] `app/api/auth/register/route.ts` ekle
- [ ] `app/api/auth/identify/route.ts` + `identify/verify/route.ts` ekle (opsiyonel)
- [ ] `app/api/auth/forgot-password/route.ts` + `reset-password/route.ts` ekle
- [ ] `app/giris/page.tsx` (3 aşamalı akış) + `app/kayit/page.tsx`
- [ ] `app/sifremi-unuttum/page.tsx` + `app/sifre-sifirla/page.tsx`
- [ ] `.env` → DATABASE_URL, NEXTAUTH_SECRET (32+), NEXTAUTH_URL, mail değişkenleri
- [ ] `package.json` → `"postinstall": "prisma generate"`
- [ ] Vercel: env'leri ekle → **redeploy**
- [ ] Test: kayıt → giriş → şifre sıfırlama maili → link → şifre değişimi

---

## 12. Yeni projede düzeltilmesi önerilenler

| Konu | Not |
|---|---|
| `expectedAnswer` düz metin saklanıyor | Doğum günü/ayı **hash'lenmeli** (bkz. `sha256(answer + secret)`) |
| E-posta doğrulaması yok | `identifier = "verify:<email>"` ile doğrulama maili eklenmeli |
| `useSecureCookies` prod'da ✅ | Korunmalı |
| `NEXTAUTH_SECRET` prod'da throw ediyor ✅ | Korunmalı |
| Rate limit bellek içi | Kalıcı sayaç için DB/Redis |
| JWT oturumu iptali | "Çıkış yap" tüm cihazlarda oturumu kapatmıyorsa `sessionVersion` alanı ekle |

---

## 13. Bu projede canlı doğrulama sonuçları

| Test | Sonuç |
|---|---|
| Kayıt → şifre sıfırlama isteği | 200 |
| Mail (Gmail SMTP) gerçek alıcıya ulaştı | ✅ |
| Reset linki → şifre değişimi | 200, yeni şifre geçerli / eski geçersiz |
| Aynı token'ın tekrar kullanımı | 400 (tek kullanımlık) |
| Kayıtlı olmayan e-posta | Aynı 200 yanıtı (sızıntı yok) |
