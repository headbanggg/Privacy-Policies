# Privacy Policies

Underground Mobile Apps uygulamalarının gizlilik politikaları. GitHub Pages ile yayınlanır
(`main` dalı, kök klasör). Sayfalar harici kaynak yüklemez (yazı tipi, script, analytics yok).

| Uygulama | Klasör | Adres |
| --- | --- | --- |
| Caplo | `caplo/` | https://headbanggg.github.io/Privacy-Policies/caplo/ |
| Colorsona (Android + iOS) | `colorsona/` | https://headbanggg.github.io/Privacy-Policies/colorsona/ |
| Cradlecast | `cradlecast/` | https://headbanggg.github.io/Privacy-Policies/cradlecast/ |
| Discolight (Android + iOS) | `discolight/` | https://headbanggg.github.io/Privacy-Policies/discolight/ |
| El Feneri (Flashlight) | `flashlight/` | https://headbanggg.github.io/Privacy-Policies/flashlight/ |
| Metalix (Android + iOS) | `metalix/` | https://headbanggg.github.io/Privacy-Policies/metalix/ |
| Oktavia | `oktavia/` | https://headbanggg.github.io/Privacy-Policies/oktavia/ |
| QRicket | `qricket/` | https://headbanggg.github.io/Privacy-Policies/qricket/ |
| Typeverse | `typeverse/` | https://headbanggg.github.io/Privacy-Policies/typeverse/ |
| Wakepad | `wakepad/` | https://headbanggg.github.io/Privacy-Policies/wakepad/ |

Veri silme sayfaları (Play Console > Data safety > veri silme bağlantısı):

- QRicket: https://headbanggg.github.io/Privacy-Policies/qricket/delete/
- Typeverse: https://headbanggg.github.io/Privacy-Policies/typeverse/delete/

## Yeni uygulama eklemek

1. `<uygulama>/index.html` oluşturun (örnek: `typeverse/index.html`, Türkçe `#tr` ve İngilizce `#en`).
2. Kökteki `index.html` listesine ve bu tabloya ekleyin.
3. Play Console > App content > Privacy policy alanına klasörün adresini girin.

Uygulamada veri toplama değişince (yeni analytics event'leri, reklam, yeni SDK) o uygulamanın
politikası da güncellenmeli ve yürürlük tarihi her iki dilde değiştirilmeli.

- Oktavia event listesi: `~/Downloads/Oktavia/CLAUDE.md` ("Firebase" bölümü) ve `app/.../analytics/Analytics.kt`
- Typeverse event listesi: `~/AndroidStudioProjects/Typeverse/docs/FIREBASE.md`
- Discolight event listesi: `~/Documents/GitHub/Discolight` → `MainActivity.kt` (`logSelectContent`) ve
  `~/Documents/GitHub/discolight-ios` → `MainViewModel.swift`
- Metalix event listesi: `~/Downloads/Metalix/android` → `app/.../analytics/Analytics.kt` (`Event`, `Param`)
  ve `MetalixViewModel.kt` (`analytics.log` çağrıları). AdMob banner'ı `metalix.adsEnabled` ile açılır.
- El Feneri event listesi: `~/Documents/GitHub/flashlight-android` → `LightViewModel.kt` (`logEvent` çağrıları)
- Colorsona: event listesi `~/Documents/GitHub/Colorsona` → `app/.../domain/telemetry/AppEvent.kt` ve
  `~/Documents/GitHub/Colorsona-iOS` → `Packages/ColorsonaDomain/Sources/ColorsonaDomain/Telemetry/AppEvent.swift`
  (iki platformda aynı adlar). Dış hizmetler (Wikimedia ünlü fotoğrafları, MediaPipe ölçümleri) Android
  README'sinin "Gizlilik" bölümünde.
- Caplo: event listesi `~/Documents/GitHub/Caplo - Android` → `core/domain/.../analytics/Analytics.kt`
  (`AnalyticsEvent`). Galeri klasörleri `core/data/.../media/GalleryStore.kt`, özel klasörler ve çöp kutusu
  `core/data/.../repository/DefaultLibraryRepository.kt`. AdMob bannerı yalnızca Kütüphane ekranında, Pro
  `core/billing/.../PlayBillingPro.kt` (`caplo_pro`).
- QRicket: event listesi `~/Documents/GitHub/QRicket-Android` → `app/.../domain/telemetry/AppEvent.kt`. Cihazda
  saklananlar ve yedekleme `res/xml/data_extraction_rules.xml`, ML Kit otomatik yakınlaştırma
  `data/camera/CameraSession.kt` (`ZoomSuggestionOptions`).
- Cradlecast: reklam yok. Kullanım istatistiği varsayılan açık, Ayarlar'dan kapatılır. Event listesi
  `~/Documents/GitHub/Cradlecast-Android` → `domain/.../model/Usage.kt` (`UsageEvent`) ve README'nin "Firebase"
  bölümü; oturum event'leri `domain/.../monitor/UsageReporter.kt`. Remote Config `trial_nights`
  (`data/.../remote/FirebaseTrialPolicy.kt`), Pro `data/.../billing/PlayPurchases.kt` (`cradlecast_pro`). Telefonlar
  arası mesajlar `docs/PROTOCOL.md`, cihazda saklananlar `data/.../device/` (SharedPreferences, `FileEventLog`).
  Android yedeklemesi kapalı (`allowBackup=false`). Görüntü ve ses yalnızca yerel Wi-Fi'da, WebRTC ile.
- Wakepad: analytics ve reklam yok. İnternet izni yalnızca Google Play Billing kütüphanesinden geliyor (Pro satın
  alma, `data/billing/PlayBillingPro.kt`, ürün `wakepad_pro`). İzinler `~/Downloads/Wakepad/app/src/main/AndroidManifest.xml`
  (birleşmiş manifestte INTERNET ve ACCESS_NETWORK_STATE billing'den), cihazda saklananlar
  `data/settings/DataStoreSettingsRepository.kt`, görünen ad (telefonun Bluetooth adını değiştirme, Pro)
  `data/hid/BluetoothMouseRepository.kt` (`showName`). Android yedeklemesi açık (`allowBackup`); telefonun asıl
  Bluetooth adı yedeğe girmeyen `noBackupFilesDir` içinde (`di/AppModule.kt`, `@NotBackedUp`). Event'ler
  `domain/analytics/Analytics.kt` içinde tanımlı ama şimdilik hiçbir yere gitmiyor (`NoOpAnalytics`); Firebase
  eklenince politikaya "Kullanım istatistikleri" bölümü eklenmeli.
