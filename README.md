# Yurt Etüt Randevu Sistemi

Atatürk Üniversitesi Yazılım Gereksinimleri dersi kapsamında **Grup Pentabyte** tarafından geliştirilen yurt etüt salonu masa rezervasyon sistemi.

## Proje Yapısı

- `YurtEtut/wwwroot/` — Ana web uygulaması (saf HTML, CSS, vanilla JavaScript; build adımı yok):
  - `index.html`, `register.html`, `404.html`, `_headers`
  - `student/` — Öğrenci sayfaları (`home.html`, `appointments.html`, `qr-checkin.html`, `profile.html`)
  - `admin/` — Yurt görevlisi sayfaları (`overview.html`, `halls.html`, `closures.html`, `qr-labels.html`, `sessions.html`, `announcements.html`, `logs.html`)
  - `js/core/` (`data.js`, `store.js`, `layout.js`), `js/components/` (`floorplan.js`, `qr-scanner.js`), `js/pages/`
- `functions/` — Cloudflare Pages Functions API (`/api/auth/*`, `/api/state`)
- `YurtEtut/worker.js` & `wrangler.worker.toml` — Cloudflare Workers + Assets giriş noktası
- `wrangler.toml` — Cloudflare Pages yapılandırması ve `STATE_KV` binding'i
- `Tests/functions.test.mjs`, `Tests/store.test.mjs` — Aktif API ve istemci durum deposu testleri

## Yerel Çalıştırma (Cloudflare Pages Dev)

Geliştirme için Node.js ve npm gereklidir.

1. Proje kökünde `.dev.vars` dosyası oluşturun (git'e eklenmez):
   ```ini
   SESSION_SECRET=yerel-gelistirme-icin-guclu-rastgele-anahtar
   ```
2. Pages uygulamasını ve Functions API'sini yerel olarak başlatın:
   ```powershell
   npx.cmd --yes wrangler@3 pages dev YurtEtut/wwwroot --port 8788 --ip 127.0.0.1
   ```
   macOS/Linux'ta `npx.cmd` yerine `npx` kullanın.
3. Tarayıcıda `http://127.0.0.1:8788` adresini açın.

Aktif testleri çalıştırmak için proje kökünde:

```sh
node --test Tests/functions.test.mjs Tests/store.test.mjs
```

## Cloudflare KV ve Production Ayarları

Paylaşımlı durum (`STATE_KV`), kullanıcı hesapları ve brute-force kilitleme verileri Cloudflare KV üzerinde saklanır:

1. Gerekirse bir KV namespace oluşturun:
   ```powershell
   npx.cmd wrangler kv namespace create STATE_KV
   ```
   macOS/Linux'ta `npx.cmd` yerine `npx` kullanın.
2. Oluşturduğunuz namespace ID'sini `wrangler.toml` ve `wrangler.worker.toml` dosyalarındaki `STATE_KV` binding'ine ekleyin.
3. Pages Dashboard'da **Settings → Functions → KV namespace bindings** altından `STATE_KV` binding'ini yapılandırın.
4. Production oturum imzalama anahtarını (`SESSION_SECRET`) ayarlayın:
   ```powershell
   npx.cmd wrangler pages secret put SESSION_SECRET
   ```
   macOS/Linux'ta `npx.cmd` yerine `npx` kullanın. Alternatif olarak Pages Dashboard'da **Settings → Environment variables** bölümünden ekleyin.

## Demo Hesapları

- **Öğrenci:** `250710070` / `123456` — Deniz Furkan Taş (C Blok · Oda 105)
- **Yurt Görevlisi (Admin):** `gorevli` / `admin123`

## Güvenlik Sınırları

- Kimlik doğrulama PBKDF2-SHA256 (per-user salt, 100.000+ iterasyon) ve HMAC-SHA256 imzalı `HttpOnly` `yurt_session` çerezi ile sunucu tarafında yapılır.
- `PUT /api/state` oturum gerektirir; öğrenci oturumlarının `halls`, `closures`, `cleaningRule` ve `announcements` gibi yönetici alanlarını değiştirmesi sunucu tarafından `403 Forbidden` ile engellenir.
- Eşzamanlı rezervasyon çakışmaları `revision` tabanlı optimistic concurrency (`409 Conflict`) ile korunur.
