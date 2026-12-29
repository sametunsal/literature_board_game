# Edebina: Yeniden Yapım Değerlendirmesi ve Planı

- **İncelenen sürüm:** `main` @ `4a1c2d5`
- **Kurallar:** [OYNANIS_KORUMA_SARTNAMESI.md](OYNANIS_KORUMA_SARTNAMESI.md)
- **Durum:** öneri. Uygulamaya başlanmadı.

## Özet

1. **Öneri:** Godot 4.8 ve statik tipli GDScript ile, sabit kameralı gerçek 3B masa. Karar, Flutter'a dönüş seçeneği açık tutularak bir prototip kapısına bağlanmalı.
2. **Motor asıl sorununuz değil.** Oyunda tek bir arka plan görseli var, tahta beyaz dikdörtgenlerden oluşuyor ve sanat yönetimi yok. Bunlar değişmezse Godot'ta da aynı sonucu alırsınız.
3. **Oyun tasarlanandan çok uzun.** Hedef 15–25 dakika. Dört oyuncuda tahminim yaklaşık iki saat. Hızlı animasyon bunu yarıya bile indirmiyor.
4. **Mevcut kurallarda kilitlenme dahil gerçek hatalar var.** Birebir koruma bunları da taşır; önce sizin karar vermeniz gerekir.

---

## 1. Mevcut oyunun değerlendirmesi

### 1.1 Yapı

| Alan | Bulgu |
|---|---|
| Boyut | Sunum yaklaşık 19.000 satır; kural, veri ve durum yaklaşık 7.800 satır |
| Merkez | `GameNotifier`, 2.801 satır; kural, zamanlama, pencere, ses, bot ve log aynı sınıfta |
| Kural servisleri | Ekonomi, kitap, kart ve soru servisleri büyük ölçüde temiz ve test edilebilir |
| Sızıntılar | Soru seçimi yazı tipi ölçümüne, "yazıcı" cezası kart metnindeki kelimeye, sıra akışı animasyon gecikmelerine bağlı |
| Rastgelelik | Beş ayrı tohumsuz `Random`; bir oyun yeniden üretilemez |
| Kilitler | `_isProcessing`, `_isProcessingAction`, epoch, ertelenmiş tur sonu, yedi `Completer`, iki kurtarma zamanlayıcısı |
| Kayıt | Yazılmış ama hiçbir yerden çağrılmıyor; yarım kalan oyuna dönülemiyor |
| Yayın | `com.example` uygulama kimliği, sürüm yapısı debug anahtarıyla imzalı |

Kilit katmanları ayrı ayrı akıllıca yazılmış. Ama hepsinin sebebi aynı: kuralın ilerlemesi animasyonun bitmesine bağlı. Yeni mimarinin çözmesi gereken asıl sorun budur.

### 1.2 Testler

- Statik analiz temiz.
- Tam koşuda 468 test geçti, **1 test kaldı** (`roll-again card keeps the bot rolling`). Aynı dosya tek başına 6 kez üst üste geçti, yani test kararsız. Tohumsuz rastgelelik muhtemel sebep; kanıtlamadım.
- Testler gerçek kural hatalarını kaçırmış. Kartla taşınan oyuncunun sorusu test ediliyor, ama Telif alıp almadığı edilmiyor.

### 1.3 Oyun süresi

Gerçek motoru bot kipinde sonuna kadar oynattım: her satırda 60 oyun, toplam 540 oyunun hepsi bitti.

| Oyuncu | Doğruluk | Medyan atış | Medyan soru | Bugünkü tempo | Hızlı sunum |
|---:|---:|---:|---:|---:|---:|
| 2 | %70 | 162 | 116 | ~58 dk | ~36 dk |
| 4 | %70 | 335 | 238 | ~119 dk | ~73 dk |
| 6 | %70 | 554 | 407 | ~200 dk | ~124 dk |
| 4 | %90 | 256 | 186 | ~92 dk | ~57 dk |

Atış ve soru sayıları ölçümdür; **dakikalar tahmindir**. Soru başına 12,5 saniye, kart başına 3,5 saniye varsaydım. Bugünkü tempo zar animasyonunun atlanmadığı durumdur. Hızlı sunum, atış başına 2,6 saniye ve kare başına 0,16 saniye varsayar.

Sınırlar: bot Meşk yapmaz, insanlar yaparsa oyun biraz kısalabilir. Simülasyon kopyasında satır ölçümü yaklaşık bir formülle değiştirildi.

**Sonuç:** Bugünkü sunum süreyi uzatıyor, ama asıl uzunluk kurallardan geliyor. Bunu izniniz olmadan değiştirmem; şartnamedeki K9 kararı bunun içindir.

### 1.4 İçerik

- 660 sorunun hepsinde dört farklı şık var ve doğru cevap şıklar arasında.
- 31 soru metni tekrar ediyor, 22 kimlik yineleniyor. Bir tekrar grubunda cevaplar çelişiyor.
- Havuzlar dengesiz: Edebiyat Akımları'nda 8, Teşvik'in kullandığı havuzda 5 kolay soru var.
- Dört oyunculu bir oyunda soruların yarısından fazlası tekrar (medyan 238 sorunun 131'i).
- "Ben Kimim?" kolay sorularının medyanı 403, en uzunu 897 karakter. Soru ekranı buna göre tasarlanmalı.

### 1.5 Neden "oyun gibi" hissettirmiyor

- Beyaz kareler, ince renk şeridi ve hazır Material ikonları.
- Renk dili bölünmüş: menü Osmanlı, tahta beyaz-mavi, zafer ekranı parşömen.
- On farklı yazı ailesi; internetten indirildikleri için çevrimdışı ilk açılışta yedek yazı tipine düşer.
- `toUpperCase()` Türkçe bilmez: "Edebi Sanatlar" başlığı "EDEBI SANATLAR" olur.
- Zar her atışta 6,1 saniye sürer.
- En önemli ilerleme olan Telif → Baskı → Cilt, tahtada küçük bir harf rozetidir.

### 1.6 Ne olacak

| Karar | Parçalar |
|---|---|
| **Aynen kullan** | Sorular, sözler, kitap/kart/tahta verisi, denge sabitleri, uygulama ikonu |
| **Lisansı doğrulanırsa kullan** | Müzikler ve efektler (yaklaşık 28 MB; kaynak bilgisi depoda yok) |
| **Referans olarak sakla** | Mevcut Flutter oyunu ve testleri; eşdeğerlik ölçümünün karşı tarafı |
| **Yeniden yaz** | Kural çekirdeği, tur akışı, tüm sunum, bot sürücüsü, kayıt |
| **Taşıma** | Kilitler, kurtarma zamanlayıcıları, `inJail`, Lottie zarı, kullanılmayan paketler, Unity betikleri |

---

## 2. Teknoloji karşılaştırması

| Ölçüt | Flutter + Flame | Godot 4.8 | Unity 6 |
|---|---|---|---|
| 2B arayüz ve Türkçe metin | **Çok iyi** | İyi | İyi |
| 2.5B masa | Elle perspektif, sahte ışık | **Yerleşik** | **Yerleşik** |
| Gerçek 3B | Deneysel | **Kararlı** | **Kararlı** |
| Kamera, ışık, gölge | Sınırlı | İyi | Çok iyi |
| Animasyon aracı | Kodla | **Editör + kod** | Editör + kod |
| Kural kodunu koruma | **Aynı Dart kodu** | Yeniden yazım | Yeniden yazım |
| Otomatik test | **Çok iyi** | İyi (ekransız çalışır) | İyi |
| Android / iOS | İyi | İyi (GDScript) | Çok iyi |
| Lisans | Açık kaynak | MIT | Gelir eşiğine bağlı |
| Metin tabanlı inceleme | **Çok iyi** | İyi (`.tscn`) | Orta |

**Flutter + Flame.** En güçlü yanı kural kodunun yerinde kalması. Ama Flame 2B bir motordur. 3B seçeneklerinden `flame_3d` hâlâ [deneysel](https://pub.dev/packages/flame_3d); `flutter_scene` ise [erken önizlemede ve Flutter'ın master kanalını istiyor](https://pub.dev/packages/flutter_scene/versions/0.19.0). Yayınlanacak bir oyunu bunlara dayandırmam. Hedef üstten görünen, zengin çizimli 2B bir tahta olsaydı **Flutter'da kalmanızı önerirdim**.

**Godot 4.8.** Fiziksel masa, ışık, gölge, kamera ve zar için doğru araç. 4.8 [Aralık 2026'da kararlı oldu](https://www.linuxcompatible.org/story/godot-48-stable-release-putting-all-the-pieces-together-lands-december-10-2026/) ve bilgisayarınızda kurulu. Çok yeni olduğu için sürümü sabitleyip yama sürümlerini izlemek gerekir. C# önermiyorum: mobil dışa aktarma [belgelerde deneysel](https://docs.godotengine.org/ja/stable/tutorials/scripting/c_sharp/index.html) ve bir kullanıcı 4.6.2'de [16 KB sayfa hizası sorunu](https://forum.godotengine.org/t/release-aab-violates-android-15-16kb-page-alignment-requirement-4-6-2/140036) bildirmiş. Bu oyunun hesap yükü GDScript için önemsizdir.

**Unity 6.** Mobilde en olgun seçenek; Personal sürümü [200 bin dolar altı gelir için ücretsiz](https://unity.com/products/pricing-updates). Ancak 26 karelik bir masa oyununda Godot'ya göre belirleyici bir kazanç getirmiyor; daha ağır proje yapısı ve lisans bağımlılığı getiriyor.

### Karar: Godot 4.8, tipli GDScript

Gerekçem, istediğiniz deneyimin (derinlik, fiziksel zar, kamera, masaya konan kitaplar) kararlı Flutter'da elle taklit edilmek zorunda olması. Bedeli açık: yaklaşık 19.000 satırlık arayüz atılır, kurallar yeniden yazılır ve metin ağırlıklı ekranlar Flutter'daki kadar kolay olmaz.

**Vazgeçme koşulu:** Aşama 3 sonunda orta seviye bir Android telefonda kare hızı, metin okunurluğu veya görsel kalite kapısı geçilemezse Flutter + Flame 2B seçeneğine dönülür. Kural şartnamesi, eşdeğerlik senaryoları ve sanat dili iki yolda da kullanılır.

---

## 3. Sanat yönetimi ve arayüz vizyonu

### Yön: "Babıâli, gece baskısı"

Dark Academia yerine, 1930'ların İstanbul'unda bir yayınevi masası. Dark Academia genel bir İngiliz kampüsü havasıdır. Oyunun ana eylemi ise **kitap yayımlamak**, içeriği Türk edebiyatı. Matbaa teması kuralın kendisini görünür kılar.

- **Malzeme:** koyu ceviz masa, keçe altlık, mat kâğıt, kurşun harf, mürekkep, bez cilt.
- **Işık:** soldan sıcak masa lambası, sağdan soğuk pencere ışığı.
- **Yasak:** her yerde altın parıltı, okunmayan süslü yazı, sürekli parçacık.

### İlerleme artık bir nesne

| Seviye | Karede görünen | Animasyon |
|---|---|---|
| Telif | Oyuncu renginde ipli el yazması | Kâğıt karenin üstüne kayar, mühür basılır |
| Baskı | Karton kapaklı kitap | Pres iner, kapak rengi çıkar |
| Cilt | Kalın, bez ciltli, ayakta duran kitap | Sırt kapanır, ad yaldızlanır, kısa yakın plan |

Oyuncu panelindeki üç boş raf yuvası Cilt'lerle dolar. Kazanma koşulu böylece her an görünür.

### Tahta ve kimlik

- Kitap kareleri kendi kapak illüstrasyonunu taşır; kategori hem renk hem **simgeyle** ayrılır.
- Köşeler küçük maketlerdir: Kütüphane, Kıraathane, İmza Günü masası, Başlangıç.
- Oyuncu kimliği üç kanaldan verilir: renk, piyon biçimi ve kitap ayracı deseni. Mevcut iki altın tonu birbirine çok yakın.
- Bütün yazılar oyuncuya dönük durur; üst kenarda ters yazı olmaz.

### Kamera ve hareket

Kamera sabit açılıdır (yaklaşık 50–55°). Zar, varış ve Cilt anında hafifçe yaklaşır. Serbest döndürme yoktur.

| An | Hedef süre | Bugün |
|---|---:|---:|
| Zar | 1,1 sn | 6,1 sn |
| Kare başına adım | 0,16 sn | 0,45 sn |
| Sıra geçişi | 0,4 sn | 1,2 sn |
| Cevap açıklaması | 0,9 sn | 2,4–2,5 sn |
| Kart açılışı | 0,6 sn | 0,5 sn bekleme + geçiş |
| Cilt töreni | 2,0 sn | 3 sn |

Her animasyon dokunuşla atlanır. "Azaltılmış hareket" ve "hızlı oyun" ayarları ilk sürümde olur. Zar sonucunu fizik belirlemez: sonuç kural çekirdeğinden gelir, kaydedilmiş gerçekçi atışlardan biri o yüzle bitirilir.

### Arayüz

- **Yatay ekran:** tahta solda ve ortada, sağda dar oyuncu sütunu, sağ alt başparmak bölgesinde tek ana eylem.
- **Soru:** metin solda, dört şık sağda; tahta arkada kararır. Uzun metin küçültülmez, kaydırılır. En küçük gövde yazısı 16 sp, dokunma alanı 48 dp.
- **Ödül:** tek toplam yerine gerekçeli satırlar ("Zor +8, geriden +4").
- **Yazı tipi:** iki aile. Okuma için Literata, arayüz için Inter; uygulamaya gömülür. `ğ ş ı İ ö ü ç â î û` otomatik test edilir, büyük harf çevrimi Türkçe kuralıyla yapılır.
- **Menüler de yatay** olur; bugünkü dikeyden yataya dönüş kalkar.
- **Ses:** kâğıt, pres, kurşun harf ve ahşap. Doğru, yanlış, ödül ve ceza ayrı seslerdir.

---

## 4. Teknik mimari

```
Girdi (dokunma / bot) ──Komut──▶ Kural çekirdeği ──Olay listesi──▶ Sunum sırası
                                      │                         (kamera, animasyon, ses, arayüz)
                                      └── Durum ──▶ Kayıt / iz
```

1. **Çekirdek** yalnızca `RefCounted` sınıflardır. `Node`, `await`, zamanlayıcı, ses ve metin ölçümü içermez.
2. **Komutlar:** `RollDice`, `Answer(index)`, `Acknowledge`, `ChooseMesk(category)`, `Cancel`, `EndGame`.
3. **Olaylar:** `DiceRolled`, `PawnMoved`, `QuestionAsked`, `AkceChanged(neden)`, `BookUpgraded`, `RoyaltyPaid`, `TurnPassed`, `GameWon`.
4. Kural sonucu **anında** hesaplanır; sunum olayları sırayla oynatır. Animasyonu atlamak durumu etkileyemez. Kilit ve kurtarma zamanlayıcısı gereksizleşir.
5. Tur, açık bir durum makinesidir: `AwaitRoll → AwaitAnswer / AwaitCard / AwaitMesk / AwaitAck → AwaitRoll | GameOver`. Geçersiz komut reddedilir.
6. Rastgelelik tek arayüzden gelir: `roll_die`, `pick_index`, `chance`.
7. Bot aynı komutları üretir; ayrıcalıklı yolu yoktur.
8. Durum sürümlü JSON olarak kaydedilir. Yarım oyuna dönüş ucuza gelir ama yeni bir özelliktir; ayrıca onayınıza sunarım.

```
remake/
  oracle/     # eski Dart motorunun iz üreten kopyası
  data/       # sorular, kartlar, tahta, satır sayıları (JSON)
  parity/     # senaryolar ve beklenen izler
  game/       # Godot projesi
    core/  presentation/  ui/  audio/  tests/
```

### Eşdeğerlik yöntemi

Aynı tohum iki dilde aynı sayıları üretmez. Bu yüzden tohum değil, **rastgele kararların kaydı** taşınır.

1. `oracle/` kopyasında beş `Random` kaynağı ve zamanlayıcılar enjekte edilebilir yapılır. `main` değişmez.
2. Eski motor oynar; her zar, kart, soru ve şans sonucu ile her adımdaki durum özeti kaydedilir.
3. GDScript çekirdeği aynı kaydı okur ve her adımda durumu karşılaştırır.
4. Soru seçiminde seçilen sorunun yanında **aday kümesi** de karşılaştırılır.
5. Onaylanan her düzeltme adıyla kayda geçer. Onaysız fark testi düşürür.

Karşılaştırılan alanlar: konum, Akçe, ceza, çift sayacı, ustalık ve ilerleme, sahiplik ve seviye, sorulmuş sorular, sözler, sıra, aşama, kazanan. Animasyon ve log metni karşılaştırılmaz.

---

## 5. Yol haritası

Takvim vermiyorum; ekip ve çizim kaynağı belli değil. Büyüklükler görelidir.

| Aşama | İçerik | Büyüklük | Bitti sayılması için |
|---|---|:---:|---|
| 0. Kararlar | K1–K11, ses lisansları, uygulama kimliği | K | Şartname donduruldu |
| 1. Referans | `oracle/`, iz biçimi, elle yazılmış 40+ senaryo, veri doğrulama | O | Aynı kayıt iki kez aynı izi veriyor |
| 2. Çekirdek | Tüm kurallar GDScript'te, ekransız | O | 1.000 tam oyunda onaysız fark yok |
| 3. Görsel prototip | Tahtanın bir kenarı, zar, piyon, soru kartı gerçek telefonda | O | **Godot devam/dur kararı** |
| 4. Dikey dilim | Bölüm 7 | B | Sizin oynayıp onaylamanız |
| 5. Tam içerik | 15 kapak, 4 köşe, tüm kartlar, Meşk, portföy, menüler, zafer | B | Baştan sona yer tutucusuz oyun |
| 6. Bot ve ses | Bot sürücüsü, ses dili, müzik geçişleri | O | Bot 500 oyunu takılmadan bitiriyor |
| 7. Sağlamlaştırma | Performans, erişilebilirlik, ekran boyutları, duraklatma | O | Bölüm 6'daki hedefler tutuyor |
| 8. Yayın | İmza, AAB, 16 KB hizası, mağaza; sonra iOS | O | Kapalı test yayında |

- **Dal:** `remake/godot`, çalışma `remake/` klasöründe. Eski oyun yerinde kalır.
- **PR:** her aşama en az bir PR; onayınız olmadan birleştirme yok.
- iOS için Mac ve Xcode gerekir.

---

## 6. Riskler ve test stratejisi

| Risk | Etki | Önlem |
|---|---|---|
| **Çizim kaynağı yok** | En büyük risk; motor değişir, görüntü değişmez | Aşama 3'ten önce modelleri ve kapakları kimin üreteceği belli olsun |
| Kuralın sessizce değişmesi | Denge bozulur | Kayıtlı eşdeğerlik; onaylı fark listesi |
| Hataların kural sanılması | Kilitlenme de taşınır | K1–K4 baştan karara bağlanır |
| Oyunun uzunluğu | Oyuncular bitirmeden bırakır | Hızlı sunum; K9 |
| Uzun Türkçe metin | Okunmaz soru ekranı | Prototip 897 karakterlik soruyla sınanır |
| Düşük seviye telefonlar | Isınma, takılma | Durağan ışık pişirme; Compatibility çizicisi yedek |
| Kitap kapağı ve yazar görselleri | Hak ihlali | Özgün illüstrasyon; mevcut kapaklar kopyalanmaz |
| Godot 4.8'in yeniliği | Gerileme | Sürüm sabitlenir, yama sürümleri dalda denenir |

**Test katmanları**

1. Formül ve sınır testleri: 14/15 fark, tam yarı Akçe, 2,5 yuvarlama, 0 Akçe.
2. Senaryo testleri: şartnamedeki her H ve T maddesi için en az bir tane.
3. Eşdeğerlik: her PR'da 100 oyun, gece 1.000 oyun.
4. Değişmezler: Akçe negatif olmaz, kitabın tek sahibi olur, her durumdan çıkış vardır.
5. Sunum: animasyon atlansa da atlanmasa da son durum aynıdır.
6. Görüntü karşılaştırması: 16:9, 20:9, 4:3 ve en uzun metinler.
7. Gerçek cihazda oynama testi.

**Önerilen hedefler (ölçülmedi, prototipte kesinleşir):** orta seviye telefonda 60 fps, düşük seviyede 30 fps; soğuk açılış 4 saniyenin altında; indirme 100 MB'nin altında. Bugünkü evrensel APK 57,6 MB.

---

## 7. İlk oynanabilir prototip

**Amaç:** Yeni görsel kaliteyi gerçek kurallarla, gerçek telefonda kanıtlamak.

**İçinde**

- 2 oyuncu, 26 karenin tamamı, kural çekirdeğinin tamamı ve 660 soru.
- Son kalitede: alt kenar (kare 0–8), zar, iki piyon, soru ekranı, birer Şans ve Kader kartı.
- Telif → Baskı → Cilt dönüşümünün üç aşaması.
- Oyuncu paneli, Akçe hareketleri, üç yuvalı Cilt rafı.
- Beş temel ses: zar, adım, doğru, yanlış, pres.
- Diğer kareler ve pencereler sade ama çalışır durumda.
- Geliştirici menüsü: Cilt'e bir adım kala, üçüncü çift, kartla taşınma senaryoları.

**Dışında**

Bot düğmesi, 3–6 oyuncu yerleşimi, menü cilası, koleksiyon, müzik, iOS, çevrimiçi oyun.

**Kabul ölçütleri**

1. Eşdeğerlik testleri onaysız fark olmadan geçer.
2. İki kişi yardım almadan bir oyunu 3 Cilt'e kadar bitirir.
3. Zar atıldıktan sonra hiçbir animasyon oyuncuyu 1,5 saniyeden uzun bekletmez; Cilt töreni hariç, o da atlanabilir.
4. En uzun soru telefonda yakınlaştırmadan okunur.
5. Yeni bir oyuncu, tahtaya bakarak hangi kitabın kime ait olduğunu ve seviyesini söyleyebilir.

---

## 8. Başlamak için gerekenler

1. Şartnamedeki **K1–K11** kararları.
2. Godot yönüne koşullu onay (Aşama 3 kapısıyla).
3. "Babıâli" yönüne onay veya itiraz.
4. Çizimleri kimin üreteceği: siz, bir çizer, satın alınan modeller veya karışım.

Onay gelirse ilk iş Aşama 1'dir. O aşamada görsel hiçbir şey üretilmez; sonraki her şeyin güvenilirliği ona bağlıdır.
