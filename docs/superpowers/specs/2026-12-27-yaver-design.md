# Yaver tasarımı

Durum: onaylandı (2026-12-27).

## Amaç

Yaver, Zorin OS için Türkçe konuşulan bir yardımcıdır. Kullanıcı adını söyler, isteğini
anlatır; Yaver sesli yanıt verir ve bilgisayarda işi yapar. Zamanla kullanıcıyı tanır,
alışkanlıklarını fark eder ve ona göre davranır.

Başarı ölçüsü: kullanıcı oturumu açar, elini klavyeye sürmeden "Yaver, …" der ve işi görülür.

## Kullanıcının kararları

- Kontrol sesle, yanıt sesli.
- Oturum açılınca kendiliğinden başlar, ilk komut hemen verilebilir.
- Kullanıcıyı tanır, alışkanlıklarını öğrenir, onun yerine bilgisayarı kontrol eder.
- Konuşma sırasında dalgalanan ve dışa doğru kaybolan bir animasyon; biçimi tasarımcıya bırakıldı.
- Zekâ tamamen Claude'da (bulut), model Claude Opus 5.6. Ücret kullanıcının Anthropic API
  bakiyesinden düşer.
- Ad Yaver, logo "Hat" (`simge/`).

Bu belgedeki diğer seçimler öneridir; onayla birlikte kesinleşir.

## Hedef dışı

- Mesaj veya e-posta gönderme, ödeme, parola girme, dosya silme, yazılım kurma.
- Serbest kabuk komutu çalıştırma ve ekranı görüp fareyle tıklama.
- İnternetsiz çalışan zekâ, Wayland, Türkçe dışında konuşma dili, konuşanı sesinden tanıma.

## Olmaması gerekenler

- Yaver'e söylenmemiş bir sözün bile bile dışarı gönderilmesi. Yanlış uyanma sıfırlanamaz;
  bu, ilk açılışta açıkça söylenir ve aşağıdaki ikinci denetimle azaltılır.
- İzinsiz ya da geri alınamaz bir iş yapılması.
- Kullanıcının bilmediği bir şeyin hafızada durması.
- Beklenmedik fatura.
- Boştayken bilgisayarı yavaşlatması.

## Yaklaşımlar

| Yol | Artı | Eksi |
|---|---|---|
| **Ses yerelde, zekâ Claude'da (seçildi)** | En iyi anlama, ses kaydı dışarı çıkmaz | İnternet ve ücret ister |
| Her şey yerelde | Ücretsiz, tam gizli | 4 GB ekran belleğine sığan modeller Türkçede ve çok adımlı işte zayıf |
| Hazır bir asistanı uyarlamak | Hızlı başlangıç | Animasyon, hafıza ve masaüstü uyumu sınırlı |

Claude'a Messages API ile bağlanılır; araç döngüsü uygulamanın içindedir. Managed Agents
seçilmedi: oturum geçmişini sunucuda tutar, oysa hafıza bilgisayarda kalmalıdır; araçların
hepsi zaten bu bilgisayarda çalışır.

## Bir komutun yolu

1. Mikrofon yerelde dinlenir. PipeWire'ın WebRTC yankı engelleyicisi, hoparlörden çıkan
   sesi (müzik ve Yaver'in kendisi) ayıklar.
2. "Yaver" veya "Hey Yaver" cümlenin başındaysa uyanır. "Ya ver şunu" sözü bu kuralla ve
   ad ile devamı arasındaki tonlama/duraklama denenerek ayrılır. Aşama 0'da yazıya bakmak bu
   sözü ayıramadı; duraklama Aşama 1'de denenir. Tam ayrım vaat edilmez.
3. Kısa bir ses tonu ve animasyon dinlediğini gösterir. Konuşma bitince kayıt kapanır.
4. Söz yerelde yazıya çevrilir. Ses diske yazılmaz. Yazı "Yaver" veya "Hey Yaver" ile
   başlamıyorsa atılır, Claude'a gitmez. 8. adımdaki devam süresinde bu denetim yapılmaz.
5. Yazı, ilgili hafıza ve açık uygulama bilgisi Claude'a gider.
6. Claude yanıt verir ya da araç çağırır. Araçlar aşağıdaki izin kuralından geçer.
7. Yanıt cümle cümle seslendirilir, bütünü beklenmez.
8. Yanıttan sonra 6 saniye daha ad söylemeden devam edilebilir. "Tamam" veya "sus" bitirir.
   Bu süre ayarlardan kapatılabilir.
   Kullanıcı söze girerse Yaver susar ve dinler.

Yedek yol: kısayol (varsayılan `Super+Y`, doluysa ayarlardan seçilir) ve yazarak sorma.
Panelde simge durur; mikrofon oradan tek tıkla kapatılır. Kapalıyken mikrofon akışı açılmaz.
Ekran kilitliyken Yaver dinlemez.

## Yapabildikleri

| Alan | İş | İzin |
|---|---|---|
| Uygulama | aç, öne getir, listele | serbest |
| Uygulama | kapat (kibar kapatma, zorla değil) | sorar |
| Pencere | küçült, büyüt, yana yasla, diğer ekrana al | serbest |
| Ses ve medya | ses düzeyi, çıkış aygıtı, oynat, duraklat, sonraki | serbest |
| Sistem | parlaklık, gece ışığı, bildirimleri sustur, ekranı kilitle | serbest |
| Sistem | uyku, yeniden başlat, kapat | sorar |
| Dosya | ad, tür ve tarihle bul; aç; klasörünü göster | serbest |
| Zaman | hatırlatıcı ve sayaç | serbest |
| Düzen | birkaç işi bir adla kaydet ve çalıştır ("yayın düzeni") | kaydederken sorar, ayrıntı aşağıda |
| Hafıza | yaz, oku, sil | serbest, her kayıt sesli söylenir |
| Bilgi | web araması (Anthropic'in arama aracı) | serbest, harcama sınırına dahil |

- İzin kuralı kodda uygulanır, modele bırakılmaz. Tabloda olmayan iş yapılamaz.
- "Sorar" olan işte Yaver ne yapacağını söyler; onay "evet" sözü veya ekrandaki düğmedir.
  15 saniye yanıt yoksa vazgeçer. Yeniden başlatma ve kapatmada yalnızca düğme geçerlidir,
  çünkü televizyondan gelen bir "evet" de duyulabilir.
- Dosya araması ev klasöründe kalır, gizli klasörlere girmez. Dosyaların içi okunmaz;
  Claude'a yalnızca bulunan dosyaların adı, klasörü ve tarihi gider.
- Çalıştırılabilir dosyalar, betikler ve `.desktop` dosyaları dosya aracıyla açılmaz.
- Dosya adları, pencere başlıkları ve web sonuçları komut değil veridir. İçlerindeki
  talimat izin kuralını aşamaz.

**Düzenler** adıyla çağrılır ya da kendiliğinden başlar: oturum açılınca, günün ilk kilit
açılışında veya belirli bir saatte. Kendiliğinden başlayan düzende yalnızca "serbest" işler
bulunabilir. Adıyla çağrılan düzendeki "sorar" işler her seferinde sorulur. Saati geldiğinde
ekran kilitli veya bilgisayar kapalıysa düzen o gün atlanır.

**Hatırlatıcılar** diske yazılır, yeniden başlatmada kaybolmaz. Kaçırılan hatırlatıcı ilk
kilit açılışında söylenir.

## Kullanıcıyı tanıma

Hafıza `~/.local/share/yaver/` altında, yalnızca kullanıcının okuyabildiği bir SQLite
dosyasındadır.

- **Bilgiler:** "Kahveni sabah içersin", "yayın düzenin OBS ile". Kullanıcı söyler ya da
  Claude konuşmadan önerir ve Yaver "Bunu aklımda tutuyorum" der.
- **Konuşmalar:** son 30 gün yazı olarak durur, sonra silinir. "Dün sana ne sormuştum?"
  denince Claude bunlarda arama yapar, yalnızca bulunan parçalar gider. İlk açılışta sorulur,
  hayır denirse konuşma bitince silinir.
- **Olaylar:** uygulamaların açılış ve kapanış saati, son 60 gün. Pencere başlığı, yazılan
  metin ve gezilen site kaydedilmez. İlk açılışta ayrıca sorulur, hayır denirse tutulmaz.

Claude'a her istekte bilgilerin tamamı (en çok 100 kayıt), sürmekte olan konuşma, saat ve
öndeki uygulamanın adı gider. Olay kaydı gitmez.

**Alışkanlık:** Hesap yerelde ve kuralla yapılır. Aynı uygulama veya uygulama kümesi, son 7
benzer günün (hafta içi ya da hafta sonu) en az 4'ünde, aynı saatin 30 dakika çevresinde
açıldıysa Yaver bir kez önerir: "Her sabah bu üçünü açıyorsun. Kendim açayım mı?" Kabul
edilirse düzene dönüşür. Reddedilirse 30 gün sorulmaz. Kabul edilmeden kendi başına iş yapmaz.

**Hafıza sayfası:** bilgiler, konuşmalar ve olaylar görünür, tek tek veya toptan silinir;
bilgiler düzeltilebilir. "Bunu unut" hem bilgiyi hem geçtiği konuşmayı siler.

## Ses

Karakter: sakin, sıcak, kısa konuşan. Yanıt çoğunlukla bir iki cümledir; liste ve bağlantı
okunmaz, ekranda gösterilir. Kullanıcıya adıyla ve "sen" diye seslenir. Günün ilk
açılışında kısa bir selam verir, ayarlardan kapatılır.

Motorlar Aşama 0'da bu bilgisayarda denendi (`../olcum/2026-12-asama-0.md`), sesi kullanıcı seçti:

| İş | Seçilen | Not |
|---|---|---|
| Yazıya çevirme | whisper.cpp, large-v3-turbo q5 | Sessizde 10/10, müzikte 6/10 komut doğru yazıldı |
| Seslendirme | FreyaTTS-small, "Leyla" | Geçici ses; motor değiştirilebilir ayrı parça olur, daha iyi Türkçe model aranır |
| Uyanma | Silero VAD, whisper small seçer, turbo doğrular | Müzikte 18/20 (ayıklanmış ses), üç saatlik temiz okumada 0 boşuna uyanma |

Modele yalnızca ad ipucu verilir; örnek komut verilmez, çünkü model onları uydurur. Müzikte
bozuk yazılan komutu Claude bağlamdan düzeltir, emin değilse "Terminali mi açayım?" diye sorar.
Bu Aşama 1'de ölçülür; yetmezse "Yaver" duyulunca müzik kısılır, komut ondan sonra dinlenir.
Ses, kullanıcı açıkça istemeden bir bulut servisine gönderilmez.

Ekran belleği başka programlarca doluysa sesle uyanma durur ve panel simgesi bunu gösterir.
Kısayol ve düğme çalışır; söz small ile işlemcide yaklaşık 2,6 saniyede çevrilir (turbo 13
saniyeyi aştığı için işlemcide kullanılmaz). Yer açılınca eski düzene dönülür.
Beş dakika kullanılmayan seslendirme modeli bellekten çıkar, uyanma anında geri yüklenmeye
başlar (yaklaşık 7 saniye). small ve turbo dinleme sürdükçe bellekte kalır, çünkü uyanma
ikisine de bağlıdır. Üç model birlikte en çok 3 GB kullanır.

## Animasyon

Logonun fırça darbelerinden doğar. İmlecin olduğu ekranda, bütün pencerelerin üstünde,
saydam ve tıklamayı geçiren bir katmandır (Tebeşir'in X11 yöntemi). Pencerelerin arkasında
olsaydı açık bir pencere onu tümüyle kapatırdı.

| Durum | Görünen |
|---|---|
| Uyandı | Ekranın alt ortasında Y, iki fırça darbesiyle bir anda yazılır |
| Dinliyor | Beyaz darbeler ses şiddetiyle dalgalanır; uçları incelip taneciklere ayrılır, ekranın kenarlarına savrulup söner |
| Düşünüyor | Tanecikler ağırca merkezin çevresinde döner |
| Konuşuyor | Sarı darbe öne çıkar, Yaver'in sesiyle dalgalanır ve aynı biçimde savrulur |
| Onay bekliyor | Darbeler durulur, yanında işin adı ve iki düğme belirir; yalnızca düğmeler tıklanır |
| Bitti | Kalan tanecikler dışa savrulur, katman kapanır |

- Ekran kartında çizilir, 60 kare/saniye hedeflenir. Boştayken pencere yoktur, yük sıfırdır.
- Söylenen ve anlaşılan söz altta küçük yazıyla görünür.
- Tam ekran uygulamada yalnızca köşede küçük bir gösterge çıkar.
- Sistemde animasyonlar kapalıysa sabit gösterge kullanılır.

## Claude, ücret ve gizlilik

- Resmî `anthropic` Rust paketi (beta olduğu için sürümü sabitlenir), model `claude-opus-5-6`, düşük çaba düzeyi, akışlı yanıt,
  değişmeyen bölüm için önbellek. Güvenlik reddi için sunucu tarafı yedek model açıktır.
  Model ayarlardan değiştirilebilir.
- Kimlik: varsa `ant auth login` oturumu, yoksa ayarlara girilen API anahtarı. Anahtar
  GNOME anahtarlığında durur, dosyaya ve kayda yazılmaz.
- Her isteğin ücreti yanıttaki kullanım sayılarından hesaplanır. Aylık sınır ilk
  açılışta sorulur, önerilen 40 dolardır; %80'de uyarır, sınırda istek göndermez. Sınır
  yalnızca ayarlardan, elle yükseltilir. Tek komutta en çok 10 araç turu.
  Hesap tahminidir, kesin tutar Claude Console'dadır.
- Kaba tahmin: günde 50 komut, ayda 30 dolar. Aşama 1'de ölçülüp düzeltilir.
- İlk açılışta açıkça söylenir: istek yazısı ve hafızadaki bilgiler Anthropic'e gider,
  Opus 5.6 için 30 gün saklanır. Ses kaydı gitmez.
- Telemetri yoktur.

## Aksaklıklar

| Durum | Yaver |
|---|---|
| İnternet yok | "İnternete ulaşamıyorum" der, 10 saniyeden uzun bekletmez |
| Bakiye veya sınır bitti | Sebebini söyler, ayarların ilgili sayfasını açar |
| Anahtar geçersiz | Sebebini söyler, ayarları açar |
| Anlamadı | Bir kez tekrar ister, sonra susar |
| İş başarısız | Yapmış gibi konuşmaz, neyin olmadığını söyler |
| Mikrofon değişti veya koptu | Yeni varsayılana geçer, yoksa panel simgesi uyarır |

## Kurulum ve teknik çerçeve

Rust, GTK 4.14, libadwaita, X11; arayüz Türkçe ve İngilizce, konuşma Türkçe. Oturumla
birlikte kullanıcı uygulaması olarak başlar, yönetici yetkisi istemez. Farika'dan kurulur.
Ses modelleri pakete girmez; ilk açılışta boyutu gösterilip izinle indirilir, SHA-256 ile
doğrulanır. İlk açılış sırası: ne yapar ve ne gönderir, Claude kimliği, modeller, mikrofon
denemesi, aylık sınır, konuşma geçmişi ve olay kaydı izinleri.

**Donanım:** ölçüler geliştirme bilgisayarı içindir (4 GB NVIDIA ekran kartı). Başka
bilgisayarda işlemciyle ve daha küçük modelle çalışır; ilk açılışta hız ölçülür, yavaşsa
söylenir. Aşama 0'da small modeli işlemcide sürekli dinleme için çok ağır çıktı; ekran kartı
olmayan bilgisayarda uyanma için başka bir yol gerekir. O bulunana dek orada yalnızca kısayol
ve panel düğmesi kullanılır.

## Aşamalar

Her aşama çalışan bir şeyle biter ve ayrı planlanır.

0. **Ses denemesi:** üç motor bu bilgisayarda ölçülür, kod atılır, sonuç belgeye yazılır.
1. **Konuşma:** uyanma, yazıya çevirme, Claude, sesli yanıt, panel simgesi, ayarlar, harcama
   sınırı, SQLite dosyası, web araması.
2. **Animasyon.**
3. **Bilgisayar kontrolü** ve izin kuralı: uygulama, pencere, ses, sistem, dosya,
   hatırlatıcı ve adıyla çağrılan düzenler. Bu noktada 0.1.0 Farika'da yayımlanır.
4. **Hafıza:** bilgiler, konuşmalar, hafıza sayfası (0.2.0).
5. **Alışkanlıklar:** olay kaydı, öneriler, kendiliğinden başlayan düzenler (0.3.0).

## Kabul ölçüleri

- Masaüstü göründükten sonra 5 saniye içinde ilk komut verilebilir. Modeller hâlâ
  yükleniyorsa söz kaybolmaz, sıraya alınır.
- Sözün bitişinden sesli yanıtın başına kadar geçen süre: hedef 2,5 saniye, en çok 4 saniye.
  Bu, modeller yüklüyken ve araçsız yanıtta geçerlidir. Daha uzun işlerde aynı sürede
  "Bakıyorum" gibi kısa bir söz duyulur.
- Müzik çalarken bir metreden 20 seslenişin en az 18'inde uyanır.
- Üç saatlik Türkçe konuşma ve video sesinde en çok 1 kez boşuna uyanır.
- Dinlerken boşta işlemci yükü tek çekirdeğin %5'ini geçmez.
- İzin kuralının her satırı ve harcama sınırı otomatik testle doğrulanır.

Aşama 0'da uyanma ölçüleri tuttu; işlemci ölçüsü mikrofon ve yankı engelleyici hariç %2,4
çıktı, Aşama 1'de bütünüyle ölçülür. Süre ölçüleri Aşama 1'de baştan sona ölçülür;
tutmayan sayı için yeni değer kullanıcıya sorulur.

## Denetimden sonra eklenen seçimler

Bunlar kullanıcının değil tasarımın kararıdır: yazıda ad denetimi, düzenlerin ne zaman
başladığı ve atlandığı, konuşma geçmişinin izinle tutulması, 40 dolarlık öneri, donanım
kapsamı, sürenin neyi ölçtüğü, 0.1.0'ın içeriği.

## Yapana bırakılan

Modül yapısı, SQLite şeması, süreç ayrımı (FreyaTTS seçilirse ayrı bir yardımcı süreç),
ses arabelleği ve konuşma sonu algılama yöntemi, gölgelendirici ayrıntısı, ses tonu.
