# Hedefler İçin OpSec: Kimlik İzolasyonu, Qubes, GrapheneOS ve Tacize Karşı Hayatta Kalmak

18 Aralık 2026 · @EV

## Önce Bunu Oku: Bu Rehber Nedir (ve Ne Değildir)

Bu, kimliğinin tespit edilmesi, izlenmesi, tacize uğraması ya da baskı altına alınması konusunda gerçek bir nedeni olan insanlar için pratik bir operasyonel güvenlik rehberidir: gazeteciler, aktivistler, araştırmacılar, ihbarcılar, istismardan sağ kurtulanlar, takipçisi olan içerik üreticileri ve bir gün uyandığında bir kalabalığın hedefine yerleştiğini gören sıradan insanlar.

Bu, suçları gizleme rehberi değildir. Buradaki her şey, başkalarının senin hakkında çok fazla şey bilerek sana verebileceği zararı azaltmakla ilgilidir. Planın yalnızca bir başkasına zarar verme niyetin sayesinde işliyorsa bu rehber sana göre değildir ve zaten çoğu senin için işlemeyecektir.

Rehber dokuz bölümden oluşuyor:

1. **Tehdit modelleme**: aslında neye karşı savunduğunu belirlemek.
2. **Kimlik izolasyonu**: ayrı hayatları gerçekten ayrı tutmanın yolu.
3. **Anonim ağlar**: Tor, VPN’ler, Tails, Whonix ve her birinin gerçekte ne yaptığı.
4. **Qubes OS**: dom0 (AdminVM), qube’lar ve çoklu VM iş akışı.
5. **GrapheneOS**: baskı altında PIN (duress PIN), USB-C port kontrolü, profiller ve sağlamlaştırma.
6. **Fiziksel güvenlik**: şarj, sınırlar, el koyma ve zorlama.
7. **Hesaplar, iletişim, para ve üst veri**.
8. **Taciz ve zorbalık**: bir kalabalık peşine düştüğünde daha az zarar görmenin yolu.
9. **Hatalar, kontrol listeleri ve akıllıca bir başlangıç yolu**.

### Üç temel kural

**Kural 1: Güvenlik bir üründen çok bir takastır.** Eklediğin her kontrol zaman, rahatlık ve dikkat harcatır. Dikkat, sahip olduğun en kıt kaynaktır. İkinci haftada bıraktığın bir kurulum, yıllarca sürdürdüğün basit bir kurulumdan seni daha az korur.

**Kural 2: Çoğu insan bir sıfır gün açığıyla yakalanmaz.** Yeniden kullanılan bir kullanıcı adı, cam yansıması olan bir fotoğraf, seni etiketleyen bir arkadaş, kurtarma e-postasına bağlı bir telefon numarası ya da gece 2’de yorgunluk anı yüzünden yakalanırlar. Bu rehber egzotik araçlardan çok alışkanlıklara zaman ayırır, çünkü gerçek başarısızlıklar alışkanlıklarda yaşanır.

**Kural 3: Her şeyi kendin doğrula.** Yazılımlar hızla değişir. GrapheneOS, Qubes, Tor ve burada adı geçen her mesajlaşma uygulaması, önerilen ayarları değiştirebilecek güncellemeler yayınlar. Bu makaleyi belirli bir tarihte çizilmiş bir harita olarak değerlendir ve belirli bir ayara güvenmeden önce resmî belgeleri kontrol et. Değişmiş olabilecek bir davranışı anlatırken bunu belirteceğim.

### Hukukla ilgili bir not

Şifreleme, zorla parola teslimi, veri imhası, VPN’ler ve anonimlikle ilgili yasalar ülkeler arasında, hatta bazen aynı ülkenin bölgeleri arasında keskin biçimde farklılık gösterir. Bir yerde akıllıca bir önlem olan şey, başka bir yerde suç olabilir. Bir cihazı teslim etmeye dair yasal bir emirden sonra silmek, bazı yargı bölgelerinde delil yok etme veya adaleti engelleme suçlamasına yol açabilir. Bu rehberdeki herhangi bir teknik etrafında plan kurmadan önce, özellikle Bölüm 5 ve Bölüm 6’daki zorlamayla ilgili olanlar için, yaşadığın yerde neyin geçerli olduğunu öğren; risk yüksekse dijital haklarla ilgilenen bir avukatla konuş.

### Ruh sağlığıyla ilgili bir not

OpSec’in karanlık bir tarafı vardır. Kötü yapıldığında sürekli korkuya, arkadaşlardan kopmaya ve herkesin bir tehdit olduğu hissine dönüşür. Bu da bir zarardır ve tam olarak bir tacizcinin istediği şeydir. Bölüm 8 buna gerçek anlamda zaman ayırıyor. Amaç, sürprizlerin daha az olduğu bir hayat, sığınakta geçen bir hayat değil.

Her iyi güvenlik planının başladığı yerden başlayalım: kime ve neye karşı savunduğuna karar vererek.

## Bölüm 1: Tehdit Modelleme ya da Kimden Saklanıyorsun?

En sık yapılan OpSec hatası, sorunu tanımlamadan önce araç satın almaktır. Eski bir partneri konusunda endişelenen bir kişi, ulusal bir istihbarat servisi konusunda endişelenen bir kişiden çok farklı savunmalara ihtiyaç duyar. Bunları karıştırmak bir yanda çabayı boşa harcar, diğer yanda ölümcül bir boşluk bırakır.

Bir tehdit modeli yalnızca beş dürüst yanıttan ibarettir:

1. **Neyi koruyorum?** (Ev adresim, gerçek adım, kaynaklarım, konumum, param, fotoğraflarım, ruh sağlığım.)
2. **Kimden korumak istiyorum?** (Belirli bir düşman, “hacker’lar” değil.)
3. **Denemeleri ne kadar olası?**
4. **Başarırlarsa bu ne kadar kötü?**
5. **Bunu önlemek için, zaman ve zahmet olarak, gerçekçi biçimde ne ödemeye razıyım?**

Yanıtları yaz. Cidden. Yalnızca kafanda yaşayan bir tehdit modeli, o hafta en çok korktuğun şeye doğru kayar.

### Yaygın düşmanlar ve gerçekte neler yapabilecekleri

| Düşman | Tipik yetenek | Genelde seni ne alt eder |
| --- | --- | --- |
| Rastgele çevrimiçi kalabalık veya tacizci | Arama motorları, kamu kayıtları, kişi arama siteleri, sosyal ağ grafiği, sabır | Yeniden kullanılan kullanıcı adları, herkese açık fotoğraflar, veri simsarları, arkadaşların paylaşımları |
| Takıntılı bir birey veya istismarcı eski partner | Alışkanlıkların, parolaların, cihazların ve kişilerin hakkında samimi bilgi | Ortak hesaplar, konum paylaşımı, eski cihazlar, ortak arkadaşlar |
| İşveren veya okul | Hesap erişimi, cihaz yönetimi, ağ kayıtları | Gizli işler için yönetilen cihazları veya ağları kullanmak |
| Ticari izleyiciler ve veri simsarları | Reklam kimlikleri, çerezler, parmak izi alma, satın alınmış konum verileri | Telefon varsayılanları, oturum açık gezinme, sadakat kartları |
| Yerel polis veya hukuki bir düşman | Arama izinleri, mahkeme celpleri, cihaza el koyma, adli bilişim araçları, zorunlu açıklama | Şifrelenmemiş veriler, bulut yedekleri, zayıf kilit ekranı kurulumları |
| Kaynakları bol bir devlet aktörü | Kitlesel gözetim, ISS düzeyinde erişim, hedefli kötü amaçlı yazılım, tedarik zinciri saldırıları | Tüm hayat bunun etrafında kurulmadıkça neredeyse her şey |

Bunun gibi bir makalenin çoğu okuyucusu ilk üç satıra girer. Bu iyi haber, çünkü ilk üç satır çoğunlukla egzotik teknolojiyle değil, disiplinle alt edilir.

### Yetenek ile niyet arasındaki fark

İşe yarar bir alışkanlık: her düşman için *yapabileceklerini*, *yapmaya zahmet edeceklerinden* ayır. Tacizci bir kalabalığın neredeyse hiç teknik yeteneği yoktur ama sonsuz boş zamanı ve ahlaki kesinliği vardır. 2016’da açtığını unuttuğun Instagram hesabını bulurlar. Sana bir Chrome sıfır gün açığı harcamazlar. Gerçekte deneyecekleri şeye karşı savunma yap.

Bir devlet kurumu tam tersi bir profile sahiptir. Unuttuğun Instagram hesabı nadiren umurundadır, ama telefon şirketini, bulut sağlayıcını ve bazen işverenini zorlayabilir. Bu düşman için kilit soru şudur: benim hakkımda, kontrol etmediğim sistemlerde hangi veriler var?

### Maruz kalmanın dört katmanı

Bir düşmanın neler öğrenebileceğini haritalandırırken dört katman düşün. Her katman farklı savunmalar gerektirir.

**1. Kimlik katmanı.** Adın, yüzün, sesin, yazma tarzın, doğum günün, akrabaların ve işverenin. Hesapları gerçek bir kişiye bağlayan bilgi budur.

**2. Ağ katmanı.** IP adresin, ISS’in, Wi-Fi ağların, mobil operatörün, SIM’in ve kiminle ne zaman konuştuğunun üst verisi.

**3. Cihaz katmanı.** Kullandığın donanım ve yazılım: tarayıcı parmak izi, cihaz tanımlayıcıları, kötü amaçlı yazılıma maruz kalma, diskte ne saklandığı, buluta ne yedeklendiği.

**4. Fiziksel katman.** Nerede yaşadığın, çalıştığın, uyuduğun ve seyahat ettiğin; cihazlarına kimin dokunabileceği; bir cihaz senden alınırsa ya da kilidini açman için baskı yapılırsa ne olacağı.

Çoğu ele geçirme, katmanlar arasında uzanan bir zincirdir. Bir tacizci bir fotoğraf görür (kimlik), bir simge yapıyı tanır (fiziksel), onu bir arkadaşın etiketlediği bir gönderiyle eşleştirir (yine kimlik) ve ardından bir tapu kaydı bulur (fiziksel). Savunma, her halkayı kırılmaz yapmak değil, zinciri en zayıf halkasından kesmektir.

### “Kırmızı çizgilerini” belirle

Başlamadan önce iki kısa liste yaz.

**Asla bağlantılı olmaması gereken şeyler.** Örneğin: gerçek adım ve takma adlı hesabım. Ev adresim ve herkese açık kullanıcı adım. İş hesabım ve aktivist hesabım. Ailem ve çevrimiçi varlığım.

**Bağlantılı olması kabul edilebilir şeyler.** Güvendiğin özel arkadaşların gerçek adını ve takma adını bilebilir. Bankan adresini bilir. Bunlar, bilinçli olarak karar verdiğin sürece sorun değil.

İlk liste senin gerçek güvenlik çevrendir. Bu rehberin geri kalanındaki her araç, onu uygulamak için vardır.

### Gerçekçi bir basamak merdiveni

Tehdit modeli ya hep ya hiç değildir. Bir merdiven düşün ve gerçekten üzerinde durabileceğin bir basamağı seç.

- **Temel (herkes):** parola yöneticisi, önemli hesaplarda donanım veya uygulama tabanlı iki adımlı doğrulama, otomatik güncellemeler, tam disk şifrelemesi, kilit altına alınmış bir sosyal medya varlığı, veri simsarlarından çıkma.
- **Yükseltilmiş (çevrimiçi taciz, takip riski):** ayrı takma adlı kimlikler, sağlamlaştırılmış bir telefon, konum paylaşımı yok, bir posta teslim adresi veya posta kutusu, her bağlam için ayrı e-posta, dikkatli fotoğraf hijyeni.
- **Yüksek (gazeteciler, düşman ortamlardaki aktivistler, hukuki risk):** Qubes veya Tails gibi kompartımanlaştırılmış işletim sistemleri, hassas etkinlikler için Tor, sıkı ayarlı bir GrapheneOS telefonu, zorlama planlaması, güvenilir bir kişiyle temas protokolü.
- **Aşırı (bir devletin hedefi):** yukarıdakilerin hepsi, ayrıca profesyonel yardım ve bazı ödünlerin yazılımla tamamen çözülemeyeceğini kabul etmek.

Merdiveni yalnızca dürüst tehdit modelinin gerektirdiği kadar çık. Temel çizginin ötesindeki her şeyin rahatlık açısından bir maliyeti ve yanlış yapılandırma riski vardır. Kötü yapılandırılmış yüksek güvenlikli bir kurulum, iyi yapılandırılmış bir temel çizgiden daha kötü olabilir.

### Kısa bir alıştırma

Bölüm 2’yi okumadan önce buna on dakika ayır:

1. Özel bir tarayıcı penceresi aç ve tam adını, kullanıcı adlarını, telefon numaranı ve ev adresini ara. Ne çıktığını not et.
2. Gerçek adını veya ana e-postanı kullanan aklına gelen her hesabı listele.
3. Aynı kullanıcı adını veya profil fotoğrafını paylaşan her hesabı listele.
4. Kendine sor: düşmanca davranan bir yabancı buna bir akşam ayırsaydı, bulabileceği en kötü şey ne olurdu? Bu yanıt senin ilk önceliğindir.

Yalnızca bu alıştırma bile çoğu zaman, herhangi bir miktarda araç araştırmasından daha fazla eyleme geçirilebilir risk ortaya çıkarır.

## Bölüm 2: Kimlik İzolasyonu ve Kompartımanlaştırma

Kimlik izolasyonu, bir personanın ifşa olmasının diğerlerini ifşa etmemesi demektir. Bu fikir eski bir istihbarat ilkesinden gelir: kompartımanlar. Her kompartıman bir duvarı paylaşırsa, tek bir ihlal hepsini su basar.

Zor kısmı teknoloji değildir. Zor olan, insanların fark etmedikleri biçimlerde tutarlı olmasıdır. Aynı ifadeleri kullanır, aynı saatlerde paylaşım yapar, aynı ilgi alanlarını takip eder ve aynı yazım hatalarını yaparsın. Kimlik izolasyonu çoğunlukla bu tutarlılıkları bilerek kırma disiplinidir.

### “Persona” nedir

Bir persona, aşağıdakilere sahip kendi kendine yeten bir kimliktir:

- ad ya da kullanıcı adı ve profil görselleri
- e-posta adresi ve telefon numarası (varsa)
- parolalar ve kurtarma yöntemleri
- cihaz ya da sanal makine ortamı
- ağ yolu
- ödeme yöntemi (varsa)
- yazma tarzı, ilgi alanları ve sosyal ağ grafiği
- günlük düzen ve saat dilimi davranışı

İki persona bu listedeki *herhangi* bir maddeyi paylaşıyorsa, bir bağlantın var demektir. İnsanlar böyle bağlantılar üzerinden birbirine bağlanır. Amaç, asla bağlantılı olmaması gereken personalar arasında sıfır ortak madde bırakmaktır.

### Tipik bir persona haritası

Buna ihtiyacı olan çoğu insan sonunda üç ila beş personaya sahip olur.

| Persona | Amaç | Gerçek adla bağlantı? |
| --- | --- | --- |
| **Sivil** | Bankacılık, devlet, sağlık, aile, işveren | Evet, tamamen gerçek |
| **Herkese açık takma adlı** | Herkese açık çevrimiçi sesin: gönderiler, iş ürünleri, topluluk | Bilerek hiç yok |
| **Özel-sosyal** | İki adını da bilen güvendiğin arkadaşlar | Küçük bir çevre tarafından bilinir |
| **Hassas** | Araştırma, kaynaklar, destek grupları, ihbarcılık | Hiç yok ve başka hiçbir personayla bağlantı yok |
| **Kullan-at** | Tek seferlik kayıtlar ve güvenilmeyen hizmetler | Hiç yok |

Sivil persona bir sır değildir. Dünyanın zaten sahip olduğu personadır. Görevi sıkıcı, tutarlı ve koruman gereken hiçbir şeye bağlı olmamaktır.

### İnsanları yakan yedi bağlantı

Bunlar, maruz kalmaya ne kadar sıklıkla yol açtıklarına göre kabaca sıralanmıştır.

**1. Yeniden kullanılan kullanıcı adları.** Bir oyun sitesinde ve bir siyasi forumda aynı kullanıcı adı, bir yabancının bunları saniyeler içinde bağlamasına olanak tanır. Her persona için farklı, alakasız bir kullanıcı adı kullan; kalıplardan kaçınmakta zorlanıyorsan bunları rastgele oluştur.

**2. Yeniden kullanılan e-postalar ve telefon numaraları.** Kurtarma e-postaları ve SMS kodları hesapları sessizce birbirine zincirler. Her personanın kendi e-postası, ideal olarak gizliliğe saygılı bir sağlayıcıdan, ve kendi kurtarma yolu olmalıdır. Telefon numarası, sahip olduğun en güçlü tanımlayıcılardan biridir; bu yüzden takma adlı hesaplara ya hiç numara verme ya da kendisi adına bağlı olmayan bir numara ver.

**3. Fotoğraflar ve üst verileri.** Görüntüler EXIF verisinde GPS koordinatları, cihaz modelleri ve zaman damgaları taşıyabilir. Üst verileri silinmiş görüntüler bile arka planlar yoluyla sızar: bir sokak tabelası, pencereden bir manzara, ayırt edici bir zemin, gözlükteki bir yansıma. Hassas bir personadan herhangi bir fotoğraf paylaşmadan önce, bir yabancının her piksele yakınlaşacağını varsay.

**4. Yazma tarzı.** Yazma kalıplarının analizi olan üslup ölçümü (stilometri), anonim bir metni bilinen bir metne bağlayabilir. Bundan tamamen kaçınamazsın, ama kelime dağarcığını çeşitlendirerek, imza ifadelerden kaçınarak, sivil yazım alışkanlıklarını yansıtmayarak ve personaları tematik olarak ayrı tutarak bunu azaltabilirsin.

**5. Zamanlama.** Takma adlı bir hesap yalnızca gerçek çalışma saatlerinde paylaşım yapıyor ve gerçek tatillerinde sessiz kalıyorsa, sabırlı bir gözlemci çok şey çıkarabilir. Paylaşımları toplu halde ve planlayarak yap, saatlerini çeşitlendir ve herkese açık biçimde yer aldığın olaylara canlı tepki vermekten kaçın.

**6. Sosyal ağ grafiği.** İki hesaptan aynı on kişiyi takip etmek bir parmak izidir. Ortak kişiler en kolay köprüdür. Personaların kişi listelerini ayrık tut.

**7. Kendi ağzın.** En güvenilir sızıntı, iki kimliği de bilen bir arkadaş, meslektaş veya aile üyesidir. Mümkün olduğunca az kişiye söyle ve ona bir ağız kaçırmasının bedelini açık sözlerle anlat.

### Ortam izolasyonu

Hesapların mantıksal olarak ayrılması, hepsi aynı ağdaki aynı cihazdaki aynı tarayıcıda çalışıyorsa yeterli değildir. Çerezler, parmak izleri, önbelleğe alınmış oturumlar ve pano içerikleri aralarında köprü kurabilir.

Ucuzdan güçlüye doğru bir ortam izolasyonu yelpazesi vardır:

1. **Ayrı tarayıcı profilleri.** Zayıf. Ortak işletim sistemi, ortak parmak izi özellikleri, karıştırması kolay.
2. **Persona başına ayrı tarayıcılar.** Biraz daha iyi, yine tek işletim sistemi ve tek ağ kimliği.
3. **Ayrı işletim sistemi kullanıcı hesapları.** Gündelik hatalara karşı makul, ama ele geçirilmiş bir tarayıcı bazı durumlarda yine de işletim sistemine uzanabilir.
4. **Ayrı sanal makineler.** Dosya ve süreçlerin güçlü ayrımı. Ağ kimliğinin yine ele alınması gerekir.
5. **Ayrı cihazlar.** En basit güçlü ayrım. Hassas bir persona için ucuz, kendisine ayrılmış bir telefon veya dizüstü, zekice bir yazılım kurulumundan çoğu zaman daha güvenilirdir.
6. **Qubes gibi kompartımanlaştıran bir işletim sistemi.** İyi bir iş akışıyla güçlü ayrım. Bu, Bölüm 4’tür.

Bunların hiçbiri tek başına “en iyi” değildir. Doğru seçim, bir bağlantının ne kadar kötü olacağına ve ne kadar disiplinli olabileceğine bağlıdır.

### Ağ izolasyonu

IP adresin kalıcı bir tanımlayıcıdır. Sivil ve hassas personaların aynı ev IP’sinden bağlanıyorsa, kullandığın bir hizmetteki kayıtlara erişimi olan herkes bunları bağlayabilir.

Ayrı kalması gereken personaları farklı ağ yollarından geçir. Bu, farklı Tor devreleri, farklı VPN sağlayıcıları ya da farklı fiziksel konumlar anlamına gelebilir. Bölüm 3 araçları kapsıyor. İlke basit: **bir persona, bir ağ yolu** ve aynı oturumda iki personaya asla aynı yoldan giriş yapma.

### İşe yarayan pratik kurallar

- **Akışları asla birbirine karıştırma.** Ne kadar yorgun olursan ol, normal tarayıcından hassas bir hesaba “sadece bir kere” giriş yapma.
- **Personalardan birini diğerinin içine düzenleme.** Birinden diğerine metin kopyalama ve sivil e-postanı “kolaylık olsun diye” asla hassas bir hesaba yapıştırma.
- **Bir ağız kaçırmayı yanmış say.** İki personayı bir kez bile bağladığını fark edersen, bağlantının kalıcı olduğunu varsay ve döndür. Kimsenin fark etmediğini umma.
- **Persona notlarını çevrimdışı tut.** Persona başına bir parola yöneticisi kasası, şifreli olarak saklanan, kimliklerin olduğu bir elektronik tablodan çok daha iyidir.
- **Emekliliği planla.** Bir personanın nasıl sona ereceğine önceden karar ver: onu nasıl sileceksin ve izinin diğerlerini işaret etmesini nasıl durduracaksın.

### Kapak hikâyesi disiplini

Bir persona aynı zamanda bir hikâyedir. Ohio’da gece vardiyasında bir hemşire olması gerekiyorsa, gerçek şehrinin hava durumu hakkındaki bilgiyi gelişigüzel açığa vermemelidir. Küçük tutarsızlıklar anonimliği teknik sızıntılardan daha çok zayıflatır. Personaları basit tut ve güvenli olduğu yerde gerçeğe yakın tut, çünkü karmaşık kurgular unuttuğun ilk şeydir.

Çoğu insan için daha iyi bir yaklaşım, sahte bir kişi *uydurmamak*, bunun yerine bir şeyler iddia eden bir takma ad yerine hiçbir şey açığa vurmayan bir takma ad yaratmaktır. Daha az söyle. Ayrıntılar yükümlülüktür.

### Gerçek dünyadan bir zincir örneği

İşte inandırıcı ve tamamen sıradan bir başarısızlık. Bir kişi, yerel bir şirketi eleştiren anonim bir hesap yönetiyor. Hesap:

- profil fotoğrafı olarak bir tatil fotoğrafından kırpılmış bir görsel kullanıyor,
- gerçek bir kullanıcı adının varyasyonu olan bir e-postayla oluşturulmuş,
- bir keresinde, hâlâ gerçek hesapla oturum açık olan bir telefondan bir arkadaşının gönderisine yanıt vermiş,
- ve çoğunlukla akşam 8 ile 10 arasında tek bir belirli saat diliminde gönderi paylaşıyor.

Bunların hiçbiri hack değildir. Hepsi, arama motoru olan motive bir kişi tarafından keşfedilebilir. Herhangi bir halkayı kaldır, zincir zorlaşır. Dördünü de kaldır, çok farklı bir konumda olursun. İzolasyon bunun içindir.

## Bölüm 3: Mitler Olmadan Anonim Ağlar

İnsanlar “anonim olmaktan” bir şalter gibi söz eder. Değildir. Anonimlik bir *bütün sistemin* özelliğidir: ağ yolun, yazılımın, davranışın ve seninle birlikte kalabalıktaki diğer insanlar. Dikkatsiz kullanılan güçlü bir araç, iyi kullanılan mütevazı bir araçtan zayıftır.

Bu bölüm, ana araçların gerçekte ne yaptığını, ne yapmadığını ve aralarında nasıl seçim yapacağını kapsar.

### Önce, ağ ne sızdırıyor?

Bir web sitesini ziyaret ettiğinde, en az üç taraf bir şeyler görebilir:

- **Web sitesi** IP adresini, tarayıcının parmak izini ve yazdığın ya da giriş yaptığın her şeyi görür.
- **ISS’in veya ağ sahibin**, o web sitesinin IP adresine (ve çoğu zaman alan adına) bağlandığını, ne zaman ve ne kadar veri aktarıldığını görür. HTTPS ile sayfa içeriğini görmezler.
- **Aradaki herkes**, örneğin omurga bağlantılarına erişimi olan bir hükümet, potansiyel olarak her iki ucu da gözlemleyebilir ve zamanlama ile veri hacmini ilişkilendirebilir.

Bir gizlilik aracı, kimin ne gördüğünü değiştirir. Gözlemciler kümesini asla boşaltmaz. Dürüst soru her zaman şudur: *bunun yerine kime güvenmeyi seçiyorum?*

### VPN’ler: görünmezlik pelerini değil, güven aktarımı

Bir VPN, cihazın ile VPN sunucusu arasındaki trafiği şifreler ve web sitelerinin senin yerine VPN’in IP adresini görmesini sağlar. Bu, ziyaret ettiğin sitelerden ev IP’ni gizlemek, düşmanca Wi-Fi’de seni korumak ve ISS’inden gittiğin yerleri gizlemek için yararlıdır.

Bir VPN’in yap**madığı** şeyler:

- Seni VPN sağlayıcısından gizlemez. Gerçek IP’ni ve trafik uçtan uca şifreli değilse gittiğin yerleri görürler. Güveni ISS’inden onlara taşımış olursun.
- Tarayıcı parmak izi almanın, çerezlerin veya hesap oturumlarının seni tanımlamasını durdurmaz.
- Seni anonim yapmaz. En iyi ihtimalle ağ katmanında seni *takma adlı* yapar.

Bir VPN seçerken, bağımsız denetimlerle veya mahkemede sınanmış davranışla desteklenen net bir kayıt tutmama iddiası, anonim ödeme seçenekleri, açık kaynak istemciler ve hukuki talepleri şeffaf biçimde ele alma geçmişi ara. Sahipliği bilinmeyen ücretsiz VPN’lerden kaçın: ürün ücretsizse genellikle ürün sensin.

Bu rehberdeki tehdit modelleri için VPN mütevazı bir katmandır, belirli işler için yararlıdır. Ciddi bir anonimlik ihtiyacına nadiren en güçlü yanıttır.

### Tor: iş atı

Tor trafiğini gönüllülerce işletilen üç röle üzerinden yönlendirir: bir **guard** (giriş), bir **middle** (orta) röle ve bir **exit** (çıkış). Her katman ayrı ayrı şifrelenir; böylece guard kim olduğunu bilir ama nereye gittiğini bilmez, exit nereye gittiğini bilir ama kim olduğunu bilmez ve hiçbir röle ikisini birden bilmez.

Bu sana bir VPN’in veremeyeceği bir şey verir: hiçbir tek operatör kimliğini ve gideceğin yeri bir arada tutmaz.

Tor neye iyidir:

- Ziyaret ettiğin sitelerden IP adresini gizlemek.
- Gittiğin yerleri ISS’inden gizlemek (ama köprü kullanmıyorsan ISS’in Tor kullandığını görebilir).
- **Onion hizmetlerine** (`.onion` adresleri) erişmek; burada her iki taraf da gizlidir ve trafik Tor ağından hiç çıkmaz.
- Köprüler kullanarak sansürü aşmak.

Tor’un seni korumadığı şeyler:

- **Kendi davranışın.** Tor üzerinden gerçek Gmail hesabına giriş yapmak, o kimliği o devreye bağlar.
- **Kötü niyetli çıkışlar.** Bir çıkış rölesi şifrelenmemiş trafiği görebilir ve değiştirebilir. Her zaman HTTPS kullan ya da varsa onion hizmetlerini tercih et.
- **Küresel düşmanlar.** Hem girişini hem de hedefin çıkışını izleyebilen bir gözlemci, trafiği zamanlama ve hacimle ilişkilendirebilir. Bu nadir ve pahalıdır, ama gerçektir ve Tor’un neden bir devlet düzeyindeki hasıma karşı garanti olmadığının sebebi budur.
- **Tarayıcı açıkları ve parmak izi alma.** Tor Browser tüm kullanıcıları birbirine benzeyecek şekilde tasarlanmıştır. Eklenti yüklemek veya pencere boyutunu değiştirmek gibi değiştirdiğin her şey seni farklı gösterir.

### Tor Browser’ı doğru kullanmak

- Tor Project’in resmî Tor Browser’ını kullan. İndirme imzasını mümkün olduğunda doğrula.
- Eklenti yükleme. Parmak iziyle ilgili ayarları değiştirme.
- Hassas oturumlar için **En Güvenli** güvenlik düzeyini kullan. Web’in büyük kısmını devre dışı bırakır; amaç da budur.
- Pencereyi varsayılan boyutunda tut. Ekranı kaplamak bir parmak izidir.
- Gerçek kimliğine bağlı hesaplara giriş yapma.
- Tor üzerinden torrent kullanma. Düzgün çalışmaz ve IP’ni sızdırabilir.
- Bir site sunuyorsa onion hizmetlerini tercih et. Çıkış rölelerinden tamamen kaçınırlar.
- İlgisiz oturumlar arasında devreleri ayırmak için “Yeni Kimlik” kullan.

### Köprüler ve ne zaman ihtiyaç duyarsın

ISS’in veya hükümet Tor’u engelliyorsa ya da ISS’inin Tor kullandığını bilmesini istemiyorsan bir **köprü** kullan: herkese açık olarak listelenmeyen bir röle. Yaygın taşıyıcılar arasında obfs4, Snowflake (gönüllü tarayıcı vekilleri üzerinden yönlendirir) ve WebTunnel bulunur. Tor Browser’ın bağlantı ayarları köprü istemene izin verir. Hangi köprü türünün en iyi çalıştığı ülkeye göre değişir ve zamanla değişir; bu yüzden sabit bir öneriye güvenmek yerine Tor Project’in destek belgelerini kontrol et.

Köprüler, Tor kullandığın *gerçeğini* sıradan gözlemcilerden gizler. Tek başlarına seni anonim yapmazlar.

### Tor ve VPN birlikte: genellikle buna değmez

Sürekli konuşulan iki kalıp var:

- **Önce VPN, sonra Tor** (önce bir VPN’e bağlanırsın). ISS’in Tor değil bir VPN görür. VPN sağlayıcısı Tor kullandığını görebilir. Tor’un engellendiği yerlerde bu yardımcı olabilir, ama gerçek IP’ni bilen bir taraf ekler.
- **Önce Tor, sonra VPN** (trafik Tor’dan çıkıp bir VPN’e girer). Bu nadiren desteklenir ya da yararlıdır ve Tor’un tasarımının faydalarını azaltabilir.

Çoğu insan için düz Tor (gerekirse bir köprüyle) daha iyi varsayılandır. VPN eklemek yalnızca açıklayabileceğin belirli bir nedenle haklıdır, “daha güvenli hissettirdiği” için değil.

### Tails: unutkan canlı sistem

Tails, bir USB bellekten başlattığın bir işletim sistemidir. Tüm trafiği Tor üzerinden zorlar ve varsayılan olarak bilgisayarda iz bırakmaz: her şey RAM’de yaşar ve kapanışta silinir. İsteğe bağlı olarak dosyalar ve ayarlar için şifreli kalıcı depolama oluşturabilirsin.

Tails şu durumlarda güçlü bir seçimdir:

- sahibi olmadığın veya kayıt tutmasına güvenemeyeceğin bir bilgisayardaysan,
- en az kurulumla hızlı, temiz bir oturuma ihtiyacın varsa,
- ana riskin bir cihazda kalan adli bilişim izleriyse.

Sınırları da aynı derecede önemlidir:

- Bilgisayarın belleniminde zaten bulunan kötü amaçlı yazılımlardan seni korumaz.
- Birisi ağı izliyorsa veya seni fiziksel olarak gözlemliyorsa, alışılmadık bir şey başlattığını gizlemez.
- Bir *oturumdur*, uzun süreli bir kimliği tutacak bir yer değildir. Kalıcılık, unutkanlığından bir kısmını geri verir.
- Davranışın yine de önemlidir: Tails, gerçek hesaplarına giriş yapmanı engellemez.

### Whonix: mimariyle Tor

Whonix iki sanal makineden oluşur. **Gateway** Tor’a bağlanır. **Workstation**’ın hiç doğrudan ağ erişimi yoktur: yalnızca Gateway üzerinden konuşabilir. Bu tasarım, Workstation’daki kötü amaçlı yazılımın bile gerçek IP adresini öğrenemeyeceği anlamına gelir, çünkü Workstation bunu bilmez.

Bu, “aynı makinede bir Tor istemcisi çalıştırmaya” karşı gerçek bir yapısal avantajdır. Whonix, Qubes OS için doğal bir ortaktır; orada şablonlar olarak gelir ve sisteme entegredir. Bölüm 4’te bunu kullanacağız.

### Kısaca diğer anonimlik ağları

- **I2P**: ağın içindeki hizmetler için tasarlanmış bir sarımsak yönlendirme (garlic routing) ağı. Gizli hizmetler ve eşler arası uygulamalar için iyidir; clearnet’e açılan genel bir tarayıcı değildir.
- **Mixnet’ler**, örneğin Nym: trafik analizine direnmek için gecikmeler ve karıştırma ekler. Umut verici, ama daha az olgun ve daha az yaygın. Güvenmeden önce mevcut durumu değerlendir.
- **Lokinet ve benzerleri**: farklı güven modellerine sahip onion yönlendirme varyantları.

Çoğu okuyucu için ilk ve en iyi öğrenilecek olan Tor’dur.

### Tabloyla seçim

| Araç | Sitelerden IP’ni gizler | ISS’inden gittiğin yerleri gizler | Yerel adli bilişime karşı korur | Neye iyi |
| --- | --- | --- | --- | --- |
| VPN | Evet, ama VPN görür | Evet | Hayır | Düşmanca Wi-Fi, temel IP maskeleme |
| Tor Browser | Evet | Evet | Kısmen | Hassas gezinme, onion hizmetleri |
| Tails | Evet | Evet | Güçlü biçimde | Güvenilmeyen makinelerde temiz oturumlar |
| Whonix | Evet | Evet | Orta düzeyde | Uzun ömürlü anonim kimlikler |
| Qubes + Whonix | Evet | Evet | Orta düzeyde | Kompartımanlaştırılmış birden çok persona |

### Tor kullanıcılarını gerçekten alt eden hatalar

Bunlar kriptografik saldırılardan çok daha yaygındır:

1. Tor üzerinden kişisel bir hesaba giriş yapmak.
2. İndirilen bir belgeyi korumalı ortamın dışında açmak ve clearnet üzerinden eve telefon etmesine izin vermek.
3. Aynı Tor oturumunu ilgisiz personalar için kullanmak.
4. Paylaştığın içerikte kimliğini belli eden ayrıntıları açığa vurmak.
5. Tor’u hassas bir eylem için yalnızca bir kez, ayırt edici bir saatte kullanmak; bu da trafiğin ilişkilendirilmesini kolaylaştırır.
6. Kimlikleri, uygulamaların cihaz tanımlayıcılarına erişebildiği bir telefonda karıştırmak.

Bunların hiçbiri ağdaki bir kusur değildir. Hepsi alışkanlıktır. Önce alışkanlıkları düzelt.

## Bölüm 4: Qubes OS, dom0 (AdminVM) ve Çoklu Qube İş Akışı

Qubes OS basit ve rahatsız edici bir varsayım üzerine kuruludur: **yazılımın sonunda ele geçirilecek**. Bir PDF okuyucunun bir hatası olacak. Bir tarayıcı istismar edilecek. Bir paket kurcalanacak. Qubes her başarısızlığı önlemeye çalışmak yerine, herhangi bir başarısızlığın neye ulaşabileceğini sınırlar.

Bunu, her şeyi Xen hipervizörü üzerinde **qube** adı verilen ayrı sanal makinelerde çalıştırarak yapar. Bankacılığın, e-postan, hassas araştırman ve bir yabancıdan gelen o şüpheli PDF, her biri farklı bir qube’da yaşar; pencere kenarlıklarındaki farklı renkler sayesinde nerede olduğunu her zaman bilirsin.

### Qubes sana uygun mu?

Qubes kompartımanlaştırma için mükemmeldir. Aynı zamanda zahmetlidir.

**Uygunsa:** birkaç kimliği ya da risk düzeyini yönetiyorsan, güvenilmeyen dosyaları sık sık ele alıyorsan, buna bir dizüstü bilgisayar ayırabiliyorsan ve yeni bir iş akışı öğrenmeye istekliysen.

**Uygun değilse:** yoğun grafik işi, oyun ya da ağır görüntülü görüşmelere ihtiyacın varsa; donanımın gereken sanallaştırma desteğinden yoksunsa; ya da öğrenme eğrisi olmadan “kendi kendine çalışan” bir şey istiyorsan.

Donanım önemlidir. Donanım sanallaştırması ve IOMMU desteği olan bir CPU’ya (Intel VT-x ve VT-d ya da AMD-V ve AMD-Vi), yeterli RAM’e (16 GB çoklu qube iş akışı için pratik bir taban, 32 GB rahattır) ve bir SSD’ye ihtiyacın var. Satın almadan önce Qubes Donanım Uyumluluk Listesi’ni kontrol et ve daha az sürpriz istiyorsan Qubes sertifikalı dizüstü bilgisayarlar satan satıcıların makinelerini düşün. Qubes, ele geçirilmiş bir bellenimi ya da kötü niyetli bir donanım bileşenini sihirli biçimde düzeltmez; bu yüzden güvenilir bir tedarik zinciri yine de önemlidir.

### Tek sayfada mimari

Qubes’in çoğunu üç fikir açıklar.

**1. Hipervizör.** Xen her şeyin altında çalışır ve donanım özelliklerini kullanarak qube’lar arasındaki izolasyonu uygular. Saldırı yüzeyi tam bir işletim sistemi çekirdeğine kıyasla çok daha küçüktür.

**2. dom0, AdminVM.** Bu, en ayrıcalıklı alandır ve sistemin kalbidir. Onu kontrol odası gibi düşün.

**3. Geri kalan her şey bir qube’dur.** Her qube kendi dosya sistemi olan hafif bir VM’dir ve neyle konuşabileceğine sen karar verirsin.

### dom0 nedir ve neden özeldir

Qubes terminolojisinde “AdminVM”, diğerlerini yönetebilen qube sınıfıdır ve **dom0 AdminVM’dir**. Pencere yöneticisini ve masaüstünü çalıştırır, yönetim araçlarını (`qvm-*` komutları ve Qubes Manager) barındırır ve diğer her qube’un oluşturulmasını, başlatılmasını ve durdurulmasını düzenler. Bir saldırgan dom0’ın kontrolünü ele geçirirse tüm makinenin kontrolünü ele geçirir.

Bu yüzden Qubes onu agresif biçimde korur:

- **dom0’ın ağ erişimi yoktur.** İnternete hiç bağlanamaz.
- **dom0 uygulamalarını çalıştırmaz.** Tarayıcı yok, sohbet istemcisi yok, ofis paketi yok.
- **dom0 diğer qube’lara yalnızca küçücük bir arayüz açar.** Qube’lar onunla dar, denetlenmiş bir mekanizma (qrexec ve Admin API) üzerinden konuşur, rastgele ağ yuvaları üzerinden değil.

Güncellemeler dom0’a, paket imzaları doğrulanarak `qubes-dom0-update` aracıyla belirlenmiş bir güncelleme qube’u üzerinden ulaşır. Güncelleme qube’u indirir; dom0 doğrular ve kurar.

### Kanun sayman gereken dom0 kuralları

1. **dom0’da asla gezinme ve güvenilmeyen dosya açma.** Asla.
2. **Başka qube’lardan dom0’a dosya kopyalama**; çok dar ve iyi anlaşılmış istisnalar dışında. Veriyi dom0’a kopyalamak, tam olarak onun saldırıya uğrama biçimidir.
3. **dom0’a üçüncü taraf yazılım kurma**; Qubes projesinden olduğu ve doğruladığın durumlar dışında.
4. **Bir qube’a diğerleri üzerinde yönetim yetkisi verme**; net bir nedenin yoksa ve sonucunu anlamıyorsan.
5. **dom0’ı ve tüm şablonları güncel tut.** Xen Güvenlik Danışma Notlarını (XSA’lar) ve Qubes Güvenlik Bültenlerini kontrol et.

Admin API kısaca anılmayı hak ediyor. Son sürümlerde yönetim eylemleri yalnızca dom0’a sabitlenmiş değildir. İlke olarak ayrı bir yönetim qube’una devredilebilen bir API üzerinden akarlar. Salt tabanlı yapılandırma sistemi bunu kullanır: ayrılmış bir yönetim qube’u, dom0 içinde rastgele kod çalıştırmadan diğerlerine yapılandırma uygular. İleri düzey kullanıcılar grafik ortamı dom0’dan ayrı bir GUI alanına taşıyabilir; bu da dom0’ın kendisinin güvenmesi gereken şeyi daha da küçültür. Bu kurulumlar güçlüdür, bazı yerlerde hâlâ olgunlaşmaktadır ve herhangi bir şeyi etkinleştirmeden önce resmî belgeleri yakından okumak gerekir.

### Kullanacağın qube türleri

- **Şablon qube’lar** işletim sistemini ve kurulu yazılımı barındırır (örneğin Fedora, Debian veya Whonix şablonları). Birçok AppVM tek bir şablonun salt okunur kök dosya sistemini paylaşır.
- **Uygulama qube’ları (AppVM’ler)** çalıştığın yerlerdir. Kök dosya sistemleri şablondan gelir, ama ana dizinleri özeldir ve kalıcıdır.
- **Kullan-at qube’lar** sıfırdan oluşturulur, kullanılır ve yok edilir. Birinde olan her şey kapandığında kaybolur. Güvenilmeyen dosyalar ve riskli bağlantılar için idealdirler.
- **Bağımsız (standalone) qube’lar** kendi kök dosya sistemlerine sahip tam kopyalardır. Bir şablonda yaşayamayan özel yazılımlar için idareli kullan.
- **Hizmet qube’ları** altyapıyı çalıştırır: `sys-net` (ağ donanımı), `sys-firewall` (ağ filtreleme), `sys-usb` (USB denetleyicisi), `sys-whonix` (Tor ağ geçidi) ve bir VPN qube’u gibi oluşturduğun diğerleri.

Şablonların ince ama önemli bir özelliği vardır: bir şablondaki ele geçirme, onu kullanan her qube’u etkiler. Bu yüzden yazılımı yalnızca güvenilir kaynaklardan kurar ve şablon sayısını az ve bilinçli tutarsın.

### Güvenlik aracı olarak ağ topolojisi

Varsayılan olarak qube’lar internete bir zincir üzerinden bağlanır: AppVM’in `sys-firewall`’a bağlanır, o da gerçek ağ kartını barındıran `sys-net`’e bağlanır. Bu zinciri yeniden düzenleyerek çok farklı ağ kimlikleri oluşturabilirsin.

Örneğin:

- Bir **sivil** qube `sys-firewall` ve normal bağlantın üzerinden bağlanır.
- Bir **hassas** qube yalnızca ayrılmış bir Whonix ağ geçidi üzerinden bağlanır; böylece trafiği yalnızca Tor üzerinden çıkabilir.
- Bir **iş** qube’u, işvereninin ağ geçidi üzerinden yönlendiren bir VPN qube’u üzerinden bağlanır.
- Bir **kasa (vault)** qube’unun **hiç ağı yoktur**. Parolaları, anahtarları ve belgeleri barındırır ve ele geçirilse bile bunları ağ üzerinden sızdıramaz.

Bu, Qubes’in kimlik izolasyonu için gerçek gücüdür. Farklı personalar, hafızandan değil sistem tarafından zorlanan farklı ağ yollarına sahip olabilir.

### Üç persona için örnek bir yerleşim

İşte birçok insanın uyarladığı somut bir tasarım.

**Altyapı**

- `sys-net`: Wi-Fi ya da Ethernet donanımını yönetir. Ona güvenilmeyen muamelesi yap.
- `sys-firewall`: `sys-net`’in arkasında durur ve kuralları uygular.
- `sys-usb`: USB denetleyicilerini barındırır; böylece kötü niyetli USB cihazları sınırlandırılır.
- `sys-whonix-a` ve `sys-whonix-b`: orijinalden klonlanmış iki ayrı Whonix ağ geçidi; böylece her persona kendi Tor örneğini ve devrelerini alır.

**Persona A (sivil)**

- `civil-web` (AppVM, güvenilir renk): `sys-firewall` üzerinden normal gezinme ve bankacılık.
- `civil-mail`: yalnızca e-posta istemcisi.

**Persona B (herkese açık takma ad)**

- `pseud-web`: Tor Browser ya da bir Whonix workstation, ağ `sys-whonix-a` üzerinden.
- `pseud-write`: ağı olmayan, çevrimdışı taslak yazma qube’u; yayımlanmadan önce metinler ve görseller için.

**Persona C (hassas)**

- `sens-web`: `sys-whonix-b` arkasında bir Whonix workstation, gerekirse köprülerle.
- `sens-vault`: ağ yok, hassas belgeleri ve anahtarları barındırır.

**Paylaşılan**

- `vault`: parola yöneticisi ve GPG anahtarları, ağ yok; personaların asla bir kasayı paylaşmaması gerekiyorsa persona başına kasalar.
- `untrusted-dvm`: bilinmeyen dosyaları ve bağlantıları açmak için kullan-at şablon.

Kurallar basit. Persona B ya da C’nin hiçbir qube’unun ağ üst öğesi olarak asla `sys-firewall` ya da `sys-net` olmaz. Hiçbir qube varsayılan olarak başka bir personayla pano paylaşmaz. Bilinçli olarak izin verdiklerin dışında personaları bağlayan hiçbir şey yoktur.

### Veriyi güvenli taşımak

Qubes, qube’ların birbirinin dosyalarını okumasına izin vermez. Veri yalnızca *sen* başlattığında, kontrollü kanallar üzerinden taşınır.

- **Dosya kopyalama ve taşıma:** “Başka qube’a kopyala” ya da `qvm-copy` ve `qvm-move` kullan. Hedef özel bir klasörde bir kopya alır ve onaylaman için bir istem görürsün.
- **Pano:** Ctrl+C ile kopyala, sonra global Qubes panosuna göndermek için Ctrl+Shift+C tuşlarına bas; hedef qube’a geçip Ctrl+Shift+V tuşlarına bas ve normal biçimde yapıştır. İki adımlı tasarım, sessiz pano gözetimini önler.
- **Güvenilmeyen dosyaları açma:** “Kullan-at qube’da aç” (`qvm-open-in-dvm`) özelliğini kullan. Dosya kötü niyetliyse, kaybolan bir kullan-at qube’u istismar eder.
- **Belgeleri dönüştürme:** Qubes, PDF’leri ve görselleri ele almadan önce bunları bir kullan-at qube içinde güvenli, düzleştirilmiş sürümlere dönüştürebilir.

Qube’lar arası panoyu ve dosya aktarımlarını idareli kullanılacak kanallar olarak ele al. Her biri iki dünya arasında küçük bir köprüdür.

### Politika: qrexec kuralları

Qubes, qube’lar arası eylemleri dom0’daki `/etc/qubes/policy.d/` altındaki qrexec politika dosyaları üzerinden denetler. Her kural, hangi qube’un hangi diğer qube’daki hangi hizmeti çağırabileceğini ve yanıtın *allow*, *ask* ya da *deny* olduğunu söyler.

İşe yarar alışkanlıklar:

- Hassas qube’lar için varsayılanı **deny** yap ve yalnızca ihtiyacın olana izin ver.
- Nadir, önemli eylemler için **ask** kullan; böylece her seferinde bir istem görürsün.
- Her büyük değişiklikten sonra politikayı gözden geçir. Personaların arasındaki gerçek güvenlik sınırı politikadır.
- Politika dosyalarını yalnızca dom0’da, resmî araçlarla düzenle ve değişikliklerinin kaydını tut.

### USB ile başa çıkmak: klasik açık

USB cihazları takıldıkları makineye saldırabilir. Qubes bunu, USB denetleyicilerini `sys-usb` içine yerleştirerek ele alır; böylece kötü niyetli bir cihaz dom0 yerine ilk olarak kullan-at kalitesinde bir qube’ya çarpar.

Bir USB sürücü kullanmak için cihaz widget’ını ya da `qvm-usb` ve `qvm-block` komutlarını kullanarak onu ihtiyaç duyan qube’a bağlarsın. Bilinmeyen sürücüleri en çok güvendiğin qube’lara bağlama. Mümkün olduğunda güvenilmeyen sürücülerdeki dosyaları bir kullan-at qube içinde aç. `sys-usb`’nin giriş cihazlarının dom0’a erişmesine izin verecek şekilde yapılandırıldığı makinelerde USB klavyeler ve fareler konusunda özellikle dikkatli ol, çünkü bu ayar rahatlık karşılığında biraz güvenlikten ödün verir.

### Güncelleme ve yeniden üretilebilirlik

- Şablonları düzenli olarak güncelle, ardından **onları kullanan qube’ları yeniden başlat**. Güncellemeler bir şablona uygulanır, ama çalışan qube’lar yeniden başlatılana kadar eski sürümü tutar.
- Güncellemeler şablonlara güncelleme vekili üzerinden ulaşır; böylece şablonların tam ağ erişimine ihtiyacı yoktur.
- Kurulumunu kod olarak tanımlamak için Salt (`qubesctl`) kullan. Yeniden üretilebilir bir yapılandırma, kayıp ya da ele geçirmeden sonra hafızana güvenmeden yeniden kurmanı sağlar.
- Qubes’in yerleşik şifreli yedekleme aracıyla **yedekle**; dizüstünden ayrı saklanan bir harici sürücüye. Bir kez geri yüklemeyi dene. Test edilmemiş bir yedek bir umuttur, yedek değil.

### Qubes içinde Whonix

Qubes, Whonix için entegrasyon sunar. Pratikte şunları kullanacaksın:

- `sys-whonix`: Tor ağ geçidi qube’u. Persona başına ayrı ağ geçitleri oluşturmak için klonla.
- `anon-whonix`: tek ağ yolu `sys-whonix` üzerinden geçen bir workstation qube’u.
- `whonix-workstation-dvm`: Tor Browser ile tek seferlik Tor oturumları için kullan-at şablon.

En çok iki şey önemlidir. Birincisi, **persona başına ayrı ağ geçidi** ayrı Tor devreleri verir; böylece farklı personaların etkinliği tek bir Tor örneğinden çoklanmaz. İkincisi, Whonix korumalı bir qube’un ağını asla kendi ağ geçidinden başka bir şeye atama. Tek bir hatalı ayar gerçek ağını açığa çıkarabilir.

### İhtiyaç duyduğunda bir VPN qube’u

Bazı görevler VPN gerektirir; örneğin bir iş ağına erişmek ya da Tor’u engelleyen bir hizmet. Ayrılmış bir VPN qube’u oluştur, içinde WireGuard ya da OpenVPN yapılandır ve ihtiyaç duyan qube’ları onun arkasına yerleştir. Güvenlik duvarı kuralları kullan; tünel düştüğünde bu qube’ların trafiği `sys-net` üzerinden sızmak yerine engellensin. Tüneli bilerek kesip qube’un bağlantısını kaybettiğini doğrulayarak bunu test et.

### Qubes’in gerçekçi sınırları

Qubes sihir değildir ve dürüst kullanıcılar nerede durduğunu bilir.

- **Hipervizör hataları vardır.** Xen’in ciddi güvenlik açıkları olmuştur. İzolasyon güçlüdür, mutlak değildir. Sistemleri yamalı tut.
- **Donanım saldırıları ve yan kanallar** tamamen ortadan kalkmaz. Bellenim ele geçirmesi, Qubes’in tek başına çözebileceği bir şeyin dışındadır.
- **Davranış yine de onu kırar.** Yanlış qube’dan bir parola yapıştırırsan ya da tek bir qube içinde aynı tarayıcıda iki personaya giriş yaparsan Qubes sana yardım edemez.
- **Rahatlık seni zorlar.** İşi bitirmek için politikaları ne kadar gevşetirsen, o kadar az şeyin kalır.
- **Tek bir makinedir.** Cihaz kilidi açıkken el konur ya da kilidini açmaya zorlanırsan tam disk şifrelemesi yardımcı olmaz. Bölüm 6 zorlama planlamasını ele alır.
- **Tarayıcı parmak izi alma her qube’da geçerlidir.** Qubes personalarını makinede ayırır; tarayıcını herkesinki gibi göstermez.

### Qubes dizüstü bilgisayarlar için fiziksel koruma

- Uzun ve rastgele, yalnızca aklında ya da güvenli bir yerde saklanan güçlü bir tam disk şifreleme parolası kullan.
- Kurcalama kanıtı önlemlerini düşün: kurcalama kanıtı çantalardan veya çıkartmalardan, fotoğraflanmış vidalardan ve desteklenen donanımlarda isteğe bağlı Anti Evil Maid ya da coreboot tabanlı doğrulanmış önyükleme kurulumlarından.
- Web kameraları ve mikrofonlar gibi kullanılmayan donanımı mümkün olduğunda devre dışı bırak ve makinen varsa donanım öldürme anahtarlarını tercih et.
- Dizüstü bilgisayarı kararlı bir kişinin açabileceği bir yerde gözetimsiz bırakma.

### Günlük hayattan bir gün

Bu kurulumla disiplinli bir gün işte böyle görünür.

1. Dizüstünü aç ve diskin kilidini aç. Dom0 ağ olmadan açılır.
2. `sys-net`, `sys-firewall` ve ağ geçitlerini başlat. Bankacılık ve e-posta için sivil qube’ları aç.
3. Hassas iş için `sens-web`’i kendi ağ geçidinin arkasında aç. `sens-vault` içinden bir belgeyi `qvm-copy` kullanarak oraya kopyala, istemi onayla ve çalış.
4. Tanımadığın bir PDF al. Sağ tıkla, kullan-at qube içinde aç. Kapat. Hiçbir şey kalmaz.
5. Şablonları haftada bir güncelle, ardından onları kullanan qube’ları yeniden başlat.
6. Oturumun sonunda tüm persona qube’larını kapat. Makineyi kilitle ya da kapat.

Seni koruyan şey yazılım değil, alışkanlıklardır. Qubes alışkanlıkları zorunlu kılınabilir hale getirir; bu yüzden sıradan insanların gerçekten çalıştırabileceği ciddi bir kişisel kompartımanlaştırma sistemine en yakın şeydir.

## Bölüm 5: GrapheneOS, duress PIN, USB-C Kontrolü ve Karşı Koyan Bir Telefon

Telefonun, sahip olduğun en tehlikeli cihazdır. Nerede uyuduğunu, kiminle konuştuğunu, neyi fotoğrafladığını ve geçen salı nerede olduğunu bilir. Aynı zamanda kaybolma, çalınma, ödünç alınma ya da senden alınma olasılığı en yüksek cihazdır.

GrapheneOS, Google Pixel telefonlar için sağlamlaştırılmış, açık kaynaklı, Android tabanlı bir işletim sistemidir. Ciddi bir tehdit modeli olan insanlar için en yaygın önerilen mobil işletim sistemidir ve çok belirli bir fikir etrafında kurulmuştur: **saldırgan telefonu fiziksel olarak elinde tutsa bile telefon saldırıya direnmelidir.**

Sürümlerle ilgili bir uyarı: GrapheneOS hızla ilerler ve duress PIN, USB-C kontrolleri ve otomatik yeniden başlatma gibi özellikler sürümler boyunca eklenmiş ya da iyileştirilmiştir. Belirli bir ayarı anlattığımda, güncel adını ve davranışını resmî GrapheneOS belgelerinde ve sürüm notlarında doğrula.

### Neden Pixel ve neden GrapheneOS

GrapheneOS yalnızca belirli Pixel cihazlarında çalışır. Bu bir kısıtlama değil, bir özelliktir. Pixel’ler sağlamlaştırılmış işletim sistemlerinin ihtiyaç duyduğu şeyleri sağlar:

- Disk şifreleme anahtarlarını koruyan ve kilit açma denemelerinin hızını sınırlayan bir **Titan M serisi güvenlik çipi**.
- Üçüncü taraf bir işletim sisteminin kendi imzalama anahtarını yüklemesine ve yine de doğrulanmasına izin veren, ardından önyükleyicinin yeniden kilitlendiği **doğrulanmış önyükleme**.
- Daha sonra cihazın kurcalanmadığını doğrulayabilmen için **donanım destekli kanıtlama**.
- Son modellerde güvenlik güncellemeleri için **uzun destek pencereleri**.

Güvenilir bir perakendeciden yeni ve desteklenen bir Pixel satın al ve liste değiştiği için satın almadan önce resmî desteklenen cihazlar listesini kontrol et. Operatöre kilitli birimler kurulumu zorlaştırabilir. Resmî web yükleyicisini kullanarak kur, talimatları yakından izle ve sonunda **önyükleyicinin kilidini yeniden kapat**. Kilidi açık bir önyükleyici tüm modeli çürütür.

### İlk kilit açmadan önce ile ilk kilit açmadan sonra

Bu tek kavram, fiziksel olarak önemli olan şeylerin çoğunu açıklar.

Bir telefon açıldıktan sonra hiç kilit açılmamışsa **İlk Kilit Açmadan Önce (BFU)** durumundadır. Verinin çoğu şifrelidir ve anahtarlar bellekte mevcut değildir. Adli bilişim çıkarma araçları bu durumdaki modern bir cihaza karşı çok zorlanır.

Kilidini açtığında telefon **İlk Kilit Açmadan Sonra (AFU)** durumuna girer. Artık uygulamaların çalışabilmesi için birçok anahtar bellekte durur. Bu durumda yalnızca *kilitli* olan bir telefon, yeniden başlatılmış bir telefondan çok daha savunmasızdır.

Pratik kural: **yeniden başlatma bir güvenlik özelliğidir.** Tehlike sezersen, örneğin bir sınır kuyruğu, bir polis durdurması ya da düşmanca bir arama, cihazı yeniden başlatmak onu en güçlü duruma geri döndürür. GrapheneOS bunu, seçilen bir hareketsizlik süresinden sonra cihazı yeniden başlatan bir **otomatik yeniden başlatma (auto-reboot)** ayarıyla pekiştirir. Yaşayabileceğin kısa bir süreye ayarla.

### Kilit ekranın ön kapıdır

Birincil kilit açma yöntemin olarak kısa bir sayısal PIN değil, **uzun bir parola** kullan. Titan çipi tahmin etmeyi hız sınırlar, ama güçlü bir sır yine de en iyi savunmandır.

Birkaç ilgili tercih:

- **Biyometrikler bir ödündür.** Parmak izi kullanışlıdır ve sıradan hırsızlığa karşı iyidir. Birçok yerde bir yetkili, senden bir parmağını sensöre koymanı istemeyi, bir parolayı açığa vurmanı zorlamaktan daha kolay zorlayabilir. Böyle bir durumla karşılaşabileceksen biyometrikleri kapat ya da olay olmadan önce kilitleme moduyla bunları nasıl hızlıca devre dışı bırakacağını öğren.
- Bir sonraki tam kilit açmaya kadar kilit ekranında biyometrikleri ve bildirimleri devre dışı bırakman gerektiğinde **kilitleme modunu** (güç menüsünden kullanılabilir) kullan.
- Omuz üstünden bakma ve leke saldırılarını boşa çıkarmak için bir PIN kullanman gerekiyorsa **PIN düzenini karıştır**.
- **Bildirimleri kilit ekranından uzak tut.** Önizlemeler içerik sızdırır.

### duress PIN ya da parola

**duress PIN ya da parola**, gerçek olanın yerine girildiğinde telefonun kilidini açmayan ikinci bir sırdır. Bunun yerine cihazın verilerinin hızlı ve geri alınamaz biçimde silinmesini tetikler. Fikir basit: telefonun kilidini açmaya zorlanıyorsan yanlış sırrı verebilir ve veriyi kurtarılamaz hale getirebilirsin.

Yanlış anlaşılmaları önlemek için üç önemli nokta.

**1. Bu bir tuzak değil, bir silmedir.** Sahte, masum görünen bir telefon açmaz. Veriyi yok eder ve cihazı yeniden kurulana kadar kullanılamaz hale getirir. Bir düşman “yanlış parola” ile “cihaz silindi” arasındaki farkı anlayabiliyorsa ne olduğunu bilir.

**2. Yıkıcıdır ve geri alınamaz.** Yalnızca yedek bir cihazda test et, asla günlük telefonunda değil. Önemli olan şeylerin gerçek, test edilmiş, şifreli yedeklerini tut; böylece kasıtlı ya da kazara bir silme hayatını yok etmesin. Bir çocuk gibi başka birinin yanlışlıkla tetikleyemeyeceğinden emin ol ve alışkanlıkla yazmayacağın bir duress sırrı seç.

**3. Hukuki ve pratik risk taşır.** Yasal bir emre yanıt olarak veriyi yok etmek, bazı yargı bölgelerinde delili engelleme ya da delil kurcalama olarak değerlendirilebilir. Bir silme ayrıca düşmanca bir tarafa saklayacak bir şeyin olduğunu söyler; bu da durumu bitirmek yerine tırmandırabilir. Özellik daha çok gasp girişimi, şiddetli hırsızlık ya da istismarcı bir partner gibi durumlarda savunulabilir; mahkeme ya da polis işin içine girdiğinde ise çok daha karmaşıktır. Yerel hukukunu anla ve politikanı *önceden*, net bir kafayla, o anda değil kararlaştır.

duress özelliğini birkaç araçtan biri olarak ele al. Birçok insan için daha önemli korumalar güçlü bir parolaya sahip olmak, BFU’ya yeniden başlatmak ve cihazda olabildiğince az hassas veri tutmaktır.

### Makul inkâr edilebilirlik: GrapheneOS ne sunar, ne sunmaz

GrapheneOS’ta **gizli bir birim yoktur**. Telefonu inceleyen bir düşman hangi kullanıcı profillerinin var olduğunu görebilir. Kimsenin varlığından haberdar olmayacağı biçimde koca bir hassas profili gizleyemezsin. Başarısı, düşmanının fark etmemesine bağlı bir plana güvenme. Şifrelemeye, en az veriye ve silme seçeneğine güven.

### USB-C portu: fiziksel saldırıların girdiği yer

Bir telefonu bilinmeyen bir bilgisayara, şarj cihazına veya kabloya takmak gerçek bir saldırı yüzeyidir. El konulan telefonlardan veri çıkaran adli bilişim araçları genellikle USB portuna dayanır. Bazen “juice jacking” denen kötü niyetli bir genel şarj istasyonu da telefonun veri hatlarıyla konuşmayı deneyebilir.

GrapheneOS, güvenlik ayarlarında bulunan bir **USB-C port kontrolü** ayarı verir. Tam etiketler sürüme göre değişebilir, ama desen bir merdivendir:

- **Tamamen kapalı:** port devre dışıdır; bir şey taktığında hiçbir şey olmaz.
- **Yalnızca şarj:** güç akar, veri akmaz.
- **Yalnızca kilitliyken şarj:** ekran kilitliyken port veri bağlantılarına izin vermez ve yeni bağlantılar sen kilidi açana kadar reddedilir.
- **Tamamen açık:** normal davranış.

Desteklenen donanımda kısıtlama düşük düzeyde uygulanır; bu da kötü amaçlı yazılımın geri açabileceği uygulama düzeyindeki bir anahtardan çok daha güçlüdür.

Önerilen alışkanlık: portu **tolere edebileceğin en kısıtlayıcı modda** tut ve en azından “yalnızca kilitliyken şarj” kullan. Dosyaları sık sık kabloyla taşıyorsan “yalnızca şarj”ı varsayılan olarak düşün ve yalnızca ihtiyacın olduğunda tam veri moduna geç. Çok yüksek riskli durumlarda portu tamamen kapat.

Bazı destekleyici alışkanlıklar:

- **Kendi şarj cihazını ve kablonu taşı.** Şarj kiosklarına, kiralık araç USB portlarına ya da bir yabancının dizüstü bilgisayarına takma.
- Başkasının portunu kullanmak zorunda kaldığında ucuz bir ikinci katman olarak **USB veri engelleyici** (yalnızca güç geçiren küçük bir adaptör) kullan.
- Desteklenen modellerde kablo şarjına alternatif olarak **kablosuz şarjın var olduğunu bil**.
- **Telefonunu güncel tut.** Bilinen birçok çıkarma yöntemi güncellemelerde düzeltilir.

### Profiller: tek telefonda ayrı hayatlar

GrapheneOS birden çok **kullanıcı profilini** destekler. Her profilin kendi uygulamaları, verisi, hesapları ve şifrelemesi vardır; böylece birinde olan şey diğerinden görünmez. Profilleri başlatıp durdurabilirsin ve her birinin kendi kilit sırrı olabilir.

Makul bir yerleşim:

- **Sahip profili:** yalnızca yönetim. Neredeyse boş tut. Cihazı denetleyen profil budur.
- **Günlük profil:** her gün kullandığın uygulamalar.
- **Hassas profil:** araştırma, kaynaklar ya da takma adlı bir persona. En az sayıda uygulama kur ve ona farklı bir ağ kurulumu ver, örneğin bir Tor istemcisi.

Profiller tamamen sonlandırılabilir; bu, profilin anahtarlarını bellekten temizler ve sırrı yeniden girilene kadar verisini erişilemez kılar. Bu harika bir alışkanlıktır: yalnızca ekranı kilitlemek değil, **işin bitince hassas profilin oturumunu sonlandır**.

Bir profil ayrı bir cihaz değildir. Profiller donanımı paylaşır; bu yüzden bellenim düzeyinde bir saldırı ya da izolasyondaki bir hata teorik olarak profiller arasında geçebilir. En yüksek riskli persona için ayrı bir telefon daha güçlüdür.

### Önem taşıyan izinler

GrapheneOS, stok Android’in sunmadığı kontroller ekler. Önemli olanlar:

- **Ağ izni anahtarı:** bir uygulamanın internet erişimini tamamen reddet. Bir not uygulamasının ya da hesap makinesinin ağa dokunmak için hiçbir nedeni yoktur.
- **Sensör izni anahtarı:** uygulamaların parmak izi alma ve yan kanallar için kullanabileceği hareket sensörlerine erişimi engelle.
- **Depolama Kapsamları (Storage Scopes):** bir uygulamanın tüm depolamanı değil, yalnızca seçtiğin klasörleri veya dosyaları görmesini sağla.
- **Kişi Kapsamları (Contact Scopes):** bir uygulamaya tüm adres defteri yerine yalnızca belirli kişilere ya da hiç kimseye erişim ver.
- **Uygulama başına Bluetooth ve Wi-Fi davranışı** ve radyoları otomatik kapatma zamanlayıcıları.

Bunları agresif biçimde kullan. Vermediğin her izin daha sonra kötüye kullanılamaz.

### Uygulamalar ve Google hizmetleri

- Uygulamaları güvenilir kaynaklardan kur. GrapheneOS’un çekirdek bileşenler için kendi uygulama mağazası vardır ve F-Droid ve diğerlerinden kurulumu destekler. Hassas işlevler için açık kaynak uygulamaları tercih et.
- GrapheneOS, isteğe bağlı bir **korumalı alana alınmış Google Play (sandboxed Google Play)** katmanına izin verir; Play hizmetlerini özel ayrıcalıkları olmayan normal bir uygulama olarak çalıştırır. Play’e bağlı bir uygulamaya ihtiyacın varsa bu, stok Android’den çok daha güvenlidir. Onu her yere değil, ihtiyaç duyduğun profile kur.
- Zorunda değilsen önemli hiçbir profile gerçek Google hesabını vermekten kaçın.
- Cihazı **root’lama**. Root’lamak güvenlik modelini kırar.

### Ağ ve radyo hijyeni

- **SIM’in ve operatörün** baz istasyonları üzerinden yaklaşık konumunu her an bilir. Bu yazılımla düzeltilemez. Konumunun belirlenmemesi gereken bir persona için SIM’siz, yalnızca Wi-Fi kullanan bir cihaz kullan ya da operatör bağlantısının var olduğunu kabul et.
- **Wi-Fi MAC adresleri** varsayılan olarak ağ başına rastgeleleştirilir. Bunu açık tut.
- Kullanmadığında **Bluetooth’u kapat**. GrapheneOS’un sağladığı otomatik kapatma zamanlayıcılarını kullan.
- **Güvendiğin Wi-Fi’yi tercih et.** Bilinmeyen genel ağlarda hassas etkinlik için Tor ya da bir VPN kullan.
- **Uçak modu bir mazeret değildir.** Radyoları durdurur, ama geçmiş konum geçmişi zaten var olabilir.
- **eSIM** konusunda dikkatli ol: profili operatör hesabına ve kimliğine bağlıdır.

### Telefonda hesaplar, mesajlaşma ve kurtarma

- Bir numaraya bağlanmaması gereken personalar için telefon numarası tabanlı değil **kullanıcı adı tabanlı iletişimi** destekleyen mesajlaşma uygulamalarını kullan.
- Uygun olduğu yerde **kaybolan mesajları** ayarla; alıcının yine de kendi kopyası olduğunu bilerek.
- Cihazının bütünlüğünü donanım kanıtlamasıyla doğrulamak için **Auditor** özelliğini ya da uygulamasını kullan; ideal olarak ikinci bir cihazla; böylece sen yokken birinin telefonu kurcalayıp kurcalamadığını tespit edebilirsin.
- Geri yükleyebileceğin **şifreli yedekler** yap. Onları telefondan uzakta sakla.

### Kurulum kontrol listesi

1. Güvenilir bir satıcıdan desteklenen bir Pixel satın al. Önyükleyici durumunu doğrula.
2. GrapheneOS’u resmî yükleyiciyi kullanarak kur. Önyükleyicinin kilidini yeniden kapat.
3. Uzun bir parola belirle. Biyometrikler konusunda bilinçli karar ver.
4. Otomatik yeniden başlatmayı kısa bir aralığa ayarla.
5. USB-C portunu kilitliyken yalnızca şarja ya da daha katı bir ayara getir.
6. Profiller oluştur: Sahip (boş), Günlük, Hassas.
7. İhtiyaç duymayan uygulamalar için ağı ve sensörleri devre dışı bırak.
8. duress PIN ya da parolayı yalnızca güncel belgeleri okuduktan, yedek bir cihazda test ettikten ve yedeklerinin çalıştığını doğruladıktan sonra yapılandır.
9. Şifreli yedekleri ayarla ve bir geri yüklemeyi test et.
10. Hızlıca güncelle. Her seferinde.

### Yaygın hatalar

- GrapheneOS’u kurup ardından aynı izleyicileri Google Play ve bir yığın uygulama üzerinden geri eklemek.
- Yeniden başlatılmış bir telefon çok daha güvenliyken, kilitli bir telefonu güvenli saymak.
- Alışkanlıkla USB portunu tam veri modunda bırakmak.
- Test edilmiş bir yedek olmadan duress silmeyi etkinleştirmek.
- Profillerin hassas bir personayı görünmez yaptığını varsaymak. Veriyi ayırırlar, varlığı gizlemezler.
- Hassas telefonu *ve* günlük telefonu birlikte taşımak; böylece baz istasyonu ve Wi-Fi geçmişi onları konum ve zamanla bağlar.

Sağlamlaştırılmış bir telefon seni görünmez yapmaz. Seni saldırması pahalı hale getirir ve sıradan insanlar için en çok önem taşıyan saldırıları, örneğin hırsızlık, sıradan çıkarma ve ucuz adli bilişim araçlarını, çalışma olasılığı çok daha düşük hale getirir.

## Bölüm 6: Fiziksel Güvenlik, Şarj, Sınırlar, El Koyma ve Zorlama

Yazılım güvenliği, saldırganın başka bir yerde olduğunu varsayar. Fiziksel güvenlik, senin yanında durduğu, cihazını tuttuğu ya da kilidini açmanı istediği anla ilgilidir. Bu, çoğu insanın atladığı OpSec parçasıdır ve birçok gerçek dünya başarısızlığının yaşandığı yerdir.

Buradaki amaç seni paranoyak yapmak değildir. Haftanın en kötü anının aynı zamanda her şeyi kaybettiğin an olmamasını sağlamaktır.

### Dört fiziksel durum

Fiziksel risklerin çoğu dört kategoriye girer. Her biri farklı bir plan gerektirir.

1. **Kayıp ya da hırsızlık.** Birisi cihazı şans eseri edinir. Ana savunma güçlü şifreleme, güçlü bir kilit sırrı ve uzaktan bağımsız korumalardır.
2. **Fırsatçı erişim.** Bir partner, ev arkadaşı, iş arkadaşı ya da akraba sen yokken cihaza dokunur. Savunmalar kilit ayarları, ortak hesap olmaması ve kayıtlı oturum açma bilgisi olmamasıdır.
3. **Arama ya da el koyma.** Bir yetkili ya da düşmanca bir taraf cihazı alır ve veri çıkarmayı dener. Savunmalar BFU durumu, USB kısıtlamaları ve en az veridir.
4. **Zorlama.** Yasal ya da yasadışı biçimde, kilidi açman ya da sırları açığa vurman için baskı görürsün. Savunmalar planlama, en az veri ve haklarını bilmektir.

### Alınabilecekleri azaltmak

En güvenilir fiziksel savunma aynı zamanda en sıkıcı olanıdır: **daha az taşı.**

- Hassas veriyi günlük taşıdığın bir cihazda tutma; kaçınabiliyorsan.
- Eski sohbetleri, eski fotoğrafları ve eski indirmeleri sil. Sahip olmadığın veri alınamaz ya da çıkarılamaz.
- Hassas belgeleri evde çevrimdışı, şifreli bir sürücüde tut; cebindeki telefonda değil.
- Hassas konuşmalar için kaybolan mesajları kullan ve karşındakinin de kullandığından emin ol.
- Her şeyi buluta senkronize etme. Bulut yedeği, telefona hiç dokunmadan bir şirketten talep edilebilecek ikinci bir kopyadır.

Kaybedilecek şey azaldıkça her risk kategorisi kolaylaşır.

### Şarj, kablolar ve USB sorunu

Şarj, en hafife alınan saldırı yüzeylerinden biridir, çünkü herkes her yerde şarj eder.

Bir USB-C portu hem güç hem veri taşır. Bilinmeyen bir kaynağa taktığında, veri bağlantısı kurmayı denemeyeceğine güveniyorsun. Riskler:

- Havalimanları, kafeler, oteller ve arabalarda telefonunla eşleşmeye çalışan **kötü niyetli ya da ele geçirilmiş genel şarj cihazları**.
- Sıradan görünen ama tuş vuruşu enjekte edebilen veya veri sızdırabilen gizli donanım içeren **tuzaklanmış kablolar**.
- Bilinmeyen bir kaynaktan gelen promosyon kabloları, USB sürücüleri veya şarj cihazları gibi **hediye cihazlar ve bedavalar**.
- El konulan telefonlarda USB portu üzerinden bağlanan **adli bilişim çıkarma kutuları**.

Sağlam alışkanlıklar:

- **Kendi şarj cihazını, kendi kablonu ve bir duvar prizini kullan.** Bu bir numaralı kuraldır.
- Evden uzakta şarj etmen gerektiğinde **bir güç bankası kullan**. Hiçbir şeyle veri konuşmaz.
- Bilinmeyen bir port kullanmak zorundaysan **bir USB veri engelleyici kullan**.
- **Telefonun USB-C portunu kilitliyken yalnızca şarja ya da daha katısına ayarla.** GrapheneOS’ta daha ileri gidip portu gerektiğinde tamamen devre dışı bırakabilirsin.
- **Bulduğun ya da sana verilen bir USB belleği asla takma.** Bu eski bir hiledir ve hâlâ işe yarar.
- **Kabloları güvenilir kaynaklardan satın al.** Bir kabloya aksesuar değil, cihaz muamelesi yap.
- **Bilgisayarının USB takıldığında ne yaptığını kontrol et.** Qubes’te `sys-usb` bu riski sınırlar.

### Seyahatte cihaz hijyeni

- **Temiz bir cihazla seyahat et**: az veri içeren yedek bir dizüstü bilgisayar ya da telefon; gerekirse varış noktasında yedekten geri yükle.
- Sınır geçişleri ve kontrol noktaları öncesinde biyometrikleri devre dışı bırak, cihazı kapat ya da yeniden başlat.
- Her cihazda güçlü bir parolayla tam disk şifrelemesi kullan.
- İhtiyacın olanı yedekle ve yedeği güvenli bir yerde bırak; böylece cihazı kaybetmek bir zahmet olur.
- Hassas iş için genel Wi-Fi’den kaçın. Kullanmak zorundaysan Tor ya da güvenilir bir VPN kullan.
- Toplum içinde dizüstü bilgisayarda gizlilik ekran filtresi kullan.
- Bir cihazı otel odasında ya da araçta korumasız bırakma. Durum gerektiriyorsa kurcalama kanıtı yöntemleri kullan.

### Sınırlar ve kontrol noktaları

Sınır kuralları çarpıcı biçimde değişir. Bazı ülkelerde yetkililer cihazları şüphe olmadan arayabilir ve parola vermeyi reddetmek girişin reddine, gözaltına ya da daha kötüsüne yol açabilir. Bazılarında daha güçlü korumalar vardır. Geçeceğin her ülkenin kurallarını bil ve risk yüksekse seyahatten önce bir avukatla ya da dijital haklar örgütüyle konuş.

Kahramanlık gerektirmeden riski azaltan genel ilkeler:

- **Taşıdığın cihazda olanı en aza indir.** Üzerinde az şey olan bir cihaz az şey ele verir.
- **Yetkililere yalan söyleme.** Yalan söylemek suç olabilir ve kötü bir günü felakete çevirebilir. Genellikle nazikçe reddetmek ya da kilidi açmayacağını söylemek ve düşünüp taşındığın sonuçları kabul etmek daha iyidir.
- **Vatandaşlığını, ikametini ve statünü bil**; çünkü vatandaşlar, sakinler ve ziyaretçiler için hakların ve risklerin farklıdır.
- **Hesaplar için de bir planın olsun.** Bir hesaba giriş yapman istenirse, verinin bulutta mı yaşadığını ve giriş yapmanın cihazdan daha fazlasını açığa çıkarıp çıkarmayacağını düşün.
- **Bir hileye güvenme.** Gizli bölümler, sahte uygulamalar ve akıllıca silmeler çoğu zaman başarısız olur ya da fark edilirse durumu kötüleştirebilir.

### Biri senden parolanı istediğinde

Üç çok farklı durum vardır ve bunlar birbirine karıştırılmamalıdır.

**Yetkililerden gelen yasal talep.** Yükümlülüklerin yargı bölgene bağlıdır. Bazı yerlerde bir cihazın kilidini açmaya yasal olarak zorlanabilirsin. Bazılarında bir parolayı açığa vurmaya zorlanamazsın, ama biyometrik vermeye zorlanabilirsin. Bu gerçekçi bir risksa önceden hukuki tavsiye al. Yasal bir emirden sonra veriyi, hukuki sonuçlarını anlamadan yok etme. Gözaltına alınırsan bir avukat iste ve mümkün olduğunca az konuş.

**Suç kaynaklı zorlama.** Bir soyguncu, kaçıran ya da gaspçı erişim istiyor. Kişisel güvenliğin önce gelir. Bir duress silme ya da sahte kurulum burada makul bir seçim olabilir, ama önceden planlanmalı ve saldırganı kışkırtma tehlikesiyle tartılmalıdır.

**İstismar ve yakın kontrol.** Bir partner ya da aile üyesi telefonunu görmek istiyor. Bu teknik olduğu kadar güvenlik sorunudur da. Teknik önlemler yardımcı olur, ama güvende olma, güvendiğin insanları devreye sokma ve ülkendeki bir aile içi şiddet savunucusu ya da yardım hattına ulaşma planının yerini tutmaz. Gizli takip yazılımlarının (stalkerware), ortak hesapların ve konum paylaşımı özelliklerinin sana karşı kullanılabileceğini ve izleme araçlarını kaldırmanın bir istismarcıyı uyarabileceğini unutma. Tehlikedeysen bir güvenlik planına ve profesyonel desteğe öncelik ver.

### Önceden yazılmış bir zorlama planı

Bunu baskı altında değil, sakin bir günde yap.

1. Yukarıdaki üç durumun her biri için **politikanı belirle**. Yaz.
2. **Neyi vereceğine ve neyi vermeyeceğine karar ver.** Yanıt “güvenliğimi korumak için kilit sırrımı veririm” olabilir.
3. **Bahsi küçült** ki karar kolaylaşsın: daha az veri, çevrimdışı depolama, ayrılmış personalar, test edilmiş bir yedek.
4. **Birine söyle.** Güvendiğin bir kişi acil durum planını ve sana ulaşılamazsa ne yapacağını bilmeli. Bir kontrol etme rutini kur.
5. **Pratik yap.** duress özelliklerini yedek bir cihazda test et. Yedekten geri yüklemeyi test et. Hiç denemediğin bir plan plan değildir.
6. **Aranacak kişileri bil:** bir avukat, bir dijital güvenlik yardım hattı, yerel bir savunucu.

Access Now’ın Dijital Güvenlik Yardım Hattı (Digital Security Helpline) ve Electronic Frontier Foundation gibi kuruluşlar, gezginler ve el koymayla karşılaşan insanlar için rehberler yayımlar. Başlamak ve güncel olanı doğrulamak için iyi yerlerdir.

### Ev ve iş yeri

Fiziksel OpSec sıradan mekânlarla da ilgilidir.

- **Ekranlarını kilitle.** Kısa otomatik kilit süreleri ayarla ve ayağa kalktığında elle kilitle.
- **Cihazları güvene göre ayır.** Hassas dizüstü bilgisayarını paylaşılan bir alanda bırakma.
- İşte, okulda ya da evde **paylaşılan bilgisayarlar ve ortak hesaplar** konusunda dikkatli ol.
- Birinin fiziksel erişimi olduğunu düşünmek için bir nedenin varsa **gizli izleme araması yap**. Tanımadık uygulamalar, beklenmedik cihaz yöneticisi izinleri, tuhaf pil tüketimi ve Wi-Fi’nde bilinmeyen cihazlar ara.
- **Yönlendiricini güvenceye al.** Varsayılan yönetici parolasını değiştir, bellenimi güncel tut ve uzaktan yönetimi devre dışı bırak.
- Güvenmediğin cihazlarda **kameraları ört ve mikrofonları sustur**. Fiziksel bir kapak neredeyse hiçbir maliyet taşımaz.
- **Belgeleri ve eski cihazları parçala ya da güvenli biçimde bertaraf et.** Eski sürücüler ve telefonlar için önce şifrele, ardından bertaraf etmeden önce düzgünce sil.

### Kurcalama kanıtı

Sen yokken birisi cihazına erişebiliyorsa bunu tespit edebilmek değerlidir.

- Dizüstü bilgisayarının nasıl göründüğünü, vidalar ve portlar dahil, fotoğrafla ve sonra karşılaştır.
- Benzersiz desenleri olan kurcalama kanıtı çıkartmalar ya da çantalar kullan ve bunların fotoğraflarını sakla.
- GrapheneOS’ta telefonunun yazılımının değiştirilmediğini doğrulamak için donanım tabanlı kanıtlama özelliğini kullan.
- Desteklenen dizüstü bilgisayarlarda doğrulanmış önyükleme ya da anti-evil-maid araçlarını kullan.

Kurcalama kanıtı bir saldırıyı durduramaz, ama bir cihaza ne zaman güvenmeyi bırakacağını söyler.

### Bir cihaz alındıktan ya da kaybolduktan sonra ne yapmalı

Cihaz gittiyse hızlı ve sakin hareket et.

1. **Cihazın ele geçirildiğini varsay.** İyimser olmaya çalışma.
2. **Parolaları değiştir**; üzerinde oturum açık olan hesaplar için, önce e-postadan başla, çünkü e-posta her yerdeki parola sıfırlamalarını denetler.
3. **Oturumları ve belirteçleri iptal et**; mesajlaşma bağlı cihazları ve uygulamaya özel parolalar dahil.
4. **Mobil operatörünle iletişime geç** ki SIM kilitlensin ve hesaplara bağlıysa yeni bir numara düşün.
5. **Risk altındaki insanlara söyle**; örneğin hesabından kimlik avı alabilecek kişiler.
6. **Anahtarları döndür**; cihazda bulunan şifreleme ya da imzalama anahtarları dahil.
7. **Ne olduğunu belgele** ki bildirmen gerekirse elinde olsun.

Daha önceki hazırlığın ne kadar iyiyse bu liste o kadar kısalır. Bu bölümdeki her şeyin amacı budur: her kötü günü önlemek değil, kötü bir günün kötü bir gün olarak kalmasını ve felakete dönüşmemesini sağlamak.

## Bölüm 7: Hesaplar, İletişim, Para, Üst Veri ve Veri Simsarları

Dünyanın en iyi dizüstü bilgisayarına ve en iyi telefonuna sahip olabilir ve yine de bir kurtarma e-postası, bir teslimat adresi ya da bir kişi arama web sitesi üzerinden kimliğinin tespit edilmesine yol açabilirsin. Bu bölüm OpSec’in “kâğıt izi” tarafını kapsar: bir gizlilik aracına hiç dokunmasan bile seni tarif eden hesaplar, mesajlar, ödemeler ve kamu kayıtları.

### Hesapların: temel

Çoğu hesap ele geçirme ve çoğu kimlik bağlantısı birkaç zayıf noktadan geçer. Önce bunları düzelt.

**Bir parola yöneticisi kullan.** Her hesap benzersiz, rastgele bir parola alır. Yeniden kullanım, sıradan insanlara zarar veren çoğu ihlalin kök nedenidir. Kompartımanlaştırılmış personalar için persona başına ayrı bir kasa tut; böylece birini açmak diğerlerini açığa çıkarmaz.

**Güçlü iki adımlı doğrulamayı aç.** Tercih sırasıyla: donanım güvenlik anahtarları (FIDO2/WebAuthn), ardından uygulama tabanlı tek kullanımlık kodlar, sonra SMS. SMS en zayıfıdır, çünkü telefon numaraları SIM değiştirme (SIM swapping) yoluyla ele geçirilebilir. Önemli her hesaba en az iki donanım anahtarı kaydet ve birini güvenli bir yerde ayrı sakla.

**E-postanı her şeyden önce koru.** E-posta ana anahtardır: neredeyse diğer her şeyin sıfırlama bağlantılarını alır. Birincil e-postana sahip olduğun en güçlü parolayı ve en güçlü ikinci faktörü ver. Farklı bağlamlar için farklı e-posta adresleri kullan ve gerçek gelen kutusunu açığa vurmadan ona yönlendiren e-posta takma adı hizmetlerini düşün.

**Telefon numaranı sıkılaştır.** Hesaplarına bağlı bir telefon numarası güçlü bir tanımlayıcıdır ve SIM takası hedefidir. Operatörünle iletişime geç ve bir numara taşıma PIN’i ya da hesap kilidi ayarla. Mümkün olduğunda telefon numaranı önemli hesaplardan bir kurtarma seçeneği olarak kaldır ve yerine bir donanım anahtarı koy.

**Kurtarma seçeneklerini gözden geçir.** Eski kurtarma e-postaları, eski telefon numaraları ve güvenlik soruları çoğu zaman gerçek zayıf noktadır. Güvenlik sorusu yanıtlarını parola yöneticinde saklanan rastgele dizelerle değiştir. Onları asla doğru yanıtlama.

**Bağlı uygulamaları ve oturumları denetle.** Artık kullanmadığın OAuth izinlerini iptal et. Eski cihazlardan çıkış yap.

### E-posta ve takma adlar

Takma ad, postaları gerçek gelen kutusuna yönlendiren ikincil bir adrestir. Sızarsa ya da spam almaya başlarsa ana adresine dokunmadan devre dışı bırakabilirsin.

Pratik bir kalıp:

- **Sivil e-posta:** bankalar, devlet ve aile için gerçek, istikrarlı adresin.
- Sıradan kayıtlar için **hizmet başına bir takma ad**; böylece adresini kimin sızdırdığını ya da sattığını tespit edebilirsin.
- **Hassas persona başına ayrı posta kutusu**; sivil gelen kutusuna gidiş ya da ondan yönlendirme yok.
- Tek seferlik kayıtlar için **bir kullan-at adres**.

Gizliliğe saygılı, güçlü kimlik doğrulamayı destekleyen ve yargı bölgene uygun sağlayıcılar seç. Herhangi bir e-posta sağlayıcısının şifrelenmemiş postayı okuyabileceğini unutma. Gerçekten hassas konuşmalar için e-posta, şifrelemeyle bile yanlış araçtır, çünkü üst veri (kim, ne zaman, konu satırları) görünür kalır.

### Mesajlaşma: şifreleme neyi gizler, neyi gizlemez

Uçtan uca şifreleme, mesajların *içeriğini* hizmetten ve aradaki herkesten korur. Otomatik olarak şunları korumaz:

- **Üst veri:** kim kiminle konuştu, ne zaman, ne sıklıkla, hangi IP adresinden.
- **Diğer uç:** alıcının cihazı, yedekleri ya da ekran görüntüleri.
- **Kimliğin,** hesap telefon numarana bağlıysa.

Bir mesajlaşma uygulaması seçerken şu soruları sor:

1. Varsayılan olarak, tüm sohbetlerde uçtan uca şifreli mi?
2. Protokol açık ve bağımsız olarak incelenmiş mi?
3. Hizmet ne kadar üst veri topluyor?
4. Telefon numarası gerektiriyor mu, yoksa kullanıcı adlarını destekliyor mu?
5. Kaybolan mesajları ve güvenli yedekleri destekliyor mu?
6. Kişi listesi özel tutulabiliyor mu?

Signal, protokolü iyi incelendiği ve üst veri toplaması asgari olduğu için çoğu insan için en yaygın önerilen seçenektir. Kullanıcı adlarını da destekler; böylece bir kişinin telefon numaranı görmesi gerekmez. Diğer mesajlaşma uygulamaları farklı ödünler sunar; bunlardan bazıları hiç telefon numarası ya da e-posta gerektirmez, bazıları Tor üzerinden çalışır. Hiçbiri kusursuz değildir. Bunları *senin* düşmanına göre değerlendir ve bu özellikler değiştiği için güncel durumlarını doğrula.

Her mesajlaşma uygulaması için iyi alışkanlıklar:

- Önemli kişilerle **güvenlik numaralarını ya da anahtarlarını doğrula**; yüz yüze ya da ikinci bir kanaldan.
- Hassas sohbetler için **kaybolan mesajları ayarla**.
- Cihaz başkalarının eline geçebilecekse **uygulamayı ayrı bir PIN ya da ekran kilidiyle kilitle**.
- Sohbetlerin **bulut yedeklerini kapat** ya da yedeğin yalnızca sende olan bir anahtarla şifrelendiğinden emin ol.
- Biri istedi diye **hassas konuşmaları daha az güvenli bir kanala taşıma**.
- Özel sohbetlerin **ekran görüntülerini** ne içerdiklerini düşünmeden iletme: adlar, zaman damgaları ve avatarlar.
- **Grup sohbetlerinin sızdığını varsay.** Bir grubun güvenliği en zayıf üyesinin güvenliğidir.

### Üst veri: sessiz sızıntı

İçerik söylediğin şeydir. Üst veri onun etrafındaki her şeydir ve çoğu zaman daha fazlasını anlatır.

- **Telefon kayıtları** kimi aradığını ve ne kadar süreyle konuştuğunu gösterir.
- Uygulamalardan, reklam ağlarından ve operatörlerden gelen **konum verileri** evini, iş yerini ve rutinlerini açığa çıkarır. Hassas konum geçmişinin ticari veri kümeleri, daha sonra bireyleri yeniden tanımlayan alıcılara satılır.
- **Fotoğraf EXIF verileri** GPS, cihaz ve zaman içerebilir.
- Dosyalardaki **belge özellikleri**, örneğin yazar adları, yazılım sürümleri ve düzenleme geçmişi, seni tanımlayabilir. Belgeler çoğu zaman gizli yorumlar ya da izlenen değişiklikler taşır.
- IP adresi ve zaman gibi **web isteği üst verileri** birçok noktada kaydedilebilir.

Üst veriyi azaltan alışkanlıklar:

- Paylaşmadan önce görsellerden ve belgelerden **üst veriyi ayıkla**. Birçok telefon ve araç dışa aktarımda konum verisini kaldırabilir ve özel araçlar belgeleri temizleyebilir.
- Uygun olduğunda **orijinaller yerine ekran görüntüsü paylaş** ve arka plan ayrıntılarını kontrol et.
- İhtiyacı olmayan uygulamalar için **kesin konumu kapat** ve “yalnızca kullanırken”i tercih et.
- Telefonunda **reklam kimliğini sıfırla ya da devre dışı bırak**.
- **Gerçek zamanlı paylaşım yapmadan önce düşün.** Hâlâ o konumdayken paylaşılan bir fotoğraf şu an nerede olduğunu ele verir.

### Para ve ödemeler

Ödemeler en kalıcı kimlik kayıtlarından bazılarıdır. Bankalar, kart ağları ve ödeme uygulamaları ayrıntılı kayıtlar tutar ve bunlar mahkeme celbiyle istenebilir ya da sızdırılabilir.

Bir yabancının senin hakkında öğrenebileceklerini azaltmak için:

- Bankan ya da bir hizmet destekliyorsa **sanal ya da tek kullanımlık kart numaraları kullan**. Bir numaranın sızması gerçek kartını açığa çıkarmaz.
- Yasal olduğunda ve hizmet izin verdiğinde, gerektirmeyen hizmetler için **gerçek adını ve adresini kullanma**.
- **Persona finanslarını ayrı tut.** Takma adlı bir persona, o bağlantının kabul edilebilir olduğuna karar vermediysen sivil kimliğini barındıran aynı hesaba ödeme almamalıdır.
- **Teslimat konusunda dikkatli ol.** Paketler ad ve adres taşır. Evini işaret etmemesi gereken teslimatlar için bir posta alma hizmeti ya da posta kutusu kullan ve hangi kimlik bilgilerini istediklerine dair yerel kuralları anla.
- **Ödemelerde anonimlikle ilgili hukuku** yargı bölgende anla. Bazı ödeme araçları diğerlerinden daha fazla gizlilik sunar; bazıları kendi hukuki ya da uyum yüklerini taşır. Gizlilik odaklı bir ödeme yönteminin risksiz ya da her yerde yasal olduğunu varsayma.

Gizlilik adına asla yasa dışı bir şey yapma. Amaç, sana zarar verecek insanlara kendini açığa vurmamaktır; vergiler gibi meşru yükümlülüklerden kaçmak değil.

### Veri simsarları ve kişi arama siteleri

Bu, çoğu insanı şaşırtan kısımdır. Yüzlerce şirket kamu kayıtlarını, satın alma geçmişlerini ve çevrimiçi verileri toplar, profiller oluşturur ve bunları satar. Bazı ülkelerde bir yabancı birkaç dolar ödeyerek ev adresini, akrabalarını, telefon numaralarını ve önceki adreslerini alabilir.

Taciz ya da takip riskiyle karşılaşan herkes için **bu kaynaklardan kendini kaldırmak, elde edilebilecek en yüksek getirili eylemlerden biridir.**

Nasıl yaklaşmalı:

1. **Kendini ara**; adın, şehrin ve telefon numaranla arama motorlarında ve büyük kişi arama sitelerinde. Nerede göründüğünü listele.
2. **Çıkma (opt-out) talepleri gönder** her siteye. Her birinin kendi süreci vardır; bazıları form, bazıları e-posta, bazıları kimlik ister. Her talebin kaydını tut.
3. **Düzenli olarak tekrarla.** Profiller yeniden ortaya çıkar, çünkü simsarlar diğer kaynaklardan yeniler. Takvimine yinelenen bir hatırlatıcı koy.
4. Zaman kısıtlıysa **bir kaldırma hizmeti düşün**. Bu hizmetler senin adına ücret karşılığı talep gönderir. İtibarlarını kontrol et ve işlem yapabilmek için kişisel verilerini aldıklarını bil.
5. Kişisel iletişim bilgilerini ya da diğer hassas verileri gösteren sonuçların kaldırılmasını isteyebileceğin **arama motoru araçlarını kullan**.
6. **Yaşadığın yerdeki hukuktaki gizlilik korumalarını kullan.** Bazı yerler sana verilerinin silinmesini isteme ya da satışından çıkma hakkı verir. Neyin geçerli olduğunu öğren.

Kontrol etmeye değer diğer kamu kaynakları:

- **Tapu ve mahkeme kayıtları**, çevrimiçi aranabilir olabilir. Bazı yargı bölgeleri risk altındaki insanlar için adres gizliliği programlarına izin verir.
- **Alan adı kayıtları (WHOIS).** Gizlilik koruması kullan ya da bir vekil üzerinden kaydet; böylece ev adresin herkese açık olmaz.
- **Şirket kayıtları**, mesleki lisanslar ve kurumsal bildirimler; bunlar çoğu zaman kişisel bir adres listeler.
- Bazı yerlerde herkese açık olan **seçmen listeleri**.
- Unuttuğun **eski hesaplar**, forum gönderileri ve fotoğraflar.

### Sosyal medya ayak izin

Sosyal medya, tacizin ana sahnesi ve aynı zamanda bunun için en büyük malzeme kaynağıdır. Onu düşmanca bakan birinin gözüyle gözden geçir.

- **Profillerini denetle.** Kendi hesaplarını ara. Kullanmadıklarını sil ya da sıkılaştır.
- İş yerleri, okullar, mahalleler, rutinler ve çocukların adları için **eski gönderileri, fotoğrafları ve biyografileri gözden geçir**.
- **Etiketleri ve anılmaları kontrol et.** Başkaları seni açığa çıkarabilir. Etiketlerin onayını gerektirecek şekilde ayarları değiştir.
- Gönderilerden ve profilinden **konum verilerini kaldır**.
- **Arkadaşlarından ve aileden** seninle ilgili kimlik belirten ayrıntılar paylaşmamalarını iste ve nedenini açıkla.
- Platform izin veriyorsa **arkadaş ya da takipçi listelerini kısıtla**, çünkü bağlantı listesi yakınındaki insanlara giden bir haritadır.
- **Ters görsel arama yapmayı düşün.** Başka yerde kullanılan bir profil fotoğrafı hesapları anında bağlayabilir. Takma adlı hesaplar için benzersiz görseller kullan.

### Kamu önünde konuşma ve gerçek adla görünürlük

Kamuya açık biçimde yazıyor, konuşuyor ya da çalışıyorsan bir miktar görünürlük işin parçasıdır. O zaman amaç **kontrollü görünürlüktür**: dünya, senin paylaşmaya karar verdiğini bilir, başka hiçbir şeyi değil.

- Ev adresini, aile ayrıntılarını ve günlük rutinlerini kamunun görüşünden uzak tut.
- Kamuya dönük iletişim için bir iş adresi ya da posta hizmeti kullan.
- Kamusal profesyonel varlığını özel kişisel hesaplarından ayır ve özel hesapları kilitli, farklı bir ad altında tut.
- Önceden neyi asla paylaşmayacağına karar ver ve bu kuralı, aksini yapmak gurur okşayıcı ya da yardımcı olacak olsa bile tutarlı biçimde uygula.

### Küçük bir aylık rutin

Güvenlik zamanla çürür. Kısa, tekrarlayan bir kontrol listesi bu çürümenin çoğunu önler.

- Cihazları, uygulamaları ve şablonları güncelle.
- Her personanın hesaplarını tanımadık oturum açmalar için kontrol et.
- Uygulama izinlerini ve bağlı hizmetleri gözden geçir.
- Kendini yeniden ara ve kaldırma talepleri gönder.
- Bir yedekten geri yüklemeyi test et.
- Sızmış olabilecek her şeyi döndür.

Ayda on beş dakika, bir şeyler ters gittikten sonra geçirilen panik dolu bir hafta sonundan çok daha etkilidir.

## Bölüm 8: Kalabalık Peşine Düştüğünde: Taciz ve Zorbalıktan Zararı En Aza İndirmek

Şimdiye kadar her şey hazırlıktı. Bu bölüm, hazırlığın gerçekle buluştuğu an içindir: hedef alınıyorsun, alay ediliyor, üzerine çullanılıyor, takip ediliyor, kimliğine bürünülüyor ya da ifşa ediliyorsun ve mümkün olan en az zararla bunu atlatman gerekiyor.

Önce birkaç dürüst gerçek.

- **Bu senin suçun değil.** Tacizciler hedeflerini kendi nedenleriyle seçer. Görünür olmak, yanılmak, haklı olmak ya da sadece yakınlarda bulunmak yeterlidir.
- **Onların ne yaptığını kontrol edemezsin. Neye ulaşabileceklerini, bunun sana neye mal olacağını ve nasıl toparlanacağını kontrol edebilirsin.**
- **Çoğu taciz kampanyası tükenip biter.** Kalabalığın dikkati kısadır. Senin işin çoğu zaman zirveyi güvenliğin, sağlığın, gelirin ve ilişkilerin sağlam olarak atlatmaktır.
- **İyilik halin, güvenlik planının bir parçasıdır**; ondan sonra gelen bir lüks değil.

Acil fiziksel tehlike içindeysen önce yerel acil servisle iletişime geç. Aşağıdaki her şey, düşünmek için güvenli bir yerin olduğunu varsayar.

### Zarar modeli: gerçekte ne acıtır

Taciz, birkaç ayrı kanal boyunca zarar verir. Hangilerinin etkin olduğunu bilmek, çabayı önemli olan yere harcamana yardımcı olur.

| Kanal | Nasıl görünür | Birincil savunma |
| --- | --- | --- |
| **Güvenlik** | İfşa (doxxing), takip (stalking), swatting, tehditler, fiziksel olarak gelip gösterme | Adres ve rutin verilerini kaldır, yetkilileri ve savunucuları devreye sok, çevrendekilere söyle |
| **Hesaplar** | Ele geçirme denemeleri, SIM takasları, parola sıfırlama selleri | Donanım anahtarları, operatör kilitleri, benzersiz e-postalar, oturum incelemesi |
| **İtibar** | Karalamalar, kimliğe bürünme, düzenlenmiş ekran görüntüleri, asılsız hikâyeler | Belgelendirme, sakin düzeltme, güvenilir müttefikler, platform bildirimleri |
| **Geçim** | İşverenlere, müşterilere, okullara ya da ev sahiplerine ulaşma | Onları erken uyar, kısa, olgusal bir açıklama hazırla |
| **İlişkiler** | Aile, arkadaşlar, partnerler, çocukları hedef alma | Onların görünürlüğünü kilitle, sessiz kalmalarını iste, onları bilgilendir |
| **Ruh sağlığı** | Sürekli bildirimler, korku, zihinde dönüp duran düşünceler, yalıtılmışlık | Maruziyeti azalt, izlemeyi devret, uyku, destek |

Bunlardan yalnızca bazılarının teknik olduğuna dikkat et. En çok zarar verenler çoğu zaman teknik değildir.

### İlk saat: sakinleş

Başladığında, yanıt verme, savaşma, açıklama yapma ve akışı her otuz saniyede kontrol etme dürtüsü gelir. Buna diren. Bunun yerine şunu yap.

1. **Nefes al ve paylaşım yapma.** İlk saatte yazdığın hiçbir şey durumunu iyileştirmez ve çoğu sana karşı kullanılır.
2. **Delili silme.** Ne gönderilerini ne de mesajlarını. Silmek iyi hissettirir ve sonra sana pahalıya mal olur.
3. **Bir güvendiğin kişiye söyle.** Yalnızlık tacizcinin dostudur. Sakin ve sadık birini seç ve ondan yardım iste.
4. **En önemli hesapları güvenceye al:** önce e-posta, sonra telefon operatörü, sonra sosyal medya, sonra bankacılık. Parolaları değiştir, donanım anahtarı ya da uygulama tabanlı iki adımlı doğrulamayı aç ve etkin oturumları gözden geçir.
5. Sosyal hesaplarında **gizlilik ayarlarını sıkılaştır**: özel ya da korumalı mod, kısıtlı yanıtlar, kısıtlı etiketleme, gizli takipçi listeleri. Sonra yeniden açabilirsin.
6. SIM takasını boşa çıkarmak için **telefon operatörüne** bir numara taşıma PIN’i ve yüz yüze doğrulama olmadan hesabı değiştirmeme notu eklemelerini söyle.
7. Finansal kimliğin risk altındaysa, ülkende mümkünse **kredini dondur ya da izle**.

Bu adımlar yaklaşık bir saat sürer ve en yaygın ciddi zararları kapsar.

### Her şeyi güvenli biçimde belgele

Delil en değerli varlığındır. Platform bildirimlerini, işveren görüşmelerini, hukuki işlemleri ve polis raporlarını destekler.

- **Tam sayfayı, kullanıcı adını, URL’yi ve tarih ile saati içeren ekran görüntüleri al.** Kırpılmış bir görselin göz ardı edilmesi daha kolaydır.
- **Orijinal bağlantıları kaydet ve mümkünse sayfaları güvenilir bir arşivleme yöntemiyle arşivle.**
- **Mesajları ve e-postaları orijinal biçimlerinde indir**; mümkünse başlık bilgileri dahil.
- **Bir kayıt tut:** ne olduğuna, kime, nerede ve ne yaptığına dair basit, tarihli bir liste. Sakin, olgusal bir dille yaz. Bir kayıt hafızadan çok daha güçlüdür.
- **Delili tacizcinin ulaşamayacağı bir yerde sakla:** şifreli bir klasör, çevrimdışı bir sürücü, güvenilir bir arkadaşın güvenli depolaması. Yalnızca ele geçirebilecekleri bir sosyal medya hesabında değil.
- **İki yerde yedekle.**

Önemli bir pratik: **görüntülemeyi devret.** Nefret dolu içeriğe tekrar tekrar bakmak sana zarar verir. Mümkünse güvendiğin bir arkadaştan istismar edici materyali okuyup, ekran görüntüsü alıp kaydetmesini iste; böylece sen yalnızca temizlenmiş bir özet görürsün. Birçok destek kuruluşu bunu bir “monitör” ya da “müttefik” sahibi olmak olarak tarif eder.

### Onu besleme

Çoğu tacizci bir tepki ister. Alışılagelmiş “trolleri beslemeyin” tavsiyesi pasiflikle ilgili değildir. Kampanyayı körükleyen dikkati onlardan esirgemekle ilgilidir.

- **Öfkeyle yanıt verme** ve kalabalıkla tartışma. Her yanıt yeni bir ekran görüntüsü, yeni bir alıntı gönderisi, yeni bir açı yaratır.
- **Tehdit etme, ifşa etme ya da karşılık verme**; cazip gelse ve onlar başlatmış olsa bile. Bu seni mağdurdan katılımcıya dönüştürür ve başına hukuki iş açabilir.
- **Tacizciyi hackleme, aldatma ya da yasa dışı yöntemlerle ifşa etmeye çalışma.** Bu çok kötü geri tepebilir ve çoğu zaman suçtur. Kimliğin belirlenmesi önemliyse bunu bir avukatın ya da polisin uygun kanallardan takip etmesine izin ver.
- **Yalnızca sessiz kalmak gerçek zarara yol açıyorsa, örneğin işini etkileyen bir asılsız iddiayı düzeltmek için tek, kısa, sakin bir açıklama yapmayı düşün.** Sonra dur. Fırtınanın ortasında onu güncellemeye devam etme.
- Etkileşmek zorunda olduğun kişilerle **“gri kaya” yaklaşımını kullan**: sıkıcı, kısa, duygusuz yanıtlar; beslenecek hiçbir şey vermezler.

Bazen etkileşmek işe yarar, özellikle küçük topluluklarda net bir açıklama söylentileri bitirebilir. Sağgörüyle karar ver ve kuşkuda sessizliği tercih et.

### Platform araçları: onları erken kullan

Platformlar kusurludur, ama araçları geç kullanmaktansa erken kullanmak çok daha iyidir.

- **Bolca engelle ve sessize al.** Engellemek zayıflık değildir. Ev temizliğidir.
- **Kimin yanıt verebileceğini, etiketleyebileceğini, mesaj atabileceğini ya da seni bulabileceğini sınırla.**
- Mevcut olduğunda **ortak engelleme listelerini ya da moderasyon filtrelerini** ve hakaretler, adın ve adresin için anahtar kelime filtrelerini kullan.
- **Sistematik olarak bildir.** Belirli kategoriyi (ifşa, kimliğe bürünme, tehditler, rıza dışı görüntüler) kullan ve delilini ekle. Kısa, olgusal bir bildirim duygusal olandan daha etkilidir.
- **Müttefiklerinden de bildirmelerini iste**; her biri yorumlarla yığmak yerine temiz bir bildirim dosyalasın.
- Tehditler, kimliğe bürünme ve özel bilgiler için **platformun eskalasyon yollarını kullan**. Bazılarının özel formları, bazılarının mağdurları destekleyen kuruluşlar için güvenilir ortak kanalları vardır.
- **Hesabı geçici olarak devre dışı bırakmayı ya da görünmez olmayı düşün.** Bu teslim olmak değildir. Zirve geçerken maruziyetini azaltan taktiksel bir geri çekilmedir. “Devre dışı bırakma” ve “silme”nin her platformda gerçekte ne yaptığını ve bunun saklamak istediğin delili yok edip etmeyeceğini kontrol et.

### İfşa edildiysen (doxxed)

İfşa etme (doxxing), adresin, telefon numaran, iş yerin ya da aile ayrıntıların gibi özel bilgilerinin sana zarar vermek için yayımlanması demektir. En ciddi taciz biçimlerinden biridir, çünkü çevrimiçi düşmanlığı fiziksel riske dönüştürür.

1. **Güvenliğini değerlendir.** Zarar görme riskin varsa acil servisle iletişime geç ve güvendiğin birinin yanında kalmayı düşün.
2. Bilginin göründüğü her platforma, ifşa ya da özel bilgi kategorisini kullanarak **gönderileri bildir**. Müttefiklerinden de aynısını yapmalarını iste.
3. **Arama motorlarıyla iletişime geç** ve kişisel bilgilerini içeren sonuçların kaldırılmasını iste.
4. **Veri simsarları** ve kişi arama siteleriyle iletişime geçip listelerini kaldırt. Bölüm 7’ye bak.
5. **Risk altındaki insanları haberdar et:** aile, ev arkadaşları ve yakın komşular; böylece kapıya gelen bir yabancıya kimse hazırlıksız yakalanmasın.
6. Tacizcilerden önce **işverenini, okulunu ya da ev sahibini haberdar et**; kısa, olgusal bir açıklamayla.
7. **Polisle konuş** ve onlara delil kaydını ver. Bir polis rapor numarası platform taleplerini ve sonraki hukuki işlemleri de destekleyebilir.
8. **Barınma durumunu düşün.** Adres yaygın biçimde duyurulduysa ve tehdit ciddiyse, birkaç günlüğüne bile geçici olarak başka yere taşınmak en etkili güvenlik önlemi olabilir. Bazı yerler adres gizliliği programları sunar.
9. **Değiştirilebilecek şeyleri değiştir:** telefon numarası, e-posta adresleri, teslimat alışkanlıkları, güzergâhlar ve rutinler.
10. Yargı bölgendeki yasalar hakkında **hukuki tavsiye al**. Bazı yerlerde ifşa etme ve özel bilgilerin kötü niyetle yayımlanması için özel cezai ve hukuki yollar vardır.

### Swatting ve asılsız ihbarlar

Swatting, birinin evine silahlı polis göndermek için asılsız bir acil durum ihbarı yapma eylemidir. Tehlikelidir ve bazen ölümcüldür.

Muhtemel bir hedefsen makul bir önlem: yerel polis departmanının acil olmayan hattıyla önceden iletişime geç, taciz edildiğini ve asılsız ihbarlarla hedef alınabileceğini anlat ve adresini not edip edemeyeceklerini sor. Politikalar değişir ve bir not garanti değildir. Ev arkadaşlarını ve komşuları bilgilendir; memurlar gelirse ne yapacağını bil: sakin ol, ellerini görünür tut, talimatlara uy ve bir avukatın iletişim bilgilerini hazır tut.

### Kimliğe bürünme ve sahte hesaplar

- **Sahte hesapları** kimliğe bürünme kategorisini kullanarak platforma bildir ve istenirse kimlik kanıtı sun.
- **Hedef kitleni uyar** sabitlenmiş kısa bir mesajla hesabın sahte olduğunu, gerçek kullanıcı adını açıkça belirterek.
- Adının ve fotoğraflarının varyasyonlarını bulmak için **varyasyonları ara**.
- Kullanmasan bile büyük platformlarda **gerçek kullanıcı adını ve adını kaydet**, böylece başkası onları kapamaz.
- **Tacizcinin taklit edemeyeceği bir kanaldan doğrula**; örneğin kendi web siten ya da güvenilir bir kuruluş.

### Mahrem görüntü istismarı ve deepfake’ler

Birisi mahrem görüntülerini paylaşırsa ya da paylaşmakla tehdit ederse veya senin sahte görüntülerini oluşturursa zarar ağır olabilir. Aynı zamanda giderek daha çok yargı bölgesinde suçtur.

- **Kusur sende değil**, görüntüyü başta sen paylaşmış olsan da olmasan da.
- **Tehditlerle etkileşme ve gasp taleplerini ödeme.** Ödeme çoğu zaman daha fazla talep getirir. Mesajları delil olarak sakla.
- **Bunun için geliştirilmiş kaldırma hizmetlerini kullan.** StopNCII.org, yetişkinlerin bir görüntünün karmasını (hash) oluşturmasına izin verir; böylece katılan platformlar görüntü cihazından çıkmadan eşleşen yüklemeleri engelleyebilir. 18 yaşın altındaki insanlar için NCMEC’in Take It Down hizmeti benzer bir mekanizma sunar. Cyber Civil Rights Initiative mağdurlar için bir yardım hattı yürütür.
- **Platformlara bildir**; rıza dışı görüntü kategorilerini kullanarak ve arama motorlarından sonuçları kaldırmalarını iste.
- **Hukuki tavsiye al ve bir polis raporu düşün**; özellikle kişi senin tanıdığın biriyse.

### İnsanlarını koru

Tacizciler çoğu zaman ailelere, partnerlere, arkadaşlara ve işverenlere saldırır, çünkü onlar daha kolay hedeflerdir ve acı verir.

- **Onları erken uyar**, kısa, sakin bir açıklama ve belirli isteklerle: sosyal hesapları kilitle, etkileşme, yabancılara yanıt verme, olağandışı iletişimi bildir.
- **Gizlilik ayarlarını sıkılaştırmalarını iste** ve bir süre seninle ilgili paylaşım yapmamalarını söyle.
- **Onlara yöneltilenleri belgelemelerine yardım et**.
- **İşverenine ya da okuluna kısa bir brifing ver:** neler oluyor, bu konuda ne yapıyorsun, soruları kime yönlendirmeliler ve neyi söylememeliler. Tek bir iletişim noktası ver; böylece personel baskı altında doğaçlama yapmaz.
- **Onlara senin duygularını yönetme yükü verme.** Bunun için ayrı bir destek yapın olsun: bir arkadaş, bir danışman ya da bir destek grubu.

### İtibar: sakin davran, yavaş inşa et

Taciz kampanyaları çoğu zaman gözünde nasıl göründüğünü kamu nezdinde tanımlamayı amaçlar. Karşı stratejin sıkıcı derecede güvenilir olmaktır.

- **Kısa, olgusal bir açıklama hazırla** ki bunu duyması gereken birkaç kişiye gönderebilsin: işveren, müşteriler, kilit meslektaşlar. Doğru olanı söyle, karşı tarafa saldırmaktan kaçın ve soruları özelden yanıtlamayı teklif et.
- **Tüm interneti kazanmaya çalışma.** Hayatını maddi olarak etkileyen insanların görüşüne odaklan.
- **Müttefiklerine yaslan**, ama onlardan sakin ve olgusal kalmalarını, senin adına tırmandırmamalarını iste.
- Mümkün olduğunda **olağan işini üretmeye devam et.** Tutarlı, normal davranış en iyi uzun vadeli çürütmedir.
- **Uzun bir kuyruk bekle.** Eski içerik yeniden gün yüzüne çıkar. Gelecekteki bir işverenin sorusuna bir paragrafla nasıl sakin yanıt vereceğine dair bir plan şimdi yazmaya değer.

### Hukuki ve kurumsal seçenekler

Hukuk yavaş ve kusurludur, ama önemli olabilir; özellikle tehditler, takip, ifşa, gasp ve rıza dışı görüntüler için.

- **Tehditleri ve takibi polise bildir** ve bir rapor numarası iste. Delil kaydını götür.
- **Bir avukatı düşün.** Bazıları ücretsiz danışma sunar ve bazı kâr amacı gütmeyen kuruluşlar çevrimiçi istismar mağdurlarını destekler.
- Uygulanabilir yerlerde **koruma kararlarını araştır**.
- **Resmi bir durdurma ihtarı (cease-and-desist) gönder** yalnızca hukuki tavsiyeyle; bazı durumlarda ortamı daha da kızıştırabilir.
- Tacizci bir meslektaş ya da öğrenciyse **iş yeri ya da okul süreçlerini kullan**. Yazılı şikâyetler kayıt ve yükümlülük oluşturur.
- **Hukuki manzaranın ülkeye ve eyalete göre farklılık gösterdiğini bil.** Bazı yerler çevrimiçi tacizi ciddiye alır, diğerleri neredeyse hiç almaz.

Bilmen gereken destek kuruluşları, diğerlerinin yanı sıra: risk altındaki sivil toplum için Access Now’ın Dijital Güvenlik Yardım Hattı, mahrem görüntü istismarı için Cyber Civil Rights Initiative, pratik rehberlik için PEN America’nın Online Harassment Field Manual’i ve yerel aile içi şiddet ve mağdur destek kuruluşları. Bunlardan hangilerinin ülkende çalıştığını kontrol et ve güvenmeden önce güncel iletişim bilgilerini doğrula.

### Özellikle zorbalık: tacizci tanıdığın biri olduğunda

Bazen tacizci bir yabancı değildir. Bir sınıf arkadaşı, iş arkadaşı, eski bir arkadaş ya da eski bir partner olabilir. Bu, stratejiyi birkaç yönden değiştirir.

- **Kurumlar harekete geçebilir.** Okulların ve işverenlerin davranış kuralları vardır ve şikâyette bulunduğun kişinin gerçek gücü olabilir. Şikâyetini yazılı yap ve kopyalarını sakla.
- **Sınırlar açık olabilir.** “Benimle iletişime geçme” diyen kısa, kararlı, yazılı bir mesaj net bir kayıt oluşturur. Bunu tartışma.
- **Senin hakkında daha fazlasını bilirler**; bu da hesap güvenliği riskini artırır. Parolaları değiştir, paylaşılan erişimi iptal et ve daha önce kurulmuş gizli takip yazılımı ya da konum paylaşımı olup olmadığını kontrol et; örneğin ortak aile konumları, ortak bulut hesapları ve eski Wi-Fi.
- **Sosyal ağ grafiğini onlardan uzaklaştır.** Ortak kişileri gözden geçir ve kimin bilgi aktarıyor olabileceğini düşün.
- **Reşit değilsen ya da reşit olmayan birine destek oluyorsan** güvendiğin bir yetişkini, okulu ve tehditler ya da cinsel içerik işin içindeyse polisi devreye sok. Bunu tek başına halledemezsin.

### Zihnini koru

Bu yumuşak bir ek değildir. Bir taciz kampanyası dikkatini, uykunu ve güvenlik hissini hedef alır. Bunlar çökerse planının diğer her parçası da çöker.

- **Maruziyetini sınırla.** Bildirimleri sessize al. Telefonunu belirli saatler boyunca kapat. Akışı belirli zamanlarda, ya da hiç kontrol etme.
- **İzlemeyi belirli bir süre için güvendiğin birine devret** ve seni ne için rahatsız etmeleri gerektiğini (örneğin inandırıcı tehditler) kararlaştır.
- **Uykuyu, yemeği ve hareketi koru.** Sıkıcıdır ve işe yarar.
- **Senden yana olan insanlarla bağını sürdür.** Yalıtılmışlık her şeyi daha da kötüleştirir.
- Güvende hissetmiyorsan, bunalmışsan ya da umutsuzsan **profesyonel destek ara**. Çevrimiçi istismar ya da travma konusunda deneyimli bir danışman yardımcı olabilir; bir akran destek grubu da öyle. Kendine bir şey yapabileceğini hiç düşünürsen hemen yerel acil servisle ya da ülkendeki bir kriz hattıyla iletişime geç. Bunu tek başına taşımak zorunda değilsin.
- **Bir fırtınanın şeklini hatırla.** Dikkat önce yükselir sonra düşer. Ortasında inanması zordur, ama çoğu kampanya böyle biter.

### Fırtınadan sonra

Zirve geçtiğinde sessizliği kullan.

1. **Neyin işe yaradığını ve neyin yaramadığını gözden geçir.** Tehdit modelini güncelle.
2. **Temizliği tamamla:** veri simsarı kaldırmaları, hesap denetimleri, gizlilik ayarları, silinen eski içerik.
3. **Yardım edenlere teşekkür et.**
4. **Bundan sonra çevrimiçi nasıl görünmek istediğine karar ver:** aynı, daha sessiz, takma adlı ya da başka bir yerde. Bunların hepsi meşrudur.
5. **Aylık rutinini yerleştir** (Bölüm 7), böylece bir sonraki sefer daha küçük olsun.

Hedef alınmak seni zayıf yapmaz ve bunu atlatmak kusursuzluk gerektirmez. Bir plan, küçük bir ekip ve dikkatin dağılıp gitmesini bekleyecek sabır gerektirir.

## Bölüm 9: Yaygın Hatalar, Kontrol Listeleri ve Akıllıca Bir Başlangıç

Şimdiye dek birçok araç gördün. İşte sıkıştırılmış hâli: çoğu gerçek başarısızlığa neden olan hatalar, gerçekten izleyebileceğin aşamalı bir plan ve bunu sürdürülebilir kılma üzerine birkaç kapanış düşüncesi.

### Çoğu başarısızlığa neden olan on hata

1. **Tehdidi tanımlamadan araç satın almak.** Yanlış düşmana yönelik karmaşık bir kurulum çabayı boşa harcar ve asıl boşluğu yine açık bırakır.
2. **Tanımlayıcıları yeniden kullanmak.** Kullanıcı adları, e-postalar, telefon numaraları, profil fotoğrafları ve yazma tuhaflıkları personaları herhangi bir teknik saldırıdan daha hızlı bağlar.
3. **Akışları bir kez karıştırmak.** Hassas bir hesaba yanlış tarayıcıdan ya da ağdan “sadece bu seferlik” giriş yapmak, çoğu yanmanın olduğu yoldur.
4. **Kilitli bir telefona güvenmek.** Açıldığından beri kilidi açılmış bir cihaz, yeni yeniden başlatılmış olandan çok daha fazla açıktadır.
5. **Bulutu unutmak.** Yedekler, fotoğraf senkronizasyonu ve hesap geçmişi, hayatının başka birinin elindeki ikinci kopyalarıdır.
6. **Zayıf e-posta güvenliği.** E-postan düşerse her şey düşer.
7. **Veri simsarlarını ve kamu kayıtlarını yok saymak.** Ev adresin muhtemelen bir arama uzağındadır ve araçlar bunu düzeltmez.
8. **Çok fazla kişiye söylemek.** İki kimliğini de bilen her kişi olası bir bağlantıdır.
9. **Sürdüremeyeceğin bir kurulum yapmak.** Bir ayda bırakılan sofistike bir sistem, yıllarca kullanılan basit bir sistemden daha kötüdür.
10. **Yedekleri ve provaları atlamak.** Bir silme, kayıp bir anahtar ya da başarısız bir güncelleme, kurtarmayı hiç test etmediysen felakete dönüşür.

### Aşamalı bir plan

Bunların hepsini bir anda yapmaya çalışma. Aşamalar boyunca ilerle ve tehdit modeline uyan aşamada dur.

**Aşama 1: hafta sonu temel çizgisi (birkaç saat)**

- Bir parola yöneticisi kur ve e-postadan başlayarak en önemli parolalarını değiştir.
- E-posta, bankacılık ve ana sosyal hesapların için donanım anahtarı ya da uygulama tabanlı iki adımlı doğrulamayı aç.
- Her cihazda tam disk şifrelemesini ve otomatik güncellemeleri etkinleştir.
- Mobil operatöründe bir numara taşıma PIN’i ya da kilidi ekle.
- Sosyal medya gizlilik ayarlarını sıkılaştır ve profillerinden konum verilerini kaldır.
- Kendini ara ve kişisel bilgilerinin nerede göründüğünü not et.

**Aşama 2: temizlik ayı**

- Veri simsarlarına ve kişi arama sitelerine çıkma talepleri gönder. Yinelenen bir hatırlatıcı koy.
- Farklı bağlamlar için ayrı e-posta adresleri ya da takma adlar oluştur.
- Eski hesapları denetle ve kullanmadıklarını sil.
- Fotoğraf ve belgeleri paylaşmadan önce üst veriyi ayıkla.
- Telefonundaki ve hesaplarındaki uygulamaları ve bağlı hizmetleri gözden geçir.
- Tehdit modelini, kırmızı çizgilerini ve acil durum kişilerini yaz.

**Aşama 3: sağlamlaştırılmış cihazlar (birkaç hafta sonu)**

- Tehdit modelin gerektiriyorsa desteklenen bir Pixel’de GrapheneOS gibi sağlamlaştırılmış bir telefon kurulumuna geç. Güçlü bir parola, kısa otomatik yeniden başlatma ve kısıtlayıcı bir USB-C port modu ayarla.
- Günlük ve hassas kullanım için ayrı profiller oluştur.
- Şifreli yedekler kur ve bir geri yüklemeyi test et.
- Tor Browser’ı doğru kullanmayı öğren. İhtiyacın varsa köprüleri kullan.
- Temiz, geçici oturumlar için Tails’i bir USB bellekte dene.

**Aşama 4: kompartımanlaştırma**

- Birden çok kimlik yönetiyorsan ya da düzenli olarak güvenilmeyen dosyalarla uğraşıyorsan, ayrılmış, desteklenen bir dizüstü bilgisayarda Qubes OS’a geç.
- Persona yerleşimini kur: ayrı qube’lar, ayrı ağ yolları, ağı olmayan bir kasa, güvenilmeyen dosyalar için kullan-at qube’lar.
- Persona başına Whonix ağ geçitlerini klonla. qrexec politikalarını gözden geçir.
- Kurulumunu Salt ile otomatikleştir; böylece yeniden kurabilesin.

**Aşama 5: operasyon**

- Zorlama ve kayıp planlarını yaz; kimi arayacağın ve neyi yapıp neyi yapmayacağın dahil.
- Güvendiğin bir kişiyle bir kontrol etme rutini oluştur.
- Aylık bakım rutinini çalıştır.
- Tehdit modelini altı ayda bir ya da her önemli hayat değişikliğinden sonra gözden geçir.

### Ana kontrol listesi

**Kimlik**

- [ ] Tehdit modeli yazıldı, kırmızı çizgiler dahil
- [ ] Persona başına ayrı kullanıcı adları, e-postalar ve fotoğraflar
- [ ] Takma adlı hesaplara bağlı telefon numarası yok
- [ ] Fotoğraflar ve belgeler üst veriden ayıklandı
- [ ] Persona kişi listeleri ayrı tutuluyor

**Ağ**

- [ ] Hassas gezinme için Tor Browser doğru kullanılıyor
- [ ] Tor kullanımının görünmemesi gereken yerlerde köprüler yapılandırıldı
- [ ] Bir persona, bir ağ yolu
- [ ] VPN yalnızca belirli bir amaç ve güvenilir bir sağlayıcıyla kullanılıyor

**Cihazlar**

- [ ] Her cihazda tam disk şifrelemesi
- [ ] Güçlü parolalar, biyometrikler bilinçli olarak kararlaştırıldı
- [ ] Telefon sağlamlaştırıldı; otomatik yeniden başlatma ve kısıtlı USB-C portuyla
- [ ] Hassas kullanım için ayrı profiller ya da cihazlar
- [ ] Birden çok persona için Qubes ya da eşdeğer kompartımanlar
- [ ] Dom0 temiz tutuldu: gezinme yok, güvenilmeyen dosya yok, ağ yok

**Hesaplar**

- [ ] Parola yöneticisi, her yerde benzersiz parolalar
- [ ] Kritik hesaplarda donanım anahtarları, ayrıca yedek bir anahtar
- [ ] E-posta her şeyden önce güvenceye alındı
- [ ] Operatör numara taşıma kilidi ve PIN’i
- [ ] Kurtarma seçenekleri gözden geçirildi ve sıkılaştırıldı

**Fiziksel**

- [ ] Kendi şarj cihazı ve kablosu, bilinmeyen USB portu ya da sürücüsü yok
- [ ] Sınır geçerken seyahat cihazı ya da en aza indirilmiş veri
- [ ] Zorlama planı yazıldı ve güvendiğin bir kişiyle konuşuldu
- [ ] Gözetimsiz bırakılan cihazlar için kurcalama kanıtı
- [ ] Yedekler test edildi ve ayrı saklandı

**Maruz kalma**

- [ ] Veri simsarı kaldırmaları yapıldı ve planlandı
- [ ] Kamu kayıtları ve alan adı kayıtları gözden geçirildi
- [ ] Sosyal medya düşmanca bir gözle denetlendi
- [ ] Aile ve arkadaşlara neyi paylaşmamaları gerektiği anlatıldı

**Tacize hazırlık**

- [ ] Delil kaydetme yöntemi önceden kararlaştırıldı
- [ ] Güvenilir bir “monitör” ya da müttefik belirlendi
- [ ] Destek kuruluşları yer imlerine eklendi
- [ ] İşveren ya da yakın kişiler için kısa, olgusal bir açıklama taslağı hazırlandı
- [ ] Bir adres yayımlanırsa geçici olarak başka yere taşınma planı

### Sürdürülebilir kılmak

OpSec teknik zayıflıktan çok tükenmişlikten başarısız olur. Birkaç ilke onu yaşanabilir kılar.

- **Yapabildiğin şeyleri otomatikleştir.** Otomatik güncellemeler, parola yöneticileri ve planlı hatırlatıcılar irade gücünün yerini alır.
- **Güvenli yolu kolay yol yap.** Güvenli bir alışkanlık hantalsa stres altında onu bırakırsın. Kurulumu, öyle olmayana kadar düzelt.
- **Gözden geçir, takıntı yapma.** Aylık bir kontrol yeterlidir. Sürekli kontrol bir belirtidir, savunma değil.
- **Hayatının yerini almasına izin verme.** Güvenliğin amacı, daha az korkuyla konuşmanı, çalışmanı, seyahat etmeni ve insanları sevmeni sağlamaktır. Kurulumun seni mutsuz ediyorsa kurulumu değiştir.
- **Alçakgönüllü kal.** Araçlar değişir, düşmanlar da. Tor Project’i, GrapheneOS ve Qubes proje duyurularını ve güvenilir dijital güvenlik kuruluşlarını takip et ve pratiğini güncelle.
- **Dikkatle paylaş.** Çevrendeki insanlar için yapabileceğin en iyi şey, onların Aşama 1’e ulaşmasına yardım etmektir. Makul bir temel güvenliğe sahip bir topluluk, zayıf bir ağdaki birkaç sağlamlaştırılmış bireyden çok daha zor taciz edilir.

### Öğrenmeye nerede devam etmeli

Aşağıdakiler iyi başlangıç noktalarıdır. Siteler, rehberler ve öneriler değiştiği için her birini doğrula.

- Electronic Frontier Foundation’ın Surveillance Self-Defense rehberleri
- Tor Project’in belgeleri ve destek sayfaları
- Resmî GrapheneOS web sitesi, kullanım rehberi ve sürüm notları
- Qubes OS belgeleri ve güvenlik bültenleri
- Access Now’ın Dijital Güvenlik Yardım Hattı
- PEN America’nın Online Harassment Field Manual’i
- Mahrem görüntü istismarı için Cyber Civil Rights Initiative ve StopNCII.org
- Ülkendeki yerel dijital haklar ve mağdur destek kuruluşları

### Son düşünceler

İnsanlara çevrimiçi zarar verenler genellikle dahi değildir. Sabırlıdır, motive olmuştur ve bir tanesi bağlanana kadar binlerce küçük ayrıntıya bakmaya razıdır. Savunma da dahi olmak değildir. Onlara bağlanacak hiçbir şey bırakmayan uzun, sıkıcı küçük seçimler listesidir.

Görünmez olman gerekmiyor. **Bulunması zor, bağlanması zor, baskı altına alınması zor ve hızla toparlanan** biri olman gerekiyor. Hayatına uyan aşamayı seç, dikkatle kur, pratik yap ve sık sık gözden geçir.

Ve şu anda bir fırtınanın ortasındaysan: göründüğünden daha dayanıklısın. Temel şeyleri kilitle, güvendiğin birine söyle, sakin bir biçimde belgele, uykunu koru ve kalabalığın dikkatinin dağılıp gitmesine izin ver. Neredeyse her zaman gider.

*Bu makale genel eğitim materyalidir; hukuki tavsiye ya da profesyonel güvenlik danışmanlığı değildir. Yasalar ve yazılımlar değişir. Güncel belgeleri doğrula ve durumun ciddiyse nitelikli profesyonellere danış.*
