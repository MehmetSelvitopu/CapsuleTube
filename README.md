# 🎓 CapsuleTube 

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-18+-green?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License" />
</p>

---

## 🎯 Proje Hakkında

**CapsuleTube**, YouTube kanallarından beslenen, tamamen yerel izleme analitiğine göre özelleştirilmiş, reklamsız ve **YouTube v3 API Key gerektirmeyen** yeni nesil bir **Kişisel Gelişim ve Video Kürasyon Platformudur**. 

Geleneksel YouTube arayüzündeki dikkat dağıtıcı unsurları (önerilen alakasız videolar, reklamlar, sonsuz kaydırma girdabı) ortadan kaldırarak; tamamen sizin belirlediğiniz kanallar ve ilgi alanları doğrultusunda odaklanmış bir öğrenme ortamı sunar.

---

## ⚡ Temel Özellikler

### 🛡️ Sıfır API & Tam Bağımsızlık
- **Kotaya Takılmayan Yapı:** YouTube v3 Data API kotalarıyla veya faturalandırma limitleriyle uğraşmaz. Gelişmiş yerel kazıma (scraping) ve RSS yedekleme altyapısıyla çalışır.
- **Veri Gizliliği (Zero-Server):** İzleme geçmişiniz, tıklama analitikleriniz ve kişiselleştirilmiş önerileriniz tamamen tarayıcınızın `localStorage` alanında saklanır. Sunucuya hiçbir kişisel veri gönderilmez.

### 🧠 Akıllı Öneri & Dengeleme Algoritmaları
- **Dengeli Akış Kontrolü (Anti-Adduction):** Ana sayfa akışında aynı kategoriye ait videoların arka arkaya gelmesi engellenir (maksimum 2 ardışık video). Bu sayede çok yönlü öğrenim ve zihinsel çeşitlilik teşvik edilir.
- **Kişiselleştirilmiş "Sana Özel" Akışı:** En sık izlediğiniz kategoriler ve kanallar gerçek zamanlı tespit edilerek tamamen size özel dinamik sıralama yapılır.
- **Çapraz Kanal Keşifleri:** İzlediğiniz konularda farklı bakış açıları sunan diğer kanalları otomatik olarak önerir.

### 🎮 Premium Video Oynatıcı Deneyimi
- **Reklamsız Gömülü Oynatıcı:** YouTube IFrame API entegrasyonu ile odaklanmış ve kesintisiz izleme.
- **Klavye Kısayolları:** 
  - `Boşluk` / `K` ➡️ Oynat / Duraklat
  - `Yön Tuşları (Sağ/Sol)` ➡️ 10 saniye ileri / geri
  - `F` ➡️ Tam ekran modu
- **Akıllı Sonraki Video:** Video bittiğinde 5 saniyelik geri sayımla otomatik bir sonraki videoya geçiş ve mini önizleme penceresi.
- **Dinamik Rozet Sistemi:**
  - 🟢 **Yeni:** Son 7 günde yayınlanan güncel videolar.
  - 🟠 **Dublaj:** Yabancı dildeki kanallardan Türkçe seslendirme/çeviri içeren videolar.
  - ⚪ **İzledin:** Daha önce izlenmiş videolar için görsel işaretçi.

### 💤 Uyku Zamanlayıcı & Yönetim Araçları
- **Sleep Timer (Uyku Zamanlayıcı):** 15, 30, 45 veya 60 dakikalık zamanlayıcılar ile süre dolduğunda oynatmayı otomatik olarak durdurma özelliği.
- **Gelişmiş Yönetim Paneli (`/admin`):** Kolay arayüz üzerinden tekli/toplu kanal ekleme, kategori yönetimi ve kanal durumlarını düzenleme.

---

## 🛠️ Teknik Mimari ve Akış Diagramı

CapsuleTube, arka planda yt-dlp ile entegre bir veri güncelleme mekanizması ve istemci tarafında çalışan yerel öneri motorunu birleştirir.

```mermaid
graph TD
    A[YouTube Kanalları] -->|yt-dlp / RSS Fallback| B(Scraper & Parser)
    B -->|JSON Kayıt| C[(src/data/)]
    C -->|Veri Sağlayıcı| D[Next.js Server Component]
    E[Kullanıcı Tarayıcısı] -->|İzleme Geçmişi & Analitik| F(localStorage)
    D -->|Filtreleme & Dengeli Öneri Algoritması| G[Kullanıcı Arayüzü]
    F -->|Kişiselleştirilmiş Besleme| G
```

### 🗂️ Klasör Yapısı ve Görevleri

```text
src/
├── data/
│   ├── channels.json       # Sistemdeki kanallar (id, kategori, dublaj durumu vb.)
│   └── videos.json         # Çekilen güncel videoların metadata listesi
├── lib/
│   ├── data.js             # JSON okuma/yazma servisleri ve dosya sistemi yardımcıları
│   ├── scraper.js          # yt-dlp komut çalıştırıcısı ve video kazıma mantığı
│   ├── rss.js              # RSS entegrasyonu ve güncelleme akışı
│   ├── algorithm.js        # Dengeli öneri, çapraz kanal ve skorlama algoritmaları
│   └── youtube.js          # Link ayrıştırma ve formatlama araçları
└── app/
    ├── admin/              # Kanal ekleme, silme ve toplu işlem sayfaları
    ├── api/                # Kanal yönetimi ve cron tetikleme API uç noktaları
    ├── components/         # Oynatıcı, akıllı rozetler ve yan menü bileşenleri
    └── video/              # Özel kontrollere sahip video izleme sayfası
```

---

## 🚀 Kurulum ve Çalıştırma

### Ön Gereksinimler

Sisteminizde **Node.js (v18+)** ve kanal verilerini güncelleyebilmek için **yt-dlp** kurulu olmalıdır.

#### yt-dlp Kurulumu:
- **Windows (Winget):**
  ```powershell
  winget install yt-dlp
  ```
- **macOS (Homebrew):**
  ```bash
  brew install yt-dlp
  ```
- **Linux (Apt):**
  ```bash
  sudo apt install yt-dlp
  ```

---


## 🧠 Nasıl Çalışır? (Teknik Detaylar)

### 1. YouTube Kazıyıcı & RSS Entegrasyonu (`src/lib/scraper.js` & `rss.js`)
CapsuleTube, API anahtarı olmadan video verilerini çekebilmek için iki katmanlı bir yaklaşım kullanır:
- **Öncelikli Yöntem (RSS):** Kanalların RSS beslemelerini parse ederek en güncel 15 videoyu çok hızlı bir şekilde çeker.
- **Yedekleme Yöntemi (yt-dlp):** RSS'ten veri alınamadığında veya daha detaylı veri gerektiğinde `yt-dlp` CLI aracı arka planda çalıştırılarak ilgili kanalın son videoları analiz edilir.

### 2. Öneri ve Dengeleme Algoritması (`src/lib/algorithm.js`)
Kullanıcının sürekli aynı tarz içeriklere maruz kalmasını engellemek amacıyla:
- **Kategori Dağıtımı:** Aynı kategoriye ait videoların peş peşe 2 kereden fazla görünmesi engellenerek akışa diğer kategorilerden videolar enjekte edilir.
- **Tıklama Ağırlığı:** Kullanıcının `localStorage` üzerindeki tıklama/izleme verilerine göre ilgilendiği kategoriler ağırlıklandırılır ve akışın genel sıralaması buna göre dinamik olarak optimize edilir.

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) kapsamında lisanslanmıştır. Serbestçe kopyalanabilir, değiştirilebilir ve dağıtılabilir.
