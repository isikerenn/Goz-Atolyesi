<p align="center"><img src="icon.svg" width="96" alt="Göz Atölyesi simgesi"></p>

<h1 align="center">👁️ Göz Atölyesi</h1>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Mobil öncelikli" src="https://img.shields.io/badge/mobil-öncelikli-5CE1E6">
  <img alt="Dil" src="https://img.shields.io/badge/dil-TR%20%7C%20EN-FFC857">
</p>

Hızlı okuma için göz egzersizleri sunan, mobil öncelikli (Android uyumlu) modern bir web uygulaması.
Tek bir `index.html` dosyasından oluşur; kurulum, derleme veya sunucu gerektirmez.

> **Canlı deneme:** [isikerenn.github.io/Goz-Atolyesi](https://isikerenn.github.io/Goz-Atolyesi/)

![Genel görünüm](screenshots/00-genel-gorunum.png)

## Özellikler

- **5 göz egzersizi:** takip, sıçrama, çevresel görüş, tek kelime okuma ve genişleyen odak
- **Seçilebilir günlük hedef (5 / 10 / 15 dk):** ana sayfada yüzde ve dakika olarak ilerleme kartı, seçim kaydedilir
- **İstatistikler:** toplam süre, gün serisi, haftalık aktivite barları ve çevresel görüş rekorları
- **TR / EN dil desteği:** tüm arayüz tek dokunuşla değişir, seçim kaydedilir
- **Karanlık / aydınlık tema:** ilk açılışta telefonun temasına uyar; ana sayfadaki güneş / ay düğmesiyle elle değiştirilebilir, seçim kaydedilir
- **Çevrimdışı çalışır:** veriler yalnızca cihazda tutulur, hesap veya sunucu yoktur

## Egzersizler

| | Egzersiz | Ne işe yarar? |
|---|---|---|
| ![Takip hattı](screenshots/04-takip-hatti.png) | **Takip hattı** | Işığı yalnızca gözlerle izlersin. Yatay, dikey, sonsuzluk ve daire desenleri ile 1–10 hız ayarı vardır. Akıcı satır takibini geliştirir. |
| ![Satır sıçraması](screenshots/05-satir-sicramasi.png) | **Satır sıçraması** | Işık satır başı ile satır sonu arasında zıplar (zikzak veya rastgele). Okurken göz atlayış hızını artırır. |
| ![Çevresel görüş](screenshots/06-cevresel-gorus.png) | **Çevresel görüş** | Ortaya bakıp 1’den başlayarak sayıları sırayla bulursun (Schulte tablosu). 3×3, 4×4 ve 5×5 boyutları ve her boyut için ayrı en iyi süre vardır. |
| ![Tek kelime okuma](screenshots/07-tek-kelime-okuma.png) | **Tek kelime okuma** | Kelimeler tek noktada akar. Tek, ikili veya üçlü kelime gruplarıyla 150–900 kelime/dk hızında okursun. Kendi metnini yapıştırabilirsin. |
| ![Genişleyen odak](screenshots/08-genisleyen-odak.png) | **Genişleyen odak** | Ortadaki noktaya bakarken sağa ve sola doğru genişleyen harf, sayı veya karışık karakterleri aynı anda görmeye çalışırsın. |

## İstatistikler ve hedef

| Ana sayfa | İstatistikler | English |
|---|---|---|
| ![Ana sayfa](screenshots/01-ana-sayfa.png) | ![İstatistikler](screenshots/02-istatistikler.png) | ![English](screenshots/03-english.png) |

- Günlük hedef kartı, bugünkü çalışma süreni seçtiğin hedefe (5, 10 veya 15 dakika) göre gösterir. Hedefi kartın altındaki düğmelerle değiştirebilirsin.
- Haftalık aktivite barları (Pzt–Paz) seçili hedefe göre dolar. Hedefe ulaşan günün barı camgöbeği olur.
- Çevresel görüş rekorları 3×3, 4×4 ve 5×5 için yan yana listelenir.

## Kullanım

**Bilgisayarda:** `index.html` dosyasını tarayıcıda aç.

**Android’de:**
1. Dosyayı bir web adresinde yayınla (örneğin GitHub Pages) ve Chrome ile aç.
2. Menüden **Ana ekrana ekle** seçeneğini kullan. Uygulama simge olarak açılır.

**GitHub Pages ile yayınlamak için:** depo ayarlarında *Settings → Pages* bölümünden `main` dalını ve `/ (root)` klasörünü seç.

## Veriler nasıl tutulur?

Tüm veriler tarayıcının `localStorage` alanında, `goz` anahtarı altında saklanır:
günlük çalışma süreleri, seçilen hedef süresi, toplam süre, çalışılan günler, çevresel görüş rekorları, dil ve tema seçimi.

- Veriler cihaz ve tarayıcıya özeldir, hiçbir yere gönderilmez.
- Tarayıcı verileri temizlenirse geçmiş silinir.

## Teknik bilgiler

- Saf HTML, CSS ve JavaScript (çerçeve veya derleme adımı yok)
- Yazı tipleri: Bricolage Grotesque ve Figtree (Google Fonts, bulunamazsa sistem yazı tipi)
- Mobil öncelikli, güvenli alan (çentik) uyumlu ve `prefers-color-scheme` destekli

```
goz-atolyesi/
├── index.html        # uygulamanın tamamı
├── manifest.json     # Android "Ana ekrana ekle" ayarları
├── icon.svg          # uygulama simgesi
├── README.md
└── screenshots/      # README görselleri
```

## Yol haritası

- Okuma hızı testi (kelime/dk ölçümü)
- Günlük hatırlatma bildirimi
- Verileri dışa/içe aktarma (yedekleme)
- Gerçek Android uygulaması (Kotlin / Jetpack Compose veya Flutter)

---

## English summary

**Eye Studio** (Göz Atölyesi) is a mobile-first web app with five eye exercises that help build speed-reading skills:
smooth tracking, line jumps, peripheral vision (Schulte tables in 3×3 / 4×4 / 5×5), word-flash reading (1–3 words at a time)
and expanding focus. It includes a selectable daily goal (5, 10 or 15 minutes), weekly activity bars, per-size records, a TR / EN language switch and a dark / light theme toggle.
All data stays on your device (`localStorage`). Open `index.html` in any modern browser, or host it with GitHub Pages and add it to your Android home screen.
