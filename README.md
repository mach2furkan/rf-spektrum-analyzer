# RF Spectrum Analyzer (Next.js) — README

Bu repo, **Next.js 14** tabanlı bir web arayüz projesidir. Aşağıdaki adımlar **Apple Silicon (M1/M2/M3) macOS** üzerinde test edilmiştir.

---

## 🚀 Hızlı Başlangıç

```bash
# Homebrew kurulumu (macOS)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Brew ortamını PATH'e ekle
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
eval "$(/opt/homebrew/bin/brew shellenv)"

# Node.js kurulumu
brew install node

# (İsteğe bağlı) npm güncellemesi
npm install -g npm@latest

# Bağımlılık kurulumu (proje klasöründe)
npm install

# Geliştirme sunucusu
npm run dev
# Local: http://localhost:3000
```

---

## 📦 Komutlar

- `npm run dev` — Geliştirme sunucusu (hot-reload).
- `npm run build` — Production build.
- `npm run start` — Production server (build sonrası).
- `npm run lint` — Lint kontrolü.

---

## 🧩 Proje Yapısı (önerilen)

```
rf-spectrum-analyzer/
├─ app/                 # Next.js App Router sayfaları
│  ├─ page.tsx
│  └─ layout.tsx
├─ public/              # Statik dosyalar (ikonlar vb.)
│  ├─ favicon.ico
│  ├─ apple-touch-icon.png
│  └─ apple-touch-icon-precomposed.png
├─ components/          # UI bileşenleri
├─ lib/                 # Yardımcı fonksiyonlar
├─ package.json
└─ README.md
```

> Not: Log’larda görülen `GET /apple-touch-icon*.png 404` hatalarını engellemek için **public/** klasörüne `apple-touch-icon.png` ve `apple-touch-icon-precomposed.png` ekleyin (en az 180×180).

---

## 🔐 Ortam Değişkenleri

Gerekirse `/.env.local` dosyası oluşturun:

```
# Örnek
NEXT_PUBLIC_API_BASE_URL=https://api.example.com
```

> `.env*` dosyalarını **Git**’e dahil etmeyin (varsayılan .gitignore kapsar).

---

## 🛠 Sorun Giderme

### 1) `Failed to load SWC binary for darwin/arm64`
macOS Gatekeeper, SWC native modülünü karantinaya almış olabilir.

```bash
# Proje klasöründe
rm -rf node_modules package-lock.json .next
npm cache clean --force
npm install

# Karantina bayraklarını kaldır
xattr -dr com.apple.quarantine node_modules

npm run dev
```

Alternatif hızlı çözüm (denediğin gibi):
```bash
npm rebuild @next/swc-darwin-arm64 --force
```

### 2) `1 critical severity vulnerability`
```bash
npm audit
npm audit fix --force   # (Riskleri kabul ederek) otomatik düzeltme
```

### 3) `npm güncelleme` uyarısı
```bash
npm install -g npm@latest
```

---

## 👥 GitHub’a Push (GitHub Desktop ile)

1. Proje klasörünü **GitHub Desktop**’a ekle (Add Existing Repository…).
2. Değişiklikleri **Commit** et (açıklama yaz → “Commit to main”).
3. Sağ üstte **Push origin** (ilk kez ise **Publish repository**) butonuna tıkla.

> Lisans tercihin **No license** ise, proje “All rights reserved” kabul edilir. İstersen `LICENSE.txt` dosyasına aşağı satırı ekleyebilirsin:
>
> `All rights reserved © Furkan Aşkın 2025`

---

## 🧾 Lisans

**No license** — Tüm hakları saklıdır. Kodu izinsiz kullanmak, kopyalamak, dağıtmak yasaktır.

---

## 📮 İletişim

- Owner: **Furkan Aşkın**
- Repo: `mach2furkan/rf-spektrum-analyzer`

---

### (English Quick Start)

```bash
brew install node
npm install
npm run dev
# http://localhost:3000
```

**Troubleshooting SWC:**  
`xattr -dr com.apple.quarantine node_modules && npm run dev`
