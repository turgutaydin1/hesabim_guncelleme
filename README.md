# Hesabım+ — güncelleme kanalı

Bu depo **yalnızca dağıtım içindir**: telefondaki Hesabım+ uygulaması
buradan yeni sürüm olup olmadığına bakar.

İçinde ne var:

- `surum.json` — en son sürümün numarası, APK adı, boyutu ve SHA-256 özeti
- `Hesabim-<sürüm>.apk` — kurulacak dosya

İçinde ne **yok**:

- Kaynak kod (özel depoda: `turgutaydin1/hesabim`)
- İmza anahtarı (`hesabim-release.jks`) ve `key.properties`
- Yedekler, veritabanı, kişisel veri

## Uygulama bunu nasıl kullanıyor

1. Açılışta ve Ayarlar → "Güncellemeleri denetle" ile `surum.json` okunur.
2. `derleme` numarası cihazdakinden büyükse yeni sürüm var demektir.
   Karar **sürüm adına değil derleme numarasına** göre verilir: numara
   her dağıtımda bir artıyor, metin karşılaştırması ise "1.1.10" ile
   "1.1.9" arasında yanılır.
3. APK indirilir, SHA-256 özeti `surum.json`'daki ile karşılaştırılır,
   sonra Android'in kurulum ekranı açılır.

Son "Kur" dokunuşunu Android istiyor; mağaza dışı kurulumu uygulama
sessizce yapamaz.

## Geçmiş neden tutulmuyor

Her sürümün APK'sı ~80 MB. Her dağıtımı git geçmişine eklemek depoyu
sürüm başına 80 MB büyütürdü ve eski dosyalar bir daha silinemezdi.
Bu yüzden `tool/dagit.ps1` buraya **tek commit'lik** bir geçmişle
yazıyor: her yayın öncekinin yerine geçiyor, depo bir APK boyutunda
kalıyor.
