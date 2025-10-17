# 🍝 Tavolo.Web  
### Modern İtalyan Restoranı Web Sitesi

**Tavolo.Web**, Next.js 15 + TypeScript + Tailwind CSS ile geliştirilen bir restoran & trattoria şablonudur.  
Tamamen duyarlı, SEO uyumlu ve interaktif bir **“Kendi Pizzanı Yap”** özelliği içerir.

---

## 🚀 Özellikler

- ⚡ **Next.js 15 (App Router)** – Modern dosya yapısı ve sunucu bileşenleri  
- 🎨 **Tailwind CSS v3** – Esnek tema renkleri, grid ve responsive tasarım  
- 🍕 **Pizza Builder** – Boyut, hamur, sos ve malzeme seçimleriyle canlı önizleme  
- 🧭 **Sayfalar** –  
  - `/` Ana sayfa (Hero, Şefin Önerileri, Galeri)  
  - `/menu` Menü filtreleme & sıralama  
  - `/pizza` Kendi Pizzanı Yap (interaktif)  
  - `/about` Hakkımızda  
  - `/contact` İletişim (form mocku)  
- 🔍 **SEO ve Schema.org** – Restaurant JSON-LD verisi + OpenGraph meta  
- 🧾 **Çoklu dil hazırlığı** – Türkçe/İngilizce dict altyapısı (isteğe bağlı)  
- 🖼️ **Optimize görseller** – Next Image + Unsplash veya `/public/` görseller  
- ☕ **Dark mode hazırlığı** – Tailwind `dark:` sınıflarıyla kolay geçiş  

---

## 🧩 Teknoloji Yığını

| Katman | Teknoloji |
|--------|------------|
| Framework | [Next.js 15 (App Router)](https://nextjs.org/) |
| Dil | TypeScript |
| Stil | Tailwind CSS + @tailwindcss/postcss |
| Font | Playfair Display & Source Sans 3 (Google Fonts) |
| Deploy | Vercel / Netlify / GitHub Pages |
| Test | `npm run build` + CI GitHub Actions |

---

## 📦 Kurulum

```bash
# Depoyu klonla
git clone https://github.com/acelyaunal/Tavolo.Web.git
cd Tavolo.Web

# Bağımlılıkları yükle
npm install

# Geliştirme sunucusu
npm run dev
# => http://localhost:3000
