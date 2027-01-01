# Blokzen: devir teslim ve iOS yayın rehberi

Bu dosya, oyunu geliştirecek ve App Store'a çıkaracak kişi için tek başvuru noktasıdır. Oyun kodu, Android ve iOS projeleri aynı repoda durur.

## 1. Proje nedir

Blokzen: 8x8 tahtada blok yerleştirme bulmacası (Block Blast tarzı). Reklamsız, çevrimdışı çalışır, ücretli satılması planlanıyor (yaklaşık 1 dolar). Oyun bir web oyunu (`src/`, Vite), Capacitor ile hem Android hem iOS uygulamasına sarılıyor. Tek kod tabanı iki platformda da çalışır, oyun ve tasarım değişikliklerinin hepsi `src/` içinde yapılır.

Klasör yapısı, yeni mod ve tema ekleme adımları `README.md` içinde.

| Yer | Ne var |
| --- | --- |
| `src/` | Oyunun tamamı (modlar, temalar, ses, arayüz, kayıt sistemi) |
| `android/` | Android projesi |
| `ios/` | iOS projesi (Xcode'da açılır, ama Mac olmadan da GitHub derler) |
| `assets/` | İkon, açılış ekranı ve mağaza görsellerinin kaynakları ve üretici betikler |
| `docs/privacy.html` | Gizlilik politikası (mağazalar bir adres ister, bir yerde yayınlanmalı) |
| `docs/ui-refresh.md` | Arayüz yenileme notları |
| `PLAY_RELEASE.md` | Google Play öncesi liste (Android'e özel, mantığı iOS'a da yarar) |
| `.github/workflows/` | Otomatik derlemeler (aşağıda) |

## 2. Günlük çalışma (Mac gerekmez)

1. Repoyu klonla, `npm install` çalıştır.
2. `npm run dev` ile oyunu tarayıcıda aç. Kaydedince sayfa kendiliğinden yenilenir. Aynı ağdaki telefondan da açılabilir. Tasarım ve oyun işleyişi değişikliklerinin çoğu bu şekilde test edilir.
3. `npm test` ile tüm modları ve temaları otomatik oynatan testleri çalıştır. Push etmeden önce geçmeli.
4. Değişiklikleri önce ayrı bir dalda (branch) yap, sonra pull request aç.

Dikkat edilecekler:
- Kayıt anahtarlarını ve `src/themes/catalog.js` içindeki tema sırasını değiştirme. Kayıtlar buna bağlı, bozulursa oyuncuların ilerlemesi silinir.
- Metin eklersen iki dili de ekle, `npm run check:i18n` eksikleri yakalar.
- Her iki platforma da gidecek bir işi `src/` dışında (ör. sadece `ios/` içinde) yapma, gerekmedikçe.

## 3. iPhone'da deneme (Mac olmadan)

`ios-test.yml`, `main` dalına her push'ta GitHub'ın kendi Mac sunucusunda imzasız bir `Blokzen.ipa` üretir (Actions sekmesi, ayrıca Releases sayfasında `ios-latest`). Bunu iPhone'a kurmak için:

1. Bilgisayara Sideloadly'yi kur (Windows ve Mac için var).
2. iPhone'u kabloyla bağla, IPA dosyasını Sideloadly'ye sürükle, kendi Apple ID'nle imzalat.
3. Ücretsiz Apple ID ile kurulan uygulama 7 gün çalışır, sonra yeniden kurman gerekir.

Bu sürümde geliştirici modu açıktır (menü başlığına 7 kez dokun). Mağaza sürümünde yoktur.

## 4. App Store'a çıkış (Mac olmadan)

Apple şartları: yıllık ücretli Apple Developer Program üyeliği gerekir (developer.apple.com). Kurumsal değil, bireysel üyelik yeterli.

Sıra:
1. **Apple Developer hesabı aç.** Uygulamanın hangi hesaptan çıkacağı ve gelirin kime gideceği 6. bölümdeki karara bağlı.
2. **Bundle ID belirle.** Şu an `com.cinaraksoy.blokzen`. Farklı bir hesaptan çıkacaksan değiştir: `capacitor.config.json` içindeki `appId` ve `ios/App/App.xcodeproj/project.pbxproj` içindeki `PRODUCT_BUNDLE_IDENTIFIER` (iki yerde). Yayından sonra değişmez, baştan düşün.
3. **App Store Connect'te uygulama kaydı oluştur** (ad, bundle ID, dil, fiyat).
4. **API anahtarı üret.** App Store Connect, Users and Access, Integrations, App Store Connect API bölümünde "App Manager" ya da "Admin" yetkili bir anahtar oluştur. `.p8` dosyasını bir kez indirebilirsin, kaybetme.
5. **GitHub'a dört secret ekle** (repo Settings, Secrets and variables, Actions): `APPSTORE_KEY_ID`, `APPSTORE_ISSUER_ID`, `APPSTORE_KEY_P8` (dosyanın tüm metni), `APPLE_TEAM_ID`.
   Not: Kişisel hesaptaki bir repoda collaborator'lar Secrets bölümüne erişemez, yalnızca repo sahibi ekleyebilir. Apple anahtarı Belinay'da kalsın diye en temizi, Belinay'ın repoyu kendi hesabına fork edip secret'ları orada ekleyerek `ios-release.yml`'yi kendi fork'unda çalıştırması. Günlük geliştirme yine ana repodaki dallar ve pull request'lerle sürer.
6. **Sürümü yükselt ve etiketle.** `package.json` içindeki `version` değerini artır, sonra `v<sürüm>` etiketi at. `ios-release.yml` imzalı derlemeyi yapıp TestFlight'a yükler. İmzalama otomatiktir, sertifikayı Xcode sunucuda kendisi oluşturur.
7. **TestFlight ile gerçek iPhone'da dene.** Sonra App Store Connect'ten incelemeye gönder.

Mağaza için hazırlanacaklar: 1024x1024 ikon (kaynak `assets/icon-only.png`), iPhone ekran görüntüleri, açıklama, yaş derecelendirmesi, gizlilik politikası adresi (`docs/privacy.html` yayınlanarak), "App Privacy" formu (reklamsız ve çevrimdışı olduğu için kısa), fiyat.

**Önemli uyarı:** `ios-release.yml` ve `ios-test.yml` henüz hiç çalıştırılmadı, Mac olmayan bir ortamda yazıldı. İlk denemede küçük hatalar çıkması normal (Xcode sürümü, imzalama izinleri gibi). Hata çıkarsa Actions günlüğündeki mesajı Claude'a ya da bir geliştiriciye göster, genelde tek satırlık düzeltme olur. Yayına çıkmadan önce oyunun iPhone'daki görünümü (çentik ve alt çubuk boşlukları, durum çubuğu renkleri) gerçek cihazda mutlaka kontrol edilmeli, çünkü bunlar Android'de denendi, iOS'ta denenmedi.

Olası inceleme riski: Apple, yalnızca bir web sitesini saran uygulamaları reddedebilir. Oyun çevrimdışı, titreşimli, yerel ses ve kayıt sistemiyle çalıştığı için normalde sorun olmaz, ama reddedilirse gerekçesine göre düzeltilir.

## 5. Android yayını

Android tarafı `PLAY_RELEASE.md` ve `release.yml` ile yürür. İmza anahtarı (`.jks`) ve şifreleri repoda yoktur, yalnızca Android'i yayınlayan kişide ve GitHub Secrets'ta durur. Başkasıyla paylaşma.

## 6. Anlaşılması gerekenler (yazılı olarak netleştirin)

- **Kim hangi mağaza hesabından yayınlıyor?** Gelir, uygulamanın yayınlandığı hesaba düşer. Gelir ortak olacaksa oran ve ödeme şekli baştan yazıya dökülmeli. Oran: _(buraya yazılacak)_.
- **Türkiye'de vergi:** Ücretli uygulama geliri beyan gerektirebilir. Mağazaların ödeme profilleri de vergi bilgisi ister. Yayından önce bir mali müşavire danışın.
- **Telif ve sahiplik:** Kod ve görsellerin kime ait olduğunu, kimin değişiklik yaptığını not edin. Yazı tipi (Baloo 2) açık lisanslıdır, ama kullandığınız diğer görsel ve sesleri de kontrol edin.
- **Ortak karar:** Fiyat (iki platformda aynı mı), yayın tarihi ve büyük tasarım değişiklikleri.

## 7. Açık işler

- [ ] Gizlilik politikası sayfasını yayınla ve adresini mağazalara gir.
- [ ] iOS'ta ilk TestFlight derlemesi ve gerçek cihaz kontrolü.
- [ ] iPad desteğinin istenip istenmediğine karar ver (şu an iPad'de de çalışır, yatay ve dikey döner).
- [ ] Mağaza görselleri (ekran görüntüleri, açıklama metni).
