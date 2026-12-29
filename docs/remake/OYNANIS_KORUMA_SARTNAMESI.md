# Edebina: Oynanış Koruma Şartnamesi

- **Kaynak sürüm:** `main` @ `4a1c2d5`
- **Otorite sırası:** çalışan kod, sonra testler, sonra uygulama içi kural metni, en son belgeler (README, GDD, FABLE).
- **Durum:** onay bekliyor. Bölüm 13'teki kararlar verilmeden şartname dondurulmaz.

Etiketler:

- **[K]** Kodda okundu.
- **[D]** Değiştirilmemiş motorda test yazılarak doğrulandı.
- **[S]** Simülasyonla ölçüldü.

## 1. Kurulum ve sıra belirleme

| Kural | Değer |
|---|---|
| Oyuncu | 2–6, aynı cihazda sırayla [K] |
| Başlangıç | Kare 0, 0 Akçe, tüm kategorilerde ustalık 0 [K] |
| Sıra | Herkes 2 zar atar; toplam büyükten küçüğe sıralanır [K] |
| Eşitlik | Yalnızca **en yüksek** değerde eşit olanlar yeniden atar; yeni değer eskisinin **üzerine yazılır** [K] |
| Alt sıralardaki eşitlik | Yeniden atılmaz; liste sırası belirler [K] |
| Çiftler | Sıra belirlerken etkisizdir [K] |

> **Tuhaflık T1:** Yeniden atılan değer eskisini sildiği için eşitliği kazanan oyuncu birinciliği üçüncü bir oyuncuya kaptırabilir. Örnek: A=10, B=10, C=8; yeniden atışta A=4, B=3 gelirse sıra C, A, B olur. Kuralın ayrı bir modelinde bu, 4 oyunculu oyunların yaklaşık %3,6'sında, 6 oyunculuların %7,5'inde görüldü [S].

## 2. Tahta

26 kare. Kare 0 sağ alttadır; ilerleme alt kenarda sağdan sola, solda yukarı, üstte sağa, sağda aşağı doğrudur.

| Kare | Tür | İçerik | Kategori | Baskı | Cilt |
|---:|---|---|---|---:|---:|
| 0 | Başlangıç | | | | |
| 1 | Kitap | İntibah | Türk Edebiyatında İlkler | 8 | 18 |
| 2 | Kitap | Araba Sevdası | Edebi Sanatlar | 8 | 18 |
| 3 | Kitap | Aşk-ı Memnu | Eser-Karakter | 10 | 22 |
| 4 | Şans | | | | |
| 5 | Kitap | Sinekli Bakkal | Edebiyat Akımları | 10 | 22 |
| 6 | Kitap | Kuyucaklı Yusuf | Türk Edebiyatında İlkler | 12 | 26 |
| 7 | Kitap | Fatih-Harbiye | Eser-Karakter | 12 | 26 |
| 8 | İmza Günü | | | | |
| 9 | Kitap | Çalıkuşu | Ben Kimim? | 10 | 22 |
| 10 | Kader | | | | |
| 11 | Teşvik | | | | |
| 12 | Kitap | Dokuzuncu Hariciye Koğuşu | Edebi Sanatlar | 12 | 26 |
| 13 | Kıraathane | | | | |
| 14 | Kitap | Tehlikeli Oyunlar | Edebiyat Akımları | 14 | 30 |
| 15 | Kitap | İnce Memed | Ben Kimim? | 14 | 30 |
| 16 | Teşvik | | | | |
| 17 | Şans | | | | |
| 18 | Kitap | Saatleri Ayarlama Enstitüsü | Türk Edebiyatında İlkler | 14 | 30 |
| 19 | Kitap | Kiralık Konak | Edebiyat Akımları | 16 | 34 |
| 20 | Kitap | Mai ve Siyah | Ben Kimim? | 16 | 34 |
| 21 | Kütüphane | | | | |
| 22 | Kitap | Huzur | Edebi Sanatlar | 16 | 34 |
| 23 | Kitap | Yaban | Eser-Karakter | 16 | 34 |
| 24 | Kader | | | | |
| 25 | Teşvik | | | | |

Karelerin kendi `difficulty` alanı normal akışta soruyu veya ödülü **belirlemez**. İkisini de oyuncunun ustalığı ve gösterilen sorunun zorluğu belirler. Kare zorluğu yalnızca yedek değerdir [K].

## 3. Zar, çift ve hareket

1. İki bağımsız altı yüzlü zar atılır.
2. Oyuncu kare kare ilerler. Kare 0'dan **geçerse +5**, tam **üzerine gelirse +20** Akçe alır. İkisi birlikte verilmez [K].
3. Çift atan oyuncu karesini çözer ve yeniden atar.
4. Art arda ikinci çiftte soru ödülüne 0,5 çarpanı uygulanır (Bölüm 6).
5. Art arda **üçüncü çiftte** zar kadar ilerlenmez. Piyon Kütüphane'ye (21) konur, `turnsToSkip = 2` olur, çift sayacı sıfırlanır ve sıra geçer.
6. Kütüphane'ye çiftle gelmek yeniden atma hakkını iptal eder.
7. "Tekrar zar at" kartı ile çift hakkı birikmez; toplam bir ek atış verilir. Kart çift sayacını sıfırlamaz [K].

`inJail` alanını `true` yapan kod yoktur. "%50 erken çıkış" bu yüzden erişilemeyen koddur ve oyunun kuralı değildir.

## 4. Özel kareler

| Kare | Etki |
|---|---|
| Kütüphane | `turnsToSkip = 2`, çift sayacı 0, sıra geçer |
| İmza Günü | Etkisi yoktur; sıra geçer (çift hakkı korunur) |
| Teşvik | `bonusBilgiler` havuzundan soru |
| Kıraathane | Akçe 5'ten azsa pencere açılmaz ve sıra geçer; yoksa Meşk veya Vazgeç |
| Şans / Kader | Desteden kart |

Cezalı oyuncunun sırası geldiğinde sayaç 1 azalır ve sıra geçer. Atlanan turda yakalama bonusu verilmez.

## 5. Soru seçimi

- Ustalık 0 → kolay, 1 → orta, 2 ve 3 → zor.
- Havuz: kategori ve zorluk eşleşen, bu oyunda sorulmamış sorular. "Soruldu" kaydı soru **metniyle** tutulur; 22 yinelenen kimlik olduğu için kimlikle tutmak davranışı değiştirir.
- Havuz tükenirse sorulmuş soru kaydının **tamamı** (bütün kategoriler) sıfırlanır.
- O zorlukta hiç soru yoksa kategoriden rastgele bir soru gelir. Kategori tamamen boşsa Teşvik +5 Akçe verir, diğer kareler sırayı geçirir.
- Normal sorularda kısa metinler kayırılır: havuz tahmini satır sayısına göre sıralanır, `ceil(n × 0,35)` değeri 2–5 aralığına sıkıştırılır, en kısa satır + 1 sınırını aşmayan adaylardan rastgele biri seçilir. Meşk'te bu kayırma yoktur; seçim düzgün rastgeledir.
- Yanlış cevabın Akçe cezası yoktur.
- **Soru süresi yoktur.** 45 saniyelik sabit tanımlıdır, ancak soru kartı onu hiç kullanmaz [K]. İpucu da yoktur.

> **Taşıma riski R1:** Satır sayısı Flutter'ın `TextPainter` ölçümünden ve o an yüklü yazı tipinden gelir. Yani arayüz ölçümü bir oyun kuralını etkiliyor. Yeni sürümde her sorunun satır sayısı gerçek Crimson Text ile bir kez ölçülüp veri dosyasına yazılmalıdır.

## 6. Ödül formülü

Taban: kolay **3**, orta **5**, zor **8**.

```
lider    = tüm oyuncuların en yüksek Akçesi (cevaptan önce, oyuncunun kendisi dahil)
a        = (lider - akçe >= 15) ? round(taban × 1.2) : taban
b        = (ardışıkÇift >= 2)   ? round(a × 0.5)     : a
geriden  = (lider > 0 && akçe < lider × 0.5) ? clamp(round(b × 0.5), 3, b) : 0
toplam   = b + geriden + terfiÖdülü
```

- `round`, yarımı sıfırdan uzağa yuvarlar (2,5 → 3). GDScript ve C# tarafında bu açıkça test edilmelidir; C# `Math.Round` varsayılanı farklıdır.
- Terfi ödülü çarpanlardan etkilenmez.
- Sıra, cezalı olmayan ve liderden en az 15 Akçe geride bir oyuncuya geçtiğinde o oyuncu **+1** Akçe alır.

> **Hata H1 [D]:** `b = 2` olduğunda (kolay soru, ikinci çift, liderin yarısından az Akçe) `clamp(3, 2)` istisna fırlatır. İnsan oyuncuda soru penceresi açık kalır, ödül verilmez ve sıra ilerlemez; kart ikinci dokunuşu kabul etmediği için oyun kilitlenir. 6 oyunculu, %70 doğrulukla 60 oyunda 13 kez tetiklendi [S].

## 7. Ustalık

| Geçiş | Koşul | Ödül |
|---|---|---:|
| 0 → Çırak | O kategoride 3 kolay doğru | +10 |
| Çırak → Kalfa | 3 orta doğru | +20 |
| Kalfa → Usta | 3 zor doğru | +30 |

Zor soruya doğru cevap %30 olasılıkla `quote_0`–`quote_99` arası bir söz düşürür.

## 8. Yayıncılık

Doğru cevaptan sonra sırasıyla: ödül eklenir, sonra kitap işlenir. Dolayısıyla kazanılan ödül aynı anda yükseltmede harcanabilir.

| Durum | Doğru cevap | Yanlış cevap |
|---|---|---|
| Sahipsiz | Telif, ücretsiz | Etki yok |
| Kendi Telif'i | Akçe yeterse Baskı, bedel düşer | **Bedel yok** |
| Kendi Baskı'sı | Soru zor, ustalık ≥ Kalfa ve Akçe yeterse Cilt | **Bedel yok** |
| Kendi Cilt'i | Yalnızca soru ödülü | Etki yok |
| Rakibin kitabı | Royalty ödenmez | Royalty: Telif 2, Baskı 4, Cilt 6; en fazla eldeki Akçe |

- Yükseltme **otomatiktir**; oyuncuya sorulmaz.
- Bir cevapta en fazla bir basamak ilerlenir.
- Kitaplar el değiştirmez.

> **Taşıma tuzağı R2:** `BookProgressionService` tek başına çağrılırsa yanlış cevapta yükseltme bedelini **keser** ve birim testleri bunu doğrular. Oyun bu yola hiç girmez, çünkü `GameNotifier` yanlış cevapta erken döner. Servis testlerine bakarak taşıma yapan biri kuralı yanlış uygular.

## 9. Kartlar

Her çekiliş 9 karttan düzgün rastgeledir; kart desteye geri döner.

**Şans:** +8, +10, +12, +5, +8, +10 Akçe; iki adet "1 kare ileri"; "tekrar zar at".

**Kader:** iki adet 1 tur ceza; 1 kare geri; 2 kare geri; Akçe'nin %40'ı; %30'u; −4; −6; −8.

- Yüzde kaybı `round(akçe × yüzde / 100)`, üst sınır %40.
- Sabit ceza ödenemezse Akçe 0 olur **ve** +1 tur ceza gelir. Kart metni bu ek cezayı söylemez.
- Hareket kartı varılan karenin etkisini çalıştırır.
- `move`, `jail` ve `globalMoney` etkileri kodludur ama destede yoktur.

> **Hata H2 [D]:** Kartla bir kitap karesine gidince soru doğru kategoriden gelir, cevap ise kart karesine işlenir. Doğru cevap yalnızca Akçe verir; Telif, yükseltme, royalty ve o kategoride ustalık işlemez (ilerleme boş isimli bir kategoriye yazılır). Simülasyonda soruların yaklaşık %4'ü böyleydi [S].

> **Tuhaflık T2 [D]:** Çift atan oyuncu kart cezasını ödeyemezse ceza yazılır, ama oyuncu yine de hemen yeniden atar; ceza sonraki turda uygulanır. Yazıcı ve mürekkep kartlarında ise çift hakkı iptal olur.

## 10. Meşk

- 5 Akçe, baştan ödenir, iade edilmez.
- Seçenekler: beş kitap kategorisi ve Teşvik.
- Doğru cevap yalnızca ustalık ilerletir. Terfi olur ama terfi ödülü verilmez. Telif, royalty, geriden gelme bonusu ve söz yoktur.

> **Tuhaflık T3 [K]:** "Teşvik" Meşk'inin kitabı yoktur. 63 sorunun hepsi zordur; yeni oyuncuda kolay ilerleme sayılır ve her seferinde sorulmuş soru kaydının tamamını sıfırlar.

> **Tuhaflık T4 [D]:** Teşvik karesinde soru `bonusBilgiler` ustalığına göre seçilir, ilerleme `tesvik` anahtarına yazılır. Bu yüzden Teşvik hep aynı **5 kolay sorudan** seçer ve ödülü 3'tür. Tanımlı 10 Akçe'lik Teşvik ödülü kullanılmaz.

## 11. Oyun sonu

- **3 Cilt** kitaba ulaşan ilk oyuncu hemen kazanır.
- Duraklatma menüsündeki "Oyunu Bitir" en çok Akçe'si olanı kazanan ilan eder; eşitlikte sırası sonra gelen kazanır [K].
- Tur veya süre sınırı yoktur.

## 12. Bot

"Bot" bir rakip değildir. Tek düğmeyle **bütün oyuncuları** otomatik oynatır.

- Doğru cevap olasılığı %50'dir.
- Kıraathane'yi her zaman geçer.
- Çift attıktan sonra sonraki atışı planlayan kod yoktur; bot ancak 4 saniyelik kurtarma zamanlayıcısıyla devam eder [D].

Yeni sürüm aynı kararları korumalı, kurtarma zamanlayıcısını taşımamalıdır.

## 13. Onayınızı bekleyen kararlar

Öneri sütunu yalnızca öneridir. Onay gelene kadar varsayılan **mevcut davranışı korumaktır**. H1'in kilitlenmesi korunamaz, onun için bir sonuç seçilmelidir.

| No | Konu | Önerim |
|---|---|---|
| K1 | H1: `clamp` kilitlenmesi | Düzelt; geriden bonusu `b` olsun (toplam 4) |
| K2 | H2: kartla varılan kitap | Düzelt; cevap varılan kareye işlensin |
| K3 | T4: Teşvik ilerlemesi ve 5 soruluk havuz | Düzelt; ilerleme `bonusBilgiler`'e yazılsın |
| K4 | T1: eşitliği kazananın birinciliği kaybetmesi | Düzelt; eşitlik yalnızca eşitler arasında çözülsün |
| K5 | T2: ödenemeyen ceza ve çift | Koru |
| K6 | T3: Teşvik Meşk'i | Koru; arayüzde yararı açıkça yazılsın |
| K7 | Söz dükkânı erişilemez; düşen söz kimlikleri (`quote_7`) koleksiyondakilerle (`quote_007`) hiç eşleşmez | İlk sürümde dükkânı ekleme; düşen sözü gerçek kimliğe bağla |
| K8 | Soru süresi ve ipucu | Ekleme; bugünkü oyunda yok |
| K9 | Oyun süresi (ana rapor, Bölüm 1.3) | Ayrı bir "kısa oyun" kipi olarak değerlendir; ana kural değişmesin |
| K10 | İçerik: aynı metinli `bon_026` ve `tes_035` farklı cevap veriyor | Bir edebiyat uzmanı doğrulasın; ben cevap değiştirmedim |
| K11 | Kart metinleri: "+10 motivasyon" kartı 8 veriyor; "bağışıklık" kartı yalnızca +5 veriyor | Değerleri koru, metni düzelt |

## 14. Belge, kod ve test çelişkileri

| Konu | Belge | Kod |
|---|---|---|
| Kazanma | README: Usta olan ilk oyuncu. GDD: 20 alıntı + 3 Usta | 3 Cilt |
| Oyuncu sayısı | GDD: 2–4 | 2–6 |
| Tahta | GDD köşeleri 0/6/13/19 | 0/8/13/21 |
| Kıraathane | README: söz dükkânı | Yalnızca Meşk |
| Kütüphane | GDD: %50 erken çıkış, 5 Akçe'ye çıkış | İkisi de yok |
| Teşvik | GDD: +10 | Kolay soru ödülü, 3 |
| Günlük seri | GDD: Akçe ödülü | Oyuna etkisi yok |
| Kart ortalaması | GDD: ±8 | Şans kartlarının doğrudan Akçe ortalaması +5,9; sabit Kader cezalarınınki −2 |
| Süre | GDD: 15–25 dk | Ana rapor, Bölüm 1.3 |
| Soru süresi, dükkân | FABLE şartnamesi: var | Yok veya erişilemez |

`docs/FABLE_REBUILD_SPEC.md` büyük ölçüde doğrudur, ama bu satırlar yüzünden tek başına kaynak alınmamalıdır.
