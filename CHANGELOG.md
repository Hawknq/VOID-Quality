# Sürüm notları

## v1.6.0
- **Otomatik sinema modu:** OYNATMA sekmesinde yeni anahtar. Video sayfası açılınca YouTube'un sinema moduna geçer; zaten sinemadaysa ya da pencere darsa dokunmaz.
- **Sonraki videoyu otomatik oynatma:** YouTube'un "Otomatik oynat" anahtarını kapatır.
- İkisi de her video için bir kez uygulanır (sonra elle değiştirirsen karışmaz), reklam sürerken bekler, Shorts ve gömülü videolarda çalışmaz. Açıkken ayarı değiştirince hemen uygulanır.
- OYNATMA sekmesi bölümlere ayrıldı: Hız ve ses · Sinema ve otomatik oynatma · Otomatik altyazı.
- Ayar yedeği yeni ayarları da içerir (gelen veri doğrulanır). Yeni izin yok.

## v1.5.0
- **Kayıtlı ses:** SES sekmesinde ses seviyesi ve ekolayzırı **tüm siteler** ya da **yalnızca o site** için kaydet. Kayıt, açtığın her yeni sayfada ve yenilemede kendiliğinden uygulanır; tarayıcıyı kapatıp açsan da kalır.
- Öncelik: sekmede elle yaptığın ayar, sonra site kaydı, sonra tüm siteler kaydı. **%100'e sıfırla** o sekmede kaydı kapatır.
- Kayıtlar popup'ta görünür, × ile silinir; Alt+Shift+↑/↓ kısayolları kayıtlı sesten devam eder.
- Ayar yedeği kayıtlı sesleri de içerir (gelen veri doğrulanır, en fazla 200 site).
- Kayıtlı ses uyarısız modda uygulanır. Şifreli seslerde (Spotify, Netflix) uyarı çıkar ve Güçlü mod önerilir; Güçlü mod tarayıcı kuralı gereği kendiliğinden başlamaz.
- Yeni izin yok; veriler yalnızca tarayıcının yerel depolamasında.

## v1.4.1
- **Brave, Chrome ve Opera uyumu:** manifest'e en düşük Chromium sürümü eklendi (116; sekme sesi yakalama bunu ister). Kurulum adımları üç tarayıcı için yazıldı. Kod ve izinler değişmedi.

## v1.4.0
- **Ses dengeleyici:** SES sekmesinde Kapalı / Yumuşak / Güçlü. Videolar arası ses farkını eşitler, ani yüksek sesleri bastırır; sekme ses çubuğuyla birlikte çalışır. Uyarısız ve Güçlü modda geçerli.
- **Otomatik altyazı:** OYNATMA sekmesinde dil, "yoksa çevir" ve boyut seçeneği. Seçtiğin dilde altyazıyı, yoksa otomatik altyazıyı, yoksa çeviriyi dener. Her video için bir kez uygulanır; elle değiştirirsen karışmaz.
- Ayar yedeği yeni ayarları da içerir (gelen veri doğrulanır).
- Mevcut kalite, ses ve görüntü mantığı değişmedi; yeni izin yok.

## v1.3.0
- **Yeni logo ve tasarım:** vizör köşeleri + yükselen kalite çubukları; popup'ta ikonlu sekmeler, yenilenmiş başlık.
- **Kalite merdiveni:** vizörde o anki kalite ve hedef kalite basamak olarak gösterilir.
- **Hızlı profiller** (Oyun, Film, Maksimum, Tasarruf) Kalite sekmesinde.
- **Klavye kısayolları:** Alt+Shift+↑ / ↓ ses ±%25, Alt+Shift+0 sıfırla; sayfada kısa ses göstergesi.
- Hız seçeneklerine **0.75×** ve **4×** eklendi.
- **Ayar yedeği:** Genel sekmesinde ayarları kopyala / yapıştırıp yükle (gelen veri doğrulanır).
- Mevcut ayarlar, ses motoru ve kalite mantığı değişmedi.

## v1.2.4
- İlk GitHub yayını.
- FPS’e göre otomatik kalite (60 FPS ve 30 FPS için ayrı hedef), Premium tercih.
- Her sekmeye ayrı %0–600 ses, Varsayılan / Konuşma / Bas profilleri, uyarısız mod ve Güçlü mod.
- Hız hafızası, kanal başına ses hafızası.
- Görüntü hazır ayarları (Canlı, Sinema, Gece, Keskin) ve özel ayar.
- Shorts, gömülü video ve mini oynatıcı desteği; köşede kalite yazısı.
