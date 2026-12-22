# Ajan kuralları (Codex, Claude ve diğerleri)

## iPhone uygulaması / imzalı IPA istenirse

Bu depoda GitHub Actions ile iOS derlemesi YAPMA, sertifika veya GitHub Secret isteme.
GitHub Actions macOS dakikası bitti; Apple imza sertifikası yalnızca imza merkezinde var.

Tek imza merkezi: özel depo `gokhangeo/rea` + Codemagic (otomatik Ad Hoc imza).

Yapılacaklar:
1. `gokhangeo/rea` deposunu aç (bu depoyla birlikte erişimin var). Yeni dal aç.
2. Uygulamayı `rea/<uygulama-adi>/` klasörüne koy. Web uygulaması ise örnek: `rea/ajandam/`
   (`www/` web dosyaları, `ios/project.yml` XcodeGen projesi, `ios/Kaynak/` Swift kabuğu).
   Web dosyalarını kopyalamak yerine derlemede bu depodan da çekebilirsin
   (bkz. `rea/codemagic/ajandam.sh` içindeki `curl` satırı).
3. `rea/codemagic/<uygulama>.sh` betiğini `rea/codemagic/ajandam.sh` veya `sesli.sh` örneğiyle yaz
   (adımlar: hazirlik, derle, imzala, yayinla; ortak işlevler `codemagic/ortak.sh` içinde).
   Paket kimliği `com.gokhan.<ad>` biçiminde olsun; Ad Hoc profil her derlemede ASC API ile üretilir.
4. `rea/codemagic.yaml` içine `ajandam-ios` örneğindeki gibi bir iş akışı ekle
   (`triggering: *main_push`, `when.changeset` yalnız o klasör).
5. Görev bitince kullanıcıya düğme bastırma: GitHub bağlayıcısıyla rea'da adı `codex/` ile başlayan
   dalda, taslak OLMAYAN bir PR'ı kendin aç. rea'daki "Codex otomatik birleştir" iş akışı testleri çalıştırır,
   geçerse main'e birleştirir; Codemagic derler, imzalar ve https://gokhangeo.github.io/imzali/ sayfasına
   "Yükle" kartı olarak koyar. Bu depodaki değişiklikler için de aynı şekilde kendin PR aç.
6. Ayrıntılar: `rea/codemagic/BENIOKU.md`.

Zaten rea'da iOS sürümü olan uygulamalar (yeniden kurma, mevcudu güncelle):
ajandam (NOT), sesli, buyutec, yaver, reis-tarayici, nefes, asistan, reis, ucuzu-nerde, kivilcim,
clips, netlik, turkiptv, gplay, zip-zip, turbo-kosu, klavye.

## Güvenlik
- Parola, özel anahtar, .p12, .p8 veya token'ı depoya, README'ye ya da sohbete yazma.
- `rea` içindeki `signing.enc` ve `*.mobileprovision` dosyalarına dokunma.
