# Sürüm notları

## v2.3.0
- 💾 Ayar yedeği: Hakkında penceresinden yedekle, geri yükle
- 🛡️ Sayfadan gelen hız ve ses değerleri sınır kontrolünden geçiyor
- 🐞 Ses değiştirip hemen ayar değiştirince kanalın ses kaydı kaybolmuyor

## v2.2.4
- 🛠️ Sayfaya tıklanmadan ses motoru açılmaya çalışılmıyor; "AudioContext" uyarıları birikmiyor

## v2.2.3
- 🛠️ Güçlü mod açıkken "Bu sitede kapat" ve gece modu artık sese de uygulanır
- 🛠️ Güçlü modda ses dengeleyici iki kez uygulanmıyor

## v2.2.2
- 🎨 Seçtiğin renk artık sekme, bildirim ve rozet simgelerine de uygulanır

## v2.2.1
- 🎨 Yeni logo (gösterge) ve kırmızı tema
- 🎨 Görünüm penceresi: renk, yazı stili ve logo stili seçimi

## v2.2.0
- 🚫 "Bu sitede kapat" anahtarı
- 🎚️ Oyun, Film ve Müzik ekolayzırları (5 bant)
- 🌙 Gece modu: saat gelince ses ve parlaklık kısılır
- 🔍 Yakınlaştır / 21:9 siyah bant kırpma
- ⚡ Tek ekranlık hızlı görünüm
- 🔵 Mavi tema, İngilizce, yeni sürüm bildirimi

## v2.1.1
- Popup başka sitelerde artık "YouTube sekmesi açık değil" demiyor; sitenin adını ve neyin çalıştığını gösteriyor.
- Eklenti açıklaması ve depo sayfası güncellendi: ses ve görüntü YouTube dışında da çalışır.

## v2.1.0
- **Görüntü iyileştirme artık YouTube dışında da çalışır.** Görüntü sekmesindeki "YouTube dışında da uygula" anahtarıyla kapatılabilir.
- **Ses kesilmesi düzeltildi:** videosu başka sunucuya yönlendirilen sitelerde ses ayarı sesi tamamen kesiyordu.
- **Web bileşeni içindeki oynatıcılar** (shadow DOM) artık ses ayarında bulunuyor.
- Popup, YouTube dışındaki sekmede neyin çalıştığını yazıyor.
- Kalite, hız, altyazı ve yayın özellikleri yalnızca YouTube'da. Chrome'da yerel test sayfalarıyla denendi; Brave, Opera ve gerçek sitelerle denenmedi.

## v2.0.0
- **Canlı arayüz:** Popup başlığındaki logoda kalite çubukları sırayla yükselir; sekme geçişleri yumuşak, düğmelere basış hissi eklendi. Sistemde "hareketi azalt" açıksa hepsi kapanır.
- **Kanala özel ayarlar:** Kalite sekmesinde kanal adıyla kayıt; o kanalın videolarında kendi kalite, hız, intro ve outro atlama değerleri geçerli olur.
- **Intro / outro atlama:** Kanal için saniye cinsinden; outro'da video bitmeden önce son kısmı atlar.
- **A-B döngüsü:** Oynatıcıda yeni düğme (veya Alt+Shift+A): iki noktayı işaretle, arası döngüde oynasın.
- **Canlıda geri sar:** Canlı yayında oynatıcıda geri sarma düğmeleri (Alt+Shift+J); Yayın sekmesinden açılıp kapanır.
- **Canlı sohbet süzgeci:** Yayın sekmesinde sohbeti kelimeye göre gizle/göster (Türkçe büyük-küçük harf farkına duyarlı).
- **Kısayol tuşları ayarlanabilir:** Genel sekmesinde canlıya at, A-B ve geri sar için harf seç (tek harf, çakışma denetimli).
- **Ayar yedeği genişledi:** Kanal ayarları ve yeni seçenekler yedeğe girer; içe aktarırken denetlenir.

## v1.9.0
- Yayın sekmesi: **Duraklatıp dönünce canlıya at** seçeneği (10 sn'den uzun beklersen; varsayılan kapalı) ve **Alt+Shift+L** kısayolu.

## v1.8.1
- Yayın sekmesi: yetişme hızı seçilebilir (1.05× / 1.08× / 1.15×) ve sekmenin üstünde canlı durum satırı (yayından kaç sn geride, yetişiliyor mu).
- Tam hata taraması yapıldı; kod hatası çıkmadı. Ayar yedeği yeni ayarları da kapsıyor.

## v1.8.0
- **Yeni "Yayın" sekmesi:** canlı yayınlar için CANLI / gecikme düğmesi, otomatik yetişme (hafif hızlanma) ve canlıya özel kalite hedefi.
- Hepsi yalnızca canlı yayında çalışır; normal videolar ve mevcut ayarlar değişmedi. Otomatik yetişme varsayılan kapalı.

## v1.7.0
- **Fare tekerleği:** Alt+tekerlek ses, Shift+tekerlek hız (0.25×–16×). Varsayılan kapalı.
- **Hız 16×'e kadar:** popup'ta 8× ve 16× düğmeleri.
- **Oynatıcıda ekran görüntüsü ve döngü düğmeleri** (Ayarlar → Oynatma'dan kapatılabilir).
- **Shorts'u gizle** ve **arka planda duraklat** (ikisi de varsayılan kapalı).
- **Deneysel kodek ayarı:** H.264 kullan ya da 60 FPS biçimlerini kapat (sayfa yenilenince etkili; varsayılan kapalı).
- Mevcut ayarlar ve davranışlar değişmedi; yeni ayarlar kapalı ya da zararsız varsayılanlarla gelir.

## v1.6.2
- **Güçlü modda tam ekran:** Chrome, sekmenin sesi yakalanırken (Netflix, Prime Video gibi şifreli sitelerde kullanılan Güçlü mod) sayfadaki tam ekranı yalnızca sekme alanında gösterir; pencere tam ekran olmaz. Eklenti artık yakalanan sekmede tam ekran açılınca pencereyi de tam ekrana alır, kapanınca eski durumuna (normal/büyütülmüş) döndürür. Zaten tam ekrandaysan karışmaz. Yeni izin yok.

## v1.6.1
- **Netflix, Prime Video ve diğer şifreli (DRM) sitelerde ses düzeltmesi:** Şifreli yayın yapan sitelerde (Netflix, Prime Video, Disney+, Max, Hulu, Apple TV, Spotify ve benzerleri) uyarısız mod artık videoya hiç bağlanmaz; bağlansa ses susuyordu. Site listesi, sayfanın şifreli içerik isteğini bildiren olay ve `mediaKeys` birlikte kullanılır.
- Bu sitelerde kayıtlı ses ya da ses ayarı varsa popup'u açınca **Güçlü mod** kendiliğinden devreye girer (tarayıcı kuralı gereği simgeye tıklamak gerekir).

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
