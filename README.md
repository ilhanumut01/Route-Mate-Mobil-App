<div align="center">

<img width="260" height="260" alt="route_mate_logo_adaptive" src="https://github.com/user-attachments/assets/822ddb4f-f842-47ed-9fdb-fd6afaf221fd" />


# Route Mate

**Aimsoft — Yapay Zekâ Destekli Kişiselleştirilmiş Seyahat ve Gezi Rehberi**

![Flutter](https://img.shields.io/badge/Flutter-Android%20%26%20iOS-BE123C?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.13.5-0D9488?style=for-the-badge&logo=dart&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-Interactions%20API-BE123C?style=for-the-badge&logo=googlegemini&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-0D9488?style=for-the-badge&logo=firebase&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-SDK%20%26%20Directions-BE123C?style=for-the-badge&logo=googlemaps&logoColor=white)
![Google AdMob](https://img.shields.io/badge/Google%20AdMob-Adaptive%20%26%20Rewarded-0D9488?style=for-the-badge&logo=googleadmob&logoColor=white)
![Version](https://img.shields.io/badge/S%C3%BCr%C3%BCm-1.0.0-1F2937?style=for-the-badge)

</div>

GOOGLE PLAY STORE LİNKİ : https://play.google.com/store/apps/details?id=com.routeai.route_ai_app&pcampaignid=web_share

---

## Proje Hakkında

**Route Mate**, gezginlerin gitmek istedikleri şehir/bölge, ilgi alanları ve serbest metin taleplerine göre saniyeler içinde **kişiselleştirilmiş, coğrafi olarak sıralanmış ve çevrimdışı erişilebilir** günlük gezi rotaları üreten bir Flutter mobil uygulamasıdır.

Klasik gezi uygulamalarındaki sabit listelerin aksine Route Mate, kullanıcının daha önce ziyaret ettiği veya geçmiş rotalarında yer alan durakları takip ederek aynı klişe yerleri tekrar önermez ve durakları harita üzerinde ileri-geri zikzak yapmayacak en akıcı sıraya dizer.

---

## Tanıtım Videosu (9:16 Reels)

<div align="center">


https://github.com/user-attachments/assets/97b2df98-5dad-4787-9850-e6a9fc4ee8a8



<br />


*Yeni bir şehre indiğinde "nereden başlasam?" derdi bitti: Route Mate ile saniyeler içinde zikzaksız günlük gezi rotanı oluştur, Google Maps'e aktar ve internetsiz de cebinde taşı.*

</div>

- **Format:** `1080×1920` (`9:16` dikey / Instagram Reels), `30 fps`, `21` saniye (`H.264` + `AAC`)
- **Video Akışı:** Şehir ve ilgi alanı seçimi (`Tarih`, `Kafe`, `Manzara`) → yapay zekâ isteği ile tek dokunuşta rota üretimi → zikzaksız coğrafi durak sıralaması, **Google Maps Çoklu Rota** ve durak bazlı **Konum** → **Akıllı Çeşitlilik** ve **Çevrimdışı Hazır** rota geçmişi.

---



## Öne Çıkan Özellikler

- **Gemini Interactions API ile Akıllı Rota Üretimi:**
  - Güncel `POST /v1beta/interactions` uç noktası (`Api-Revision: 2026-05-20`) ve yapılandırılmış JSON şema doğrulaması kullanır.
  - 6 aktif modelden (`gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.6-flash`, `gemini-3.1-flash-lite`, `gemma-4-26b-a4b-it`, `gemma-4-31b-it`) oluşan havuz ile otomatik geçiş (failover) ve geçici yoğunluk (`503` / `429` / ağ zaman aşımı) durumlarında 3 turlu üssel geri çekilmeli kurtarma sağlar.
- **Coğrafi Durak Sıralama Optimizasyonu (`RouteModel.optimizeStopOrder`):**
  - Üretilen duraklar enlem/boylam koordinatlarına göre en yakın komşu (nearest-neighbor) mantığıyla optimize edilerek tek yönlü, mantıklı bir gezi hattı oluşturur.
- **Akıllı Çeşitlilik Algoritması:**
  - Kullanıcının Cloud Firestore'daki son 10 rotasından elde edilen mekân adlarını prompt bağlamına dahil ederek yeni rotalarda özgün ve alternatif duraklar seçer.
- **Etkileşimli Harita Seçimi & Google Maps Yol Tarifi:**
  - `MapPickerScreen` üzerinden haritadan dokunarak şehir/semt seçme imkânı sunar.
  - Oluşturulan rotayı **"Google Maps'te Göster"** ile sıralı çoklu durak (`waypoints`) rotası olarak açar ve her durak kartındaki **`Konum`** düğmesiyle tekil mekân incelemesine izin verir.
- **Çevrimdışı (Offline-First) Rota Geçmişi:**
  - Rotalar hem **Cloud Firestore** (`users/{uid}/routes`) hem de cihaz içi güvenli depolama (`flutter_secure_storage`) üzerinde saklanır; internet bağlantısı yokken dahi görüntülenebilir ve sola kaydırarak veya silme butonuyla yönetilebilir.
- **Kimlik Doğrulama & Profil Yönetimi:**
  - **E-posta / Şifre** ile kayıt-giriş ve tek dokunuşla **Misafir (Anonymous Auth)** keşif modu sunar.
  - Ad-soyad düzenleme, kamera/galeriden profil fotoğrafı veya kompas/ikon avatar seçimi ve çeşitlilik tercihi ayarları içerir.
- **Telefon & Tablet Uyarlanabilir Reklam Altyapısı:**
  - `RouteMagicUnlockDialog` ile 3 ödüllü reklam tamamlandıktan sonra yapay zekâ üretimi başlar (kullanıcı iptal ederse boş yere API tüketilmez; sunucu hatasında toplanan yıldızlar korunur).
  - `AdBannerWidget`, `LayoutBuilder` kullanarak telefon, 7 inç tablet ve 10 inç tablet ekranlarına (dikey & yatay) otomatik uyum sağlayan anchored adaptive ve inline adaptive banner boyutları ister.
  - `AdService` içinde `kReleaseMode` koruması sayesinde canlı üretim kimlikleri yalnızca release derlemelerde aktif olur; debug/test oturumlarında Google test kimlikleri kullanılır.
- **Güvenli Anahtar ve Veri Mimarisi:**
  - Gemini API anahtarı istemci kodunda açık tutulmaz; **Cloud Firestore** `app_config/gemini` (`encrypted_key`) belgesinden okunarak `SecureKeyService` ve `CryptoHelper` ile AES-256 çözülür.
  - Veri erişimleri katı tip, uzunluk ve sahiplik kontrolleri içeren [firestore.rules](firestore.rules) ile korunur.

---

## Uygulama Akışı

```mermaid
flowchart LR
    A["Kullanıcı Girişi (E-posta / Misafir)"] --> B["Ana Ekran: Şehir, Harita Seçici & İlgi Alanları"]
    B --> C["3 Ödüllü Reklam Kilidi (RouteMagicUnlockDialog)"]
    C -->|"İptal"| B
    C -->|"3/3 Reklam Tamamlandı"| D["Firestore app_config/gemini → AES-256 Anahtar Çözme"]
    D --> E["Gemini Interactions API + Çeşitlilik Geçmişi"]
    E --> F["RouteModel.optimizeStopOrder (Coğrafi Sıralama)"]
    F --> G["Firestore + Yerel Güvenli Depo Kaydı"]
    G --> H["Rota Detay: Duraklar, Google Maps Çoklu Rota & Konum"]
```

---

## Teknoloji Yığını

| Katman | Paket / Servis | Amaç |
| :--- | :--- | :--- |
| **Çatı & Dil** | Flutter (`Android` & `iOS`), Dart `^3.13.5` | Çapraz platform kullanıcı arayüzü ve uygulama mantığı |
| **Yapay Zekâ** | Gemini Interactions API (`v1beta`) | Çoklu model havuzu ve yapılandırılmış JSON rota üretimi |
| **Kimlik & Veritabanı** | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_remote_config` | E-posta/Anonim giriş ve kullanıcıya özel rota depolama |
| **Harita & Konum** | `google_maps_flutter`, `geolocator`, `geocoding`, `url_launcher` | Etkileşimli harita seçici, adres çözümleme ve Google Maps yönlendirme |
| **Gelir Modeli** | `google_mobile_ads` (`^9.2.0`) | Ödüllü reklam kilidi ve telefona/tablete uyarlanabilir banner yerleşimleri |
| **Güvenlik** | `encrypt`, `flutter_secure_storage` | AES-256 API anahtar şifreleme ve yerel çevrimdışı önbellek |
| **Durum & Medya** | `flutter_bloc`, `equatable`, `image_picker` | Durum yönetimi desteği ve profil fotoğrafı seçimi |

---

## Proje Mimarisi ve Klasör Yapısı

```text
route_ai_app/
├── android/                        # Android yapılandırması (Gradle, AndroidManifest.xml)
├── ios/                            # iOS yapılandırması (Runner, Info.plist)
├── assets/
│   └── icon/
│       ├── route_mate_logo.png
│       └── route_mate_logo_adaptive.png
├── docs/
│   ├── media/                      # 9:16 tanıtım videosu ve poster görseli (uygulama paketine dahil edilmez)
│   └── screenshots/                # README ekran görüntüleri (uygulama paketine dahil edilmez)
├── bin/
│   ├── encrypt_key.dart            # Gemini API anahtarını AES-256 ile şifreleme aracı
│   ├── test_gemini.dart            # Gemini API bağlantı kontrol aracı
│   └── test_models.dart            # Aktif model doğrulama betiği
├── lib/
│   ├── core/
│   │   ├── services/
│   │   │   ├── ad_service.dart         # AdMob Rewarded & Banner yönetimi (kReleaseMode korumalı)
│   │   │   ├── auth_service.dart       # E-posta & Misafir Firebase Auth işlemleri
│   │   │   ├── gemini_service.dart     # Interactions API istemcisi ve çoklu model failover
│   │   │   └── secure_key_service.dart # Firestore üzerinden AES-256 anahtar çekme & çözme
│   │   ├── theme/
│   │   │   └── app_theme.dart          # Crimson (#BE123C) & Teal (#0D9488) tema sistemi
│   │   └── utils/
│   │       └── crypto_helper.dart      # AES-256 CBC şifreleme / çözme yardımcısı
│   ├── data/
│   │   ├── models/
│   │   │   ├── place_model.dart        # Durak veri modeli (koordinat, süre, kategori, ipucu)
│   │   │   └── route_model.dart        # Rota modeli & coğrafi durak sırası optimizasyonu
│   │   └── repositories/
│   │       └── route_repository.dart   # Firestore + flutter_secure_storage senkronizasyonu
│   ├── presentation/
│   │   ├── screens/
│   │   │   ├── auth/login_screen.dart
│   │   │   ├── history/history_screen.dart
│   │   │   ├── home/home_screen.dart
│   │   │   ├── map/map_picker_screen.dart
│   │   │   ├── route/route_detail_screen.dart
│   │   │   ├── route/route_preview_screen.dart
│   │   │   └── settings/settings_screen.dart
│   │   └── widgets/
│   │       ├── ad_banner_widget.dart           # Telefon/tablet uyarlanabilir banner bileşeni
│   │       └── route_magic_unlock_dialog.dart  # 3 reklam tamamlama doğrulama penceresi
│   ├── firebase_options.dart
│   └── main.dart
├── test/
│   ├── core/services/
│   │   ├── ad_service_test.dart
│   │   └── gemini_service_test.dart
│   ├── history_screen_test.dart
│   ├── route_detail_screen_test.dart
│   ├── route_magic_unlock_dialog_test.dart
│   └── widget_test.dart
├── firestore.rules                 # Cloud Firestore üretim güvenlik kuralları
└── pubspec.yaml
```

<div align="center">

**Route Mate v1.0.0** — Aimsoft

</div>
