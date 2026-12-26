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
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

> **Not:** Proje canlıda ve geliştirilmeye devam ediyor. Kaynak kod şirkete ait gizli bir repoda; bu sayfa yalnız projenin tanıtımı.

## Proje hakkında

NextBusiness, iş dünyası, girişimcilik ve tekstil sektörünün günlük gündemini **sesli bültenler** ve kısa haberlerle sunan bir dijital dergi. Okur her sabah bülteni sitede dinleyebiliyor, haberleri okuyabiliyor ya da e-posta ile alabiliyor.

Proje **üç kişilik bir ekip** tarafından geliştiriliyor: API ve veri hattı, web sitesi ve mobil uygulama ayrı parçalar halinde, ortak bir API sözleşmesi üzerinden birlikte çalışıyor. Ben ekipte **sitenin frontend'ini ve API entegrasyonunu** geliştiriyorum.

## Ekran görüntüleri

**Ana sayfa**

![NextBusiness ana sayfası](home.png)

**Bültenler**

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

## Benim katkılarım

**Üyelik ve giriş**
- Firebase Authentication ile Google ve e-posta/şifre girişi, kayıt, e-posta doğrulama ve şifremi unuttum akışları
- Kayıttan sonra bülten seçimi; seçim Firebase token'ı ile API'ye gönderiliyor, ikinci bir onay e-postası gitmiyor
- Giriş durumuna göre değişen navbar (Giriş yap / Kaydol, Hoş geldin / Çıkış yap)

**Bülten aboneliği**
- Çift onaylı e-posta aboneliği: form, onay ve çıkış sayfaları; geçerli, bulunamayan ve süresi dolmuş bağlantı durumları
- Gizlilik (KVKK) metnine üyelik ve bülten onayı bölümleri

**Kaydet ve Kayıtlı sayfası**
- Haber sayfasındaki Kaydet düğmesi: giriş yapmayan kullanıcıyı girişe yönlendiriyor, giriş yapan kaydedip kaldırabiliyor
- Kayıtlı haberler sayfası; kayıtlar API'de tutulduğu için mobil uygulamayla aynı liste

**Arayüz**
- Bülten logoları, navbar ve footer düzenlemeleri
- Her değişiklikte 375, 768 ve 1280 px'de kontrol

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
- Her gün kısa bir çalışma notu

## Öğrendiklerim

- Canlı bir ürünü her gün küçük, güvenli adımlarla geliştirmek
- Ekip içinde ortak bir API sözleşmesiyle çalışmak
- Kimlik doğrulama, kişisel veri ve gizlilik konularında dikkatli olmak

## Lisans ve notlar

NextBusiness şirkete ait ticari bir üründür. Kaynak kod, kullanıcı bilgileri, API ayrıntıları ve sunucu ayarları gizlidir, burada paylaşılmaz. Marka adı, logo ve görseller NextBusiness'a, haber fotoğrafları kendi sahiplerine aittir. Bu sayfa yalnızca projeyi ve benim katkılarımı tanıtır.

---

<div align="center">

**Şeyma Kelleci** · Full Stack Developer

[Portfolyo](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/%C5%9Feyma-k-411530249) · [GitHub](https://github.com/symkllci) · [Medium](https://medium.com/@seyma.kelleciii) · [Instagram](https://www.instagram.com/sheymacodding/)

</div>
