# Oyun Gereksinimleri

## 1. Oyun Dünyası ve Atmosfer

- **WORLD-01 — 2030'da buzla kaplı dünya:** Oyun 2030 yılında, uzun süren aşırı soğuk nedeniyle medeniyetin ve ulaşım ağlarının çöktüğü bir dünyada geçsin.
- **WORLD-02 — İzolasyon:** Terk edilmiş istasyonlar, kesilen telsiz yayınları ve uzakta görülen seyrek ışıklar dünyanın sonu hissini desteklesin.

## 2. Demiryolu ve Keşif

- **RAIL-01 — Kesintisiz tek ana hat:** Dünya, sonsuz biçimde üretilen tek bir devamlı ana demiryolu güzergâhı boyunca ilerlesin. Hat geometrik olarak dümdüz olmasın; doğal kıvrımlar ve eğimler içersin.
- **RAIL-02 — Ara sıra yan hatlar:** Ana hattan ara sıra istasyonlara, depolara veya terk edilmiş araçlara giden yan hatlar ayrılsın.
- **RAIL-03 — Terk edilmiş araçlar:** Yan hatlarda farklı tipte atıl vagonlar ve lokomotifler bulunabilsin.
- **RAIL-04 — Sahiplenme:** Oyuncu bulduğu lokomotif ve vagonları sahiplenip kendi tren dizisine ekleyebilsin.
- **RAIL-05 — Seed ile üretim:** Her dünya bir seed ile üretilebilsin. Aynı seed, aynı demiryolu güzergâhını ve önemli konumları yeniden oluştursun.
- **RAIL-06 — İki yönde serbest sürüş:** Oyuncu daha önce geçtiği hat boyunca geri gidebilsin. İleri veya geri sürüşe sabit bir oyun içi hız sınırı konmasın; ulaşılabilir hız lokomotifin gücü ve durumu, trenin yükü ve hattın eğimi gibi etkenlere bağlı olsun. Makinist NPC engel ve tehlikelere karşı uyarı versin.
- **RAIL-07 — Dünya devamlılığı:** Daha önce üretilmiş hat parçaları seed ile yeniden oluşturulabilsin; oyuncunun araçları sahiplenme ve çevreyi değiştirme gibi kalıcı eylemleri kaydedilsin.
- **RAIL-08 — Tren uzunluğu ve lokomotif sayısı:** Oyuncuya keyfî, görünür bir vagon/lokomotif sayısı sınırı konmasın. Kullanılabilir tren uzunluğu; çekiş gücü, frenleme, kuplör yükü, hat eğimi ve istasyon/yan hat uzunluğu gibi fiziksel ve altyapısal etkenlerle sınırlansın. Performans için gerekirse görünmeyen teknik bir üst sınır bulunsun.
- **RAIL-09 — Aktif sinyaller:** Sinyaller istasyonlarda ve bakımı süren hat kesimlerinde çalışsın; terk edilmiş bölgelerde bazıları arızalı veya enerjisiz olsun. Sinyaller hat doluluğu ve güzergâh durumunu bildirsin; yapay hız sınırı koymasın. İhlal, çarpışma veya raydan çıkma riski doğursun.

### İstasyonlar ve Ticaret

- **ECON-01 — Hat kredisi:** Takas noktalarında geçerli tek bir kurgu para birimi kullanılsın (çalışma adı: Hat Kredisi). Uzak ve izole noktalarda eşya takası da mümkün olsun.
- **ECON-02 — Kazanma ve harcama:** Oyuncu malzeme teslimi, araç kurtarma ve yol üzerindeki yardım işleriyle kredi kazansın; erzak, yakıt, yedek parça ve hizmetlere harcasın.
- **ECON-03 — Geçici istasyon işlevi:** İstasyonlar sürekli ileri giden yolculukta geçici keşif, sığınma, ikmal, ticaret ve hikâye durakları olsun. Terk edilmiş duraklarda erzak ve ipuçları bulunabilsin; nadir faal noktalarda sınırlı ticaret ve onarım hizmeti verilsin. İstasyonları kalıcı olarak tamir edip geri dönmek ana ilerleme şartı olmasın.
- **ECON-04 — Bölgesel stok:** İstasyonların stokları ve fiyatları konum, erişim ve kaynak kıtlığına göre değişsin; her istasyonda her ürün bulunmasın.

## 3. Tren Dizisi, Lokomotifler ve Vagonlar

Tren, oyuncunun hem ulaşım aracı hem de hareketli sığınağı olsun. Oyuncu vagonları bulup tren dizisine ekleyebilsin.

### Lokomotif Tasarım Referansları

Aşağıdaki gerçek marka ve modeller yalnızca geliştirme sırasında tasarım ve enerji türü referanslarıdır. Oyundaki lokomotifler tamamen kurgusal olsun; adları, markaları, logoları, dış siluetleri, renk düzenleri ve parçaları özgün tasarlansın veya farklı referanslardan esinlenerek değiştirilsin. Performans lokomotifin gücüne, durumuna ve trenin yüküne bağlı olsun.

| ID | Gerçek model referansı | Enerji türü referansı | Kurgusal lokomotif için hedef rol |
| --- | --- | --- | --- |
| LOCO-01 | Vossloh G 6 | Dizel-hidrolik | Başlangıç ve manevra lokomotifi; küçük tren dizileri için uygun, gücü sınırlı. |
| LOCO-02 | EMD JT42CWR (Class 66) | Dizel-elektrik | Daha ağır yükleri çekebilen, yakıt gerektiren ana hat lokomotifi. |
| LOCO-03 | Siemens Vectron MS | Katenar elektriği (çok sistemli AC/DC) | Standart elektrikli konfigürasyonda enerjili hatlarda çalışır; enerjisiz hatlarda kullanılamaz. |
| LOCO-04 | Stadler EURODUAL | Çift mod: katenar elektriği ve dizel | Nadir, ileri aşama lokomotifi; enerji hattı olan ve olmayan bölümlerde kullanılabilir. |

Bu enerji türleri de tasarım başlangıç noktalarıdır; nihai kurgusal lokomotiflerin parçaları ve enerji sistemleri oyun gereksinimlerine göre değiştirilebilir. Elektrikli lokomotifler enerjili hat veya uygun bir güç kaynağı olmadan kullanılamasın. Jeneratör vagonu trenin yardımcı elektrik sistemlerini beslesin; katenar elektriğinin veya lokomotif çekiş gücünün yerine geçmesin.

### Vagon Türleri

| ID | Vagon türü | İşlev |
| --- | --- | --- |
| WAGON-01 | Jeneratör vagonu | Tren için elektrik üretir. |
| WAGON-02 | Yaşam/yolcu vagonu | Oyuncuya trende uyuma, ısınma ve toparlanma alanı sağlar. |
| WAGON-03 | Akaryakıt vagonu | Akaryakıtı depolar ve taşır. |
| WAGON-04 | Kapalı yük vagonu | Erzak, alet, yedek parça ve hava koşullarından korunması gereken yükleri taşır. |
| WAGON-05 | Su tankeri | Yüksek miktarda su taşır; donmayı önleyen yalıtım veya ısıtma gerektirir. |
| WAGON-06 | Atölye/bakım vagonu | Alet ve yedek parça depolar; sahada temel tamir ve modül değişimini destekler. |
| WAGON-07 | Düz platform/tomruk vagonu | Büyük enkazları ve, ağaç kesme sistemi eklenirse, kütükleri taşır. |
| WAGON-08 | Kar temizleme/bakım vagonu | Yoğun kar veya belirli ray engellerini temizlemeye yarar; ilk sürüm sonrası eklenebilir. |

## 4. Simülasyon ve Fizik

- **SIM-01 — Fizik tabanlı tren hareketi:** Çekiş, hızlanma, yavaşlama ve duruş; lokomotif gücü, toplam tren kütlesi, eğim ve yuvarlanma direncine bağlı olsun.
- **SIM-02 — Tekerlek-ray tutuşu:** Kar, buz ve ray koşulları tekerleklerin tutuşunu etkilesin; patinaj ve çekiş kaybı fiziksel koşullardan doğsun.
- **SIM-03 — Frenleme ve tren dizisi:** Fren performansı lokomotifin ve vagonların durumuna, trenin uzunluğuna ve yüküne bağlı olsun; vagonların fren tepkileri tren davranışını etkilesin.
- **SIM-04 — Viraj ve devrilme/deray riski:** Hız, tren ağırlığı ve hat geometrisi virajlardaki güvenliği etkilesin. Aşırı zorlamanın sonucu yapay hız sınırı yerine fiziksel kontrol kaybı veya raydan çıkma riski olsun.
- **SIM-05 — Durum ve hava etkisi:** Lokomotifin aşınması, arızaları, soğukta çalıştırılması ve çevre koşulları performansını etkilesin.
- **SIM-06 — İleri/geri hız:** Sabit, yapay bir hız limiti uygulanmasın. Ulaşılabilir hız; lokomotif, tren yükü, eğim, tutuş ve mekanik durumdan doğal olarak doğsun.
- **SIM-07 — NPC tutarlılığı:** Makinist NPC de oyuncuyla aynı tren fiziği, çekiş ve frenleme sınırlarına tabi olsun; fizik kurallarını atlayarak hareket etmesin.
- **SIM-08 — Gerçekçilik ve okunabilirlik:** Derin simülasyon oyuncuya anlaşılır ses, animasyon, gösterge ve geri bildirimlerle anlatılsın; gerçekçilik belirsiz veya keyfî cezalara dönüşmesin.
- **SIM-09 — Kaza hasarı:** Çarpışma, raydan çıkma ve sert manevralar lokomotiflere, vagonlara, kuplörlere, boji/tekerleklere ve frenlere hasar verebilsin. Hasarın şiddeti darbenin gücüne ve aracın durumuna bağlı olsun.
- **SIM-10 — Tamir ve kurtarma:** Küçük arızalar sahada sınırlı parça ve aletlerle geçici olarak giderilebilsin; kapsamlı onarım atölye veya depoda yapılsın. Kritik hasar aracı çalışamaz hâle getirsin ama kurtarma ve onarım seçeneği bıraksın.
- **SIM-11 — Perte çıkma:** Araçlar sıradan bir kazada kalıcı olarak silinmesin. Çok ağır hasarlı araç kullanılamaz duruma gelebilsin; oyuncu onu atölyeye çektirebilsin veya parçalarını kurtarabilsin.
- **SIM-12 — Modüler parça değişimi:** Lokomotif ve vagonların temel alt sistemleri modül olarak sökülüp değiştirilebilsin. Motor/çekiş, aktarma, fren, elektrik, boji/tekerlek ve kuplör gibi parçalar performansı ve güvenilirliği etkilesin. Her vida ayrı simüle edilmesin; parça uyumluluğu araç modeline bağlı olsun.

## 5. Birinci Şahıs Keşif ve Trenle Etkileşim

- **FPS-01 — Birinci şahıs hareket:** Oyuncu birinci şahıs bakış açısından yürüyebilsin; lokomotiften inip trenin çevresini ve erişilebilir alanları keşfedebilsin.
- **FPS-02 — Erişilebilir tren içi:** Tren duruyorken oyuncu lokomotif kabinine ve erişilebilir vagonların içine girip çıkabilsin; tren içi geçişler ayrı menü yerine fiziksel hareketle yapılsın.
- **FPS-03 — Hareket halindeki tren:** Tren giderken oyuncu bağlı vagonlar arasında yürüyebilsin ve makinist NPC sürüyorsa onun yanına gidebilsin. Hareket halindeki trenden dışarı inilemesin.
- **FPS-04 — Güvenli iniş ve biniş:** Oyuncu dışarı çıkmadan önce tren durdurulup park freni uygulanmış olsun. Oyuncu dışarıdayken tren varsayılan olarak beklesin; telsizle makiniste hareket emri verilirse yalnızca oyuncunun seçtiği güvenli buluşma noktasına ilerlesin.
- **FPS-05 — Fiziksel etkileşim:** Kapılar, dolaplar, araç parçaları, makas kontrolleri ve kurtarılabilir eşyalar dünyada yaklaşılıp etkileşilerek kullanılsın.

Önerilen temel keşif döngüsü: treni güvenli biçimde durdur, dışarı çıkıp çevreyi araştır, erzak veya parça topla ya da araçları incele, yükünü trene aktar ve yolculuğa devam et.

## 6. Envanter, Ekipman ve Silahlar

- **INV-01 — Sırt çantası:** Oyuncu sınırlı kapasiteli sırt çantasında eşya taşısın. Daha büyük çanta kapasiteyi artırsın; aşırı yük hareketi yavaşlatıp yorgunluğu artırabilsin.
- **INV-02 — Ekipman slotları:** Başlık, mont, eldiven, pantolon, bot ve sırt çantası için ayrı slotlar bulunsun. Kıyafetler soğuğa karşı koruma sağlasın.
- **INV-03 — Hızlı erişim:** El feneri, yiyecek, ilaç ve tamir aleti gibi sık kullanılan eşyalar için dört hızlı erişim slotu bulunsun.
- **INV-04 — Depolama ayrımı:** Oyuncunun çantası, yaşam vagonundaki kişisel dolap ve yük vagonlarının depoları ayrı envanterler olsun. Eşyalar bu depolar arasında fiziksel olarak taşınsın.
- **INV-05 — Silah kuşanma:** Oyuncu bir ana silah ve bir yan silah slotuna silah takabilsin; cephane sınırlı olsun ve çatışma oyunun ana odağına dönüşmesin.
- **INV-06 — Gürültü ve risk:** Silah kullanımı ses çıkararak yakın çevredeki tehditlerin dikkatini çekebilsin; silahlar son çare savunma aracı olarak tasarlansın.

## 7. Survival ve Çevresel Tehlikeler

- **SURVIVAL-01 — Soğuk ve kaynak yönetimi:** Hayatta kalma baskısı soğuk, tipi, kaynak kıtlığı ve ekipmanların donması gibi çevresel tehlikelerden gelsin.
- **SURVIVAL-02 — Kış koşullarının etkisi:** Yakıt ve ısıtma yönetimi, donmuş makaslar, tipi ve azalan görüş yolculuk kararlarını etkilesin.
- **SURVIVAL-03 — Yorgunluk ve dinlenme:** Oyuncu zamanla yorulsun; dinlenmek için yaşam/yolcu vagonuna geçebilsin. Yorgunluk kademeli etkiler yaratsın, sık sık zorunlu duruşa yol açmasın.
- **SURVIVAL-04 — Dışarıda kalma riski:** Soğuk ve kötü hava koşulları dışarıdaki keşfi riskli kılsın. Uygun kıyafet, hazırlık ve trene zamanında dönmek hayatta kalmayı desteklesin.
- **SURVIVAL-05 — Hayatta kalma göstergeleri:** Arayüzde sağlık, açlık, susuzluk, yorgunluk ve vücut sıcaklığı/soğuğa maruz kalma göstergeleri bulunsun. Kıyafet ve sığınak soğuk etkisini değiştirsin.
- **SURVIVAL-06 — Hava durumu arayüzü:** Mevcut hava koşulu ve dış ortam sıcaklığı dereceyle oyun arayüzünde görülebilsin.
- **SURVIVAL-07 — Sert kış olayları:** Yoğun kar yağışı ve ağır tipi oluşabilsin; görüşü, dışarıda kalma riskini, ray koşullarını ve tekerlek-ray tutuşunu etkilesin. Hava değişimleri oyuncuya okunabilir işaretlerle önceden sezdirilsin.

## 8. Yoldaş, Telsiz ve Ekip Çalışması

- **CREW-01 — Başlangıç yoldaşı:** Oyuncuya oyunun başından itibaren lokomotifte eşlik eden, kendi kişiliği ve hikâye bağı olan bir yoldaş bulunsun; yalnızca makinist rolüne indirgenmesin.
- **CREW-02 — El telsizi:** Oyuncunun envanterinde taşınabilir telsiz bulunsun. Telsizden açılan komut menüsüyle yoldaşa emir verilsin; gerçek mikrofonla ses tanıma gerektirmesin.
- **CREW-03 — Telsiz emirleri:** Yoldaş seçili rotada sürme, bekleme, durma, geri gitme ve belirlenmiş buluşma noktasına ilerleme emirleri alabilsin. Oyuncu telsizden durum ve tehlike bildirimleri alabilsin.
- **CREW-04 — Yoldaşın yapabildikleri:** Yoldaş sürüş vardiyası alabilsin, gözcülük yapabilsin ve trende basit işler (ısıtma/jeneratör yönetimi, kolay tamir, yiyecek hazırlama) üstlenebilsin. Dışarıda eşya toplama veya karmaşık tamirleri oyuncunun yerine otomatik yapmasın.
- **CREW-05 — Dinlenme ve vardiya:** Yoldaş da yorulsun ve yaşam/yolcu vagonunda dinlenebilsin. Oyuncu ve yoldaş sürüş/dinlenme vardiyalarını paylaşsın; ikisi de güvenli sürüş yapamayacak kadar yorgunsa tren dursun.
- **CREW-06 — Tehlikede durma ve uyarı:** Yoldaş engel, sinyal, arıza veya telsiz bağlantısı sorunu fark ederse treni güvenli biçimde durdursun ve oyuncuyu uyarsın.
- **CREW-07 — Kontrolü devretme:** Oyuncu lokomotife döndüğünde kontrolü yoldaştan geri alabilsin. Oyuncu dışarıdayken tren varsayılan olarak yerinde beklesin; hareket emri yalnızca seçili buluşma noktasına verilebilsin.

## 9. Oyun Modu ve İlerleme

- **MODE-01 — Tek birleşik deneyim:** Hikâye ve sonsuz oynanış ayrı modlar olarak sunulmasın; oyuncu tek bir kampanyada başlasın.
- **MODE-02 — Sürekli ileri giden ana hikâye:** Oyuncu ve yoldaşı, uzak bir yerleşimden geldiği anlaşılan tekrarlayan telsiz sinyalini takip ederek sürekli yeni bölgelere doğru ilerlesin. Ana duraklar prosedürel dünyada hikâyenin dönüm noktaları olarak garanti edilsin.
- **MODE-03 — Hikâyenin amacı:** Ana hedef, sinyalin kaynağına ulaşıp uzun menzilli iletişimi yeniden kurarak yalıtılmış topluluklar arasında bağlantı sağlamaktır. Hikâye istasyonları kalıcı olarak onarma zorunluluğuna dayanmasın.
- **MODE-04 — Hikâye sonrası sınırsız devam:** Ana hikâye tamamlandığında oyun bitmesin. Aynı kayıt ve dünyada yolculuk ileri doğru sürsün; yeni sinyaller, keşifler ve geçici ikmal noktaları devam oyunu sağlasın.

## 10. Olmamasını İstediklerim

Henüz kesin olarak belirtilmedi.

## 11. Karar Bekleyen Konular

- Soğuk felaketinin kesin nedeni ve yoldaşın kişisel hikâyesi ne olacak?
- Silah kullanımını gerektirecek tehditler neler olacak?
- Terk edilmiş trenleri bulup sahiplenmenin yanında araç satın alma seçeneği de olacak mı?
- NPC trenlerinin ve mürettebatlarının oyuncuya karşı tutumu nasıl olacak?

## 12. İncelenecek Referans Oyunlar

Bu oyunlar yalnızca yüksek seviyeli sistem ve tasarım fikirlerini incelemek için referanstır. Karakter, dünya, görsel varlık veya ayırt edici içerikleri kopyalanmasın; işe yarayan fikirler tren oyununun kendi kurallarına göre yeniden tasarlansın.

| Oyun | İncelenecek yönler | Oyuna uyarlanabilecek fikirler | Kaçınılması gerekenler |
| --- | --- | --- | --- |
| Unturned | Birinci şahıs survival, eşya toplama, envanter/ekipman slotları ve araç kullanımı | Dışarıda keşif, sınırlı çanta, ekipman takma ve ganimet taşıma döngüsü | Zombi ve çatışmayı ana oynanış yapmak; oyunun görsel kimliğini taklit etmek |
| No Man's Sky | Prosedürel keşif, kaynak toplama, araç bulma/sahiplenme ve ana hikâyeden sonra keşfe devam | Seed'e dayalı çeşitlilik, terk edilmiş lokomotifleri keşif ödülü yapmak ve hikâye sonrası devam | Üretilmiş bölgelerin birbirini tekrar etmesi veya keşfin anlamsızlaşması |
| Elite Dangerous | Kokpit hissi, araç sistemleri, rota planlama ve geniş ölçekte keşif | Lokomotif kabininde okunaklı kontroller, enerji/arıza geri bildirimi ve uzun yolculuk hissi | Gereksiz karmaşık simülasyon arayüzü ve oyuncuyu sürekli menüye sokmak |
| Derail Valley | Lokomotif işletimi, tren dizisi, fiziksel etkileşim ve bakım | Lokomotif gücü/durumu, yükün sürüşe etkisi ve elle yapılan tren hazırlığı | Her işlemi yavaş veya gereksiz derecede ayrıntılı hale getirmek |
| The Long Dark | Soğukta hayatta kalma, kaynak kıtlığı ve yalnızlık atmosferi | Dışarıda kalma riskini hazırlık, kıyafet ve sığınakla ilişkilendirmek | Sürekli açlık/susuzluk takibiyle keşfi angaryaya çevirmek |
| SnowRunner | Zorlu koşullarda araç kullanımı, rota seçimi, yük ve kurtarma | Hat çevresindeki tehlikeleri önceden değerlendirme ve mahsur kalınca kurtarma kararları | Tren hattını araç oyunu gibi serbest araziye dönüştürmek |

### İnceleme Önceliği

1. **Derail Valley:** Tren sürüşü ve tren dizisi sistemleri.
2. **The Long Dark:** Soğuk survival ve atmosfer.
3. **Unturned:** FPS envanteri, ekipman ve keşif döngüsü.
4. **No Man's Sky:** Prosedürel keşif, araç edinme ve hikâye sonrası devam.
5. **SnowRunner:** Rota, yük ve kurtarma kararları.
6. **Elite Dangerous:** Kokpit etkileşimi ve araç sistemlerini anlaşılır sunma.

## 13. Oyun İçin Gerekli Vagon ve Sistem Kapsamı

Bu liste, konseptin oynanabilir olması için gereken ana sistemleri kapsar; gerçek demiryolundaki her vagon veya alt sistemi oyuna ekleme hedefi değildir.

### Vagon Öncelikleri

| Öncelik | Vagon türleri | Neden gerekli |
| --- | --- | --- |
| İlk oynanabilir sürüm | Yaşam/yolcu, kapalı yük, akaryakıt | Barınma, envanter taşıma ve yolculuk için temel kaynaklar |
| Ana oyun | Jeneratör, atölye/bakım | Trenin yardımcı elektriği, hareketli bakım ve parça değişimi |
| Genişletme | Su tankeri, düz platform/tomruk | Büyük miktarda su ve ağır/kütük yükleri taşıma |
| Daha sonra | Kar temizleme/bakım | Ağır kar ve belirli ray engellerinde ek yardım |

Tomruk vagonu, oyuncunun ağaç kesip kütük toplaması oynanışa kesin olarak eklenirse gereklidir. Kar temizleme vagonu ise ilk sürümde lokomotife takılan ekipman veya çevresel olaylarla da temsil edilebilir.

### Ana Oyun Sistemleri

| Sistem | Kapsam | Öncelik |
| --- | --- | --- |
| Tren işletimi ve fizik | Çekiş, fren, ağırlık, kuplör, viraj, eğim, geri sürüş ve buzda tutuş | Temel |
| Hat, makas ve sinyal | Tek ana hat, yan yollar, güzergâh seçimi, hat doluluğu ve çalışan/arızalı sinyaller | Temel |
| Prosedürel dünya ve kayıt | Seed, parça parça üretim, aynı dünyayı geri oluşturma ve oyuncu değişikliklerini saklama | Temel |
| Lokomotif enerji ve yardımcı güç | Dizel/elektrik türleri, yakıt, katenar, jeneratör ve vagon içi elektrik | Temel; enerji türleri aşamalı |
| Birinci şahıs hareket ve etkileşim | Trene binme/inme, vagonlar arasında yürüme, fiziksel eşya toplama ve yükleme | Temel |
| Survival ve hava | Sağlık, açlık, susuzluk, yorgunluk, vücut sıcaklığı, kıyafet, kar ve tipi | Temel |
| Envanter ve depolama | Ekipman slotları, hızlı erişim, sırt çantası ve vagon depoları | Temel |
| Yoldaş ve telsiz | Sürüş/dinlenme vardiyası, sınırlı görev emirleri ve durum bildirimleri | Temel |
| Hasar, tamir ve modüler parçalar | Kaza hasarı, sahada geçici tamir, atölyede modül değiştirme ve aracı kurtarma | Ana oyun |
| Ticaret ve istasyon hizmetleri | Hat kredisi, takas, bölgesel stok, geçici ikmal ve onarım noktaları | Ana oyun |
| Sınırlı çevre tahribatı | Kesilebilir belirli ağaçlar, kırılabilir engeller, enkaz ve hasar görebilen ray bileşenleri | İsteğe bağlı genişletme |

### Önerilen İlk Oynanabilir Dilim

Bir dizel lokomotif, yaşam/yolcu vagonu, kapalı yük vagonu, kısa bir ana hat ve yan hat, tek bir istasyon, temel telsizli yoldaş, bir dışarı keşif/erzak toplama döngüsü ve soğukta geçen bir yolculuk. Elektrikli lokomotifler, tam modüler parça sistemi, yoğun ticaret ve çevrenin geniş ölçekli tahribatı bu dilimden sonraya bırakılabilir.
