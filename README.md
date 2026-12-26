<div align="center">

# NextBusiness

**Her sabah 06.00'da iş dünyasının gündemi: kısa, sesli, okunaklı.**

[![Canlı site](https://img.shields.io/badge/Canlı-nextbusiness.com.tr-8A1B2E?style=for-the-badge)](https://nextbusiness.com.tr)
![Durum](https://img.shields.io/badge/Durum-Geliştiriliyor-E2C27A?style=for-the-badge)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

> **Not:** Proje canlıda ve geliştirilmeye devam ediyor. Kaynak kod gizli bir repoda; bu sayfa yalnız projenin ve benim katkılarımın tanıtımı.

## Proje hakkında

NextBusiness, iş dünyası, girişimcilik ve tekstil sektörünün günlük gündemini **sesli bültenler** ve kısa haberlerle sunan bir dijital dergi. Okur her sabah bülteni sitede dinleyebiliyor, haberleri okuyabiliyor ya da e-postayla alabiliyor.

Proje **üç kişilik bir ekip** tarafından geliştiriliyor: API ve veri hattı, web sitesi ve mobil uygulama ayrı parçalar halinde, ortak bir API sözleşmesi üzerinden birlikte çalışıyor. Ben **sitenin frontend'ini** ve **API entegrasyonunu** geliştiriyorum; siteyi Ekim 2026'da boş bir Next.js projesinden başlayarak bugünkü hâline getirdim.

## Ekran görüntüleri

![NextBusiness ana sayfası](home.png)

![Bültenler sayfası](bultenler.png)

## Sitede neler var

| | |
|---|---|
| 🎧 **Sesli bültenler** | Her bültenin günlük sayısı; bölümlere ayrılmış oynatıcı |
| 📰 **Haberler ve arşiv** | Haber sayfaları, bölgeye göre süzme, geçmiş sayılar |
| ✉️ **E-posta bülteni** | Çift onaylı abonelik; her sabah seçilen bültenler e-postada |
| 👤 **Üyelik** | Google ya da e-posta ile giriş; mobil uygulamayla aynı hesap |
| 🔖 **Kayıtlı haberler** | Kaydedilen haberler sitede ve mobilde aynı listede |
| 🌍 **İki dil** | Türkçe ve İngilizce; telefon, tablet ve bilgisayar uyumlu |

## Geliştirme süreci

Proje Ekim 2026'da girişimcilerin röportaj kliplerini bir araya getiren **Klip Dergi** olarak başladı. Aralık'ta her sabah yayınlanan sesli iş bültenlerine dönüştü ve **NextBusiness** adını aldı. Site bu dönüşümde baştan tasarlandı ve canlı API'ye bağlandı.

| Dönem | Odak |
|---|---|
| **Ekim** | Next.js kurulumu, veri modeli, kişi sayfaları, konu filtresi ve arama |
| **Kasım** | Tasarım, vitrin, erişilebilir menü, fotoğraf ve lisans, performans, iki dil, seslendirme, bülten formu |
| **Aralık** | NextBusiness'a dönüşüm: yeni tasarım, canlı API, oynatıcı, abonelik, e-postalar, üyelik, kayıtlı haberler |

## Benim katkılarım

### Sesli bülten ve oynatıcı
- Sayı ve haber sayfaları için **ses oynatıcısı**: oynat/durdur, ilerleme çubuğu, ±15 saniye, 1x–2x hız; habere tıklayınca o saniyeye atlama, ses yoksa gizlenme; telefonda başparmakla kullanılabilir düzen
- Kelime zamanlı oynatıcı denemesi (okunan kelimenin vurgulanması)
- Dört metin okuma (TTS) sağlayıcısının telaffuz, doğallık ve fiyat karşılaştırması
- Telaffuz sözlüğü uygulayan, değişmeyen metni yeniden seslendirmeyen bir **seslendirme betiği**

### Canlı API entegrasyonu
- Ana sayfa, bülten sayısı, haber detayı ve arşivin **canlı API'ye** bağlanması; ekip arkadaşımın OpenAPI sözleşmesine göre
- Sayfalı arşiv (en yeni üstte), olmayan haber ve sayı için 404, API cevap vermezse zaman aşımı
- **Zod** ile veri doğrulama: bozuk bir kayıt sayfayı çökertmiyor, atlanıp kaydediliyor

### Bülten aboneliği ve e-postalar
- Bülten kayıt formu ve onu karşılayan sunucu ucu; geçersiz ve tekrarlanan kayıtlarda anlaşılır mesajlar
- **Çift onaylı abonelik**: onay ve çıkış sayfaları; geçerli, bulunamayan ve süresi dolmuş bağlantı durumları
- **E-posta şablonları** (çift onay, abonelikten çıkış, haftalık ve günlük bülten); Türkçe ve İngilizce, açık ve koyu modda Gmail ve telefonda denendi
- Abonelik akışının canlıda uçtan uca denenmesi

### Üyelik ve kayıtlı haberler
- **Firebase Authentication** ile Google ve e-posta/şifre girişi, kayıt, e-posta doğrulama ve şifremi unuttum
- Kayıttan sonra bülten seçimi; seçim Firebase token'ıyla API'ye gönderiliyor
- Giriş durumuna göre değişen navbar
- Haber sayfasında **Kaydet** düğmesi ve **Kayıtlı haberler** sayfası; kayıtlar API'de, mobil uygulamayla aynı liste

### Tasarım ve arayüz
- Tasarım tuvalinden koda: renk sistemi (Tailwind `@theme`, 4,5:1 kontrast), yazı tipleri, ekran genişliğinde logo (container queries)
- Üst bar, açılır menü, footer, haber ve bülten kartları, ana sayfa, bülten sayısı sayfası
- Klip Dergi döneminde: sonsuz döngülü, kendiliğinden kayan vitrin (`prefers-reduced-motion` desteğiyle), kişi sayfaları, 3B dergi kapağı
- Bülten logoları, sekme ikonu, her değişiklikte 375, 768 ve 1280 px kontrolü

### Erişilebilirlik, SEO ve performans
- Klavyeyle çalışan menü (Esc, `aria-expanded`) ve arama önerileri (combobox kalıbı)
- Her sayfada başlık ve açıklama, **NewsArticle** yapısal verisi, sitemap ve robots, paylaşım görselleri
- **Lighthouse** ölçümleri ve performans iyileştirmeleri: en büyük görseli öncelikli yükleme, doğru `sizes`, küçültülmüş dosyalar
- Türkçe ve İngilizce sayfalar (sözlük dosyası, hreflang), Türkçe adresler değişmeden

### İçerik ve veri
- Wikipedia ve Wikimedia Commons API'lerinden **lisanslı fotoğraf** ve künye bilgisi
- Konu filtresi ve paylaşılabilir arama adresleri (`?konu=…&ara=…`)
- Web Share API ile paylaş düğmesi
- Gizlilik (KVKK) aydınlatma metninin bülten ve üyelik bölümleri

<!-- Ekran görüntüleri: oynatıcı, giriş / kaydol, Kayıtlı sayfası -->

## Nasıl çalışıyor

```
Tarayıcı ──► Next.js sitesi ──► NextBusiness API ──► Veritabanı
   │              │
   └── Firebase ──┘  (giriş: token sitede alınır, API doğrular)
```

- Site, API'nin **OpenAPI sözleşmesine** göre geliştiriliyor; alan adları ve hata kodları sözleşmeden geliyor.
- Kullanıcıya özel istekler sitenin kendi sunucu uçlarından API'ye iletiliyor.
- Gizli ayarlar ortam değişkenlerinde; koda ve repoya girmiyor.

## Çalışma biçimi

- Her iş ayrı bir dalda; **PR**, ekran görüntüleri ve **CI** kontrolleri yeşil olmadan main'e birleşmiyor
- main'e giren her değişiklik otomatik olarak canlıya çıkıyor (GitHub Actions), ardından canlıda deneniyor
- Her gün kısa bir çalışma notu: ne yaptım, nerede takıldım, ne öğrendim

## Öğrendiklerim

- Boş bir projeden canlı bir ürüne kadar siteyi adım adım geliştirmek
- Ürün yön değiştirdiğinde tasarımı ve veri yapısını dönüştürmek
- Ekip içinde ortak bir API sözleşmesiyle çalışmak
- Kimlik doğrulama, kişisel veri, telif ve lisans konularında dikkatli olmak

## Lisans ve notlar

NextBusiness, NextBusiness ekibine ait bir üründür. Kaynak kod, kullanıcı bilgileri, API ayrıntıları ve sunucu ayarları gizlidir, burada paylaşılmaz. Marka adı, logo ve görseller NextBusiness'a, haber fotoğrafları kendi sahiplerine aittir. Bu sayfa yalnızca projeyi ve benim katkılarımı tanıtır.

---

<div align="center">

**Şeyma Kelleci** · Full Stack Developer

[Portfolyo](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/%C5%9Feyma-k-411530249) · [GitHub](https://github.com/symkllci) · [Medium](https://medium.com/@seyma.kelleciii) · [Instagram](https://www.instagram.com/sheymacodding/)

</div>
