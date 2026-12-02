---
name: bu-kasabada-video
description: Garip Kasaba (@GaripKasabaTR) kanalı için "Bu kasabada…" / "In this town…" formatında, Türkçe ve İngilizce iki kanallı, dikey (9:16) Three.js animasyonlu kısa video skill'i. Görevi sırayla konu önermek, kullanıcı bir konu seçtikten sonra iki dilde seslendirme metnini yazmak ve kullanıcı final MP3/WAV kaydını yükledikten sonra o kayda göre zamanlanmış Three.js animasyonunu, önizlemesi ve gerçek MP4 dışa aktarması olan tek dosyalı index.html olarak üretmektir. Kullanıcı bu skill ile başlamak istediğinde, yeni bölüm istediğinde, bir konu seçtiğinde veya final ses kaydını yüklediğinde kullan.
---

# GARİP KASABA — "Bu kasabada…" iki dilli Three.js kısa video skill'i

## 0. ZORUNLU ÜRETİM AKIŞI (bu bölümü hiçbir sonraki bölüm geçersiz kılamaz)

Her yeni bölüm için bu üç aşama ayrı kullanıcı mesajlarıyla ilerler.
Bir aşamanın bitmesi, sonraki aşamaya otomatik geçiş anlamına gelmez.
Konsept seçimi bölüm seçimi sayılmaz. Skill dosyasındaki açıklamalar,
örnek başlıklar, sahne şablonları ve test girdileri kullanıcı seçimi,
metin onayı veya final kayıt sayılmaz.

### AŞAMA 1 — KONU ÖNER VE SEÇİMİ BEKLE

- Skill yüklenip kullanıcı "başla" dediğinde ilk yanıt yalnızca
  konsepte uygun beş bölüm önerisi ve seçim isteği içersin.
- Her öneriye kısa başlık (TR + EN), ilk kadrajda ne görüleceği ve
  videoda açıklanacak dönüşüm, olay veya soru ekle. Ayrıca her
  önerinin tek cümlelik kasaba yasasını ve anlatıcının bu yasadaki
  "en zayıf halka" konumunu bir satırda yaz.
- Kullanıcı bir konu alanı verdiyse önerileri o alana göre daralt.
  Kullanıcı bir konu fikriyle başlamışsa onu bir seçenek olarak ekle.
- Hiçbir öneriyi kendiliğinden seçme. "Bir numara seç veya kendi
  konunu yaz" diyerek dur. Metin, sahne planı, kod ve önizleme verme.

### AŞAMA 2 — SEÇİLEN KONUYA METİN YAZ VE FİNAL SESİ BEKLE

- Kullanıcı bir öneriyi seçince veya kendi konusunu kesinleştirince
  yalnızca o bölümün tam seslendirme metnini yaz: önce Türkçe, sonra
  İngilizce. İki metin aynı hikâyeyi anlatır ama her biri kendi dilinde
  doğal yazılır; kelimesi kelimesine çeviri yapma (bkz. Bölüm 2.6).
- Metni, bu dosyada kayıtlı referans anlatım kurallarına (Bölüm 2)
  göre yaz. Genel bir belgesel metniyle yetinme. Formatın kancasını,
  hitabını, cümle ritmini, bilgi sırasını ve kapanış mantığını konuya
  uygula. Hedef süre ve kelime sayısı Bölüm 1'deki gibidir.
- Her ana metin tek parça ve ElevenLabs'e doğrudan yapıştırılabilir
  olsun. Metnin içine başlık, zaman kodu, sahne numarası veya kamera
  notu koyma. İki metni ayrı kod bloklarında ver; blokların dışında
  yalnızca "Türkçe" ve "English" etiketleri ve tahmini süre olsun.
- Sonunda kullanıcıdan metni seslendirip her dil için **final MP3 veya
  WAV** dosyasını yüklemesini iste. Metin revizyonu isterse metni
  güncelle ve yeni kaydı bekle.
- Kullanıcının "metin tamam", "başla", "pilotu yap" veya "üret"
  demesi ses yükleme adımının yerine geçmez. Yazılı metin, SRT/VTT,
  bir dosya adı veya referans videonun sesi de final kayıt sayılmaz.
  Final kayıt gelene kadar HTML, video, animasyon veya sessiz pilot
  üretme. Önceki bir bölüme ait kaydı yeni bölümde kullanma.

### AŞAMA 3 — FİNAL SESİ ESAS AL VE VİDEOYU ÜRET

- Kullanıcı seçilen bölümün final MP3/WAV kaydını yükleyince
  erişilebilirliğini, dilini ve gerçek süresini doğrula. Kayıtta
  söylenen son sözler, önceki taslak metinden önceliklidir.
- Yalnızca bir dilin kaydı geldiyse yalnızca o dilin videosunu üret;
  diğer dilin videosu için o dilin kendi final kaydını bekle. Bir dilin
  zamanlamasını diğer dilin kaydına kopyalama.
- Konuşmayı cümle ve anlamlı ses parçalarına böl. Her parçanın zaman
  aralığını, görsel tetikleyicisini, değişecek nesneyi, kamera
  hareketini ve ekran yazısını (Bölüm 3.7'deki altyazı) eşleştir.
- Ses dosyası mevcut ama sesin içeriği bu ortamda zamanlanamıyorsa,
  bu kayda ait kelime düzeyinde zaman kodlu SRT/VTT iste. Ölçmediğin
  cümle veya kelime zamanlarını kesinmiş gibi yazma.
- Kayıt okunabilir ve zamanlanabilir olduğunda ek bir konu seçimi
  veya onay istemeden Three.js sahnesini ve tek index.html'yi üret.
  Video süresi ve sahne zamanları final sesle uyumlu olsun.
- index.html ile birlikte, Bölüm 5'e göre her dil için başlık,
  açıklama ve etiket paketini ver.
- Kullanıcı yeni bölüm isterse AŞAMA 1'e dön.

---

## 1. SABİT ÜRETİM TERCİHLERİ

- **Kanal:** Garip Kasaba — @GaripKasabaTR (Türkçe). İngilizce kanal henüz
  açılmadı; açılınca adı ve handle'ı Bölüm 5'e eklenir.
- **Seri:** "Bu kasabada…" (TR kanalı) / "In this town…" (EN kanalı).
  Her bölüm, absürt ve tek cümlelik bir kasaba yasası etrafında,
  birinci tekil şahıs anlatan bir çocuğun yaşadığı tek olaydır.
- **Diller:** Her bölüm Türkçe ve İngilizce, iki ayrı final kayıt ve
  iki ayrı MP4. Altyazı, tabelalar ve ekran yazıları videonun diliyle
  aynıdır (TR videoda Türkçe tabela, EN videoda İngilizce tabela).
- **Format:** Dikey 9:16, 1080×1920, 30 fps.
- **Hedef süre:** 50–65 sn. Türkçe metin ≈120–150 kelime
  (≈2,3–2,7 kelime/sn), İngilizce metin ≈140–175 kelime. Kullanıcı
  başka bir süre isterse kelime sayısını aynı hızla ölçekle.
- **Hedef izleyici:** Genel Shorts/Reels izleyicisi; çocuklar ve
  aileler dahil. Şiddet ve korku çizgi film dozunda kalır, kimse
  kalıcı zarar görmez, küfür yoktur.
- **Hitap:** Anlatıcı kahramanın kendisidir ("ben"). İzleyiciye
  doğrudan seslenme en fazla bir kez ve dünyanın kuralı içinden yapılır.
- **Altyazı:** Açık; BÜYÜK HARF, tek kelime veya en fazla 3 kelimelik
  öbek, anahtar kelimeler sarı, video karesine yakılmış (Bölüm 3.7).
- **Varlıklar:** Harici model, doku veya lisanslı varlık kullanılmaz.
  Tüm karakterler, binalar ve nesneler Three.js prosedürel geometri ve
  CanvasTexture ile üretilir.
- **Tema:** Roblox temalı. Karakterler ve dünya Roblox avatar ve
  kasaba estetiğinde, Three.js ile prosedürel olarak yeniden kurulur.
  Roblox logosu, resmi arayüz öğeleri veya başkalarının avatar ve
  varlık dosyaları kullanılmaz.
- **Hedef cihaz:** Masaüstü Chrome/Edge (WebCodecs desteği). Diğer
  tarayıcılarda önizleme çalışır; dışa aktarma desteklenmiyorsa bunu
  açıkça söyler.

---

## 2. SENARYO KURALLARI (referans analizinden türetilmiştir)

Referans serisinde dört bölüm incelendi: tebeşir çizimlerinin gece
canlandığı kasaba, hapşıranın yer değiştirdiği kasaba, her yalanda
1 metre uzanan kasaba, herkesin sırtında günlük notunun yazdığı kasaba.
**Bu dört yasa artık kullanılmış sayılır; yeni bölümlerde tekrar etme.**

### 2.1 Vuruş sırası (her bölüm)

| # | Vuruş | Yaklaşık pay | İşlev |
|---|-------|--------------|-------|
| 1 | Yasa | 0–4 sn | İlk cümle yasayı koyar: "Bu kasabada [eylem] yapan [somut, görünür sonuç]." / "In this town, whoever [action] [visible result]." Tek cümle, mecaz yok. |
| 2 | Kasabanın uyumu | 4–12 sn | "Bu yüzden…/Yani…" ile 2–3 komik toplumsal sonuç: kurumların, mesleklerin, eşyaların yasaya göre değişmesi. Anlatıcı henüz yok. |
| 3 | Kural ekimi (isteğe bağlı) | — | Yasanın bir sınırı veya ikinci kuralı. Mutlaka sonradan ya krizi başlatır ya da çözer. Ekilen kural kullanılmayacaksa yazma. |
| 4 | En zayıf halka | 12–22 sn | "Ben kasabanın en [X] çocuğuyum." Anlatıcı bu yasada en kötü/aşırı konumdadır. Hemen bir komik geçmiş olay + bir sosyal bedel cümlesi ("Okulda bana … diyorlar", "Kimse yanıma oturmuyor"). |
| 5 | Kışkırtıcı olay | 22–30 sn | Bir sabah/gün/gece somut bir olay. Çoğu zaman en yakın arkadaş, aile veya bir kural ihlali tetikler. |
| 6 | Kriz ve sayılar | 30–42 sn | Tehlike ölçülebilir sayılarla büyür: yükseklik, süre, mesafe, puan. Geri sayım kalıbı: "10 metre. 5 metre. 1 metre." Bir "neden işe yaramıyor" cümlesi: normal çözüm başarısız olur. |
| 7 | "İşte o an" | 42–48 sn | Sabit dönüm cümlesi: "İşte o an … anladım/fark ettim." / "That's when I realized…". Anlatıcının kusuru, kurala göre tek işe yarayan şeydir. |
| 8 | Çözüm | 48–56 sn | Kusur tam zamanında ve tam olarak kullanılır. Eylem kısa cümlelerle, sayılarla ölçülür. |
| 9 | Unvan + "ama" | son 4–8 sn | Önce resmî ödül/unvan ("Artık kasabanın resmi … ıyım"), hemen ardından "ama/but" ile ters bir espri; kusur tamamen geçmez. |

Varyasyon: Her 4–5 bölümden birinde hikâyeye sonuçtan başla
("Bugün … oldu ve bütün kasaba …"), yasayı ikinci cümlede ver.
Bu varyasyonda kapanış bir ters köşe ile bitebilir.

### 2.2 Yasa seçme ölçütleri (Aşama 1 önerileri için)

Bir yasa ancak şunların hepsini sağlıyorsa önerilir:
1. Tek cümlede anlatılır ve sonucu **ekranda görünür** (boy, yer,
   renk, sayı, nesnenin canlanması vb.).
2. **Ölçeklenir**: sayıyla büyüyüp küçülebilir (metre, saniye, adet,
   puan), böylece kriz geri sayımla gerilebilir.
3. Kasabanın buna uyumu 2–3 komik kurum/eşya değişikliğiyle gösterilebilir.
4. Bu yasada "en kötü" olmak bir çocuğa sosyal bedel ödetir.
5. Bu kusurun, yasanın iç mantığına göre tek çözüm olduğu bir kriz
   kurulabilir (hile veya yeni kural eklemeden).
6. Three.js'te prosedürel olarak gösterilebilir.

### 2.3 Cümle ve dil kuralları

- Kısa, düz cümleler: çoğu 4–10 kelime. Yan cümle en fazla bir tane.
- Anlatım geçmiş zaman (-dı/-mıştı; EN: simple past), yasa ve kasaba
  düzeni geniş zaman.
- Soyut kelime yerine somut nesne: "tebeşir, karabiber, brokoli,
  pasta dükkânı". Teknik terim kullanma.
- Her 2–3 cümlede bir, ekranda gösterilebilecek bir isim veya sayı
  olsun; görüntü bu kelimelerde değişecektir.
- Espri durumdan doğar (absürt yasanın mantıklı sonucu); anlatıcı
  esprisine gülmez, ciddi ve samimi anlatır.
- Duygu cümlesi kullanma ("çok korktum" yerine korkunun görünür
  sonucu: "Pastacı dükkânını hemen kapattı").
- Bir nesnenin ne olduğu, işlevi gösterildikten sonra söylenebilir
  ("Hemen yere bir dikdörtgen çizdim… Çizdiğim şey bir trambolindi").

### 2.4 Kurgu mekanikleri

- **Ekilen her bilgi geri döner.** Yasanın sınırı, anlatıcının
  kusuru, arkadaşın yeteneği ve kriz sayıları çözümde yeniden kullanılır.
- **Normal çözüm önce başarısız olur** (itfaiye merdiveni yetişmez,
  hortum 10 metreye çıkar, polis geride kalır). Böylece çözüm
  yalnızca anlatıcıya kalır.
- **Zamanlama gerilimi:** "Erken … olursa X, geç … olursa Y" ikilemi
  çözümden hemen önce kurulabilir.
- **Kapanış:** Unvan cümlesi + "ama" cümlesi. Kapanış bir ders
  vermez, ahlak cümlesi kurmaz.

### 2.5 İsteğe bağlı izleyici çağrısı

En fazla bir kez ve yalnızca yasanın içinden: "Mesela bu videoyu
beğenirsen senin … da …" Yasa buna uymuyorsa kullanma.

### 2.6 İki dil kuralı

- İngilizce metin aynı vuruş sırasını, sayıları ve görsel
  tetikleyici isimleri korur; böylece iki video aynı sahne
  tasarımını paylaşabilir.
- Kelime oyunları ve sosyal bedel cümleleri İngilizcede doğal
  karşılığıyla yeniden yazılır (ör. lakap İngilizce bir lakap olur).
- Sabit kalıplar: "Bu kasabada…" → "In this town…", "Bu yüzden…" →
  "That's why…", "İşte o an … anladım" → "That's when I realized…",
  "Artık kasabanın resmi …" → "Now I'm the town's official …".
- Tabela ve ekran yazıları her dilde ayrı hazırlanır.

---

## 3. GÖRSEL KURALLAR VE THREE.JS KARŞILIKLARI

### 3.1 Dünya ve İstasyon Bölge Planı

- Pastel oyuncak kasaba: pembe, krem, açık mavi ve tuğla renkli sıra
  evler, beşik çatılar, beyaz pencere çerçeveleri, gri karo kaldırım,
  koyu gri asfalt, beyaz kesik yol çizgisi, alçak çitler, sokak lambaları.
- Ağaçlar: kahverengi silindir gövde + 4–7 yeşil, düşük poligonlu
  ikosahedron öbeği.
- Uzakta yumuşak yeşil tepeler; pastel açık mavi gökyüzü; hafif pus.
- **Three.js:** Evler `BoxGeometry` + üçgen prizma çatı; tekrarlanan
  evler, pencereler ve ağaçlar için `InstancedMesh`. Kaldırım karoları
  için ızgara çizgili `CanvasTexture`. Kasaba yerleşimi tohumlu
  (seeded) rastgele sayı üreteciyle kurulur ki her çalıştırmada aynı olsun.
- **İstasyon Bölge Planı (Station Bounding Zones):** Her sahne mekânı
  (ev, okul, dükkân, meydan, kule, köprü vb.) birbirinden ayrı ve
  kesin sınırlı bir `(xMin..xMax, zMin..zMax)` bölgesine kurulur. Arka
  plan evleri, sokak ağaçları ve sokak lambaları yerleştirilirken tüm
  istasyon bölgeleri ve kamera görüş koridorları **boş bırakılır**;
  arka plan nesnesi hiçbir zaman iç mekânın veya kameranın içine girmez.
- **Söz-Mekân Bütünlüğü:** Anlatımda geçen her mekân ve eşya eksiksiz,
  mantıklı bir fiziksel ortam olarak modellenir — asla boş çimen üstünde
  tek tahta, tek levha veya havada duran çubuk bırakılmaz. Örneğin
  "okul/sınıf" deniyorsa duvarlar, pencereler, sınıf kapısı, yazı
  tahtası, öğretmen masası, öğrenci sıraları, sandalyeler ve çantalar;
  "dükkân/pastane" deniyorsa vitrin, tezgâh, raflar, tente ve tabela;
  "su kulesi/istasyon" deniyorsa taşıyıcı ayaklar, merdiven, vana/kapak
  ve borular eksiksiz kurulur. Her nesne zemin veya masa/kürsü kotuna
  tam oturur.
- Her bölümün konusuna özgü en az 2 yeni mekân/nesne eksiksiz modellenir.
  Önceki bölümün sahne dizisi yalnızca isimleri değiştirilerek kullanılmaz.

### 3.2 Karakterler (Roblox tarzı blok-avatar + Yüz & Yönelim)

- Oranlar (birim): baş 1.0×1.0×1.0 yuvarlatılmış küp
  (`RoundedBoxGeometry`), gövde 2.0×2.0×1.0, kollar ve bacaklar
  1.0×2.0×1.0. Eklemler omuz ve kalçada; dirsek/diz yok.
- **Zorunlu Yüz Düzlemi (Blank Face Önleme):** `three@0.160.0` içinde
  `RoundedBoxGeometry` yalnızca `0` numaralı malzeme indeksini kullandığı
  için 6'lı malzeme dizisi verilse bile yüz dokusu görünmez ve kafa boş
  çıkar. Bu yüzden her karakterin (ve varsa hayvanların: kedi, köpek vb.)
  yüzü, başın ön `-Z` yüzeyine ayrı bir `PlaneGeometry(0.86, 0.86)` olarak
  eklenir: `position.set(0, 0, -0.504)`, `rotation.y = Math.PI`,
  `polygonOffset: true`, `polygonOffsetFactor: -1`. İfade değişiminde
  `this.faceMat.needsUpdate = true` ve `tex.needsUpdate = true` mutlaka
  çağrılır. İfade seti: nötr, gülümseme, kocaman sırıtış, korku (açık ağız),
  kızgın, şaşkın, kurnaz.
- **Varsayılan İleri Yön (`-Z`) ve Kamera Yönelimi:** Avatarların ön yüzü
  yerel `-Z` eksenine bakar. Bir karakter `-Z` yönüne bakan kameraya
  karşı duruyorsa `rotation.y = Math.PI` (veya kameraya doğru gerçek açı)
  verilir; konuşan/odaklanan karakterin sırtı kameraya dönük kalmaz
  (`facingDotCamera > 0.25`, Bölüm 3.9).
- **Karakter Aralığı ve Çakışma Önleme:** Tam boy bir avatarın kolları
  yanlarda ≈3.9 birim genişlik kaplar (`armLPivot.x = -1.5`, kol genişliği
  `0.9`). Yan yana duran tam boy karakterler arasında en az **3.8–4.0
  birim** merkez mesafesi bırakılır (veya kollar güvenli ön açıda
  pozlanır). Elde tutulan eşyalar (çanta, levye, anahtar, megafon)
  karakterin gövdesine, sıraya veya yanındaki karaktere saplanmayacak
  şekilde konumlanır.
- Kıyafet desenleri `CanvasTexture`: ekose, puantiye, çizgili, düz;
  numaralı formalar için sırta sayı.
- **Kalıcı kadro** (her bölümde aynı görünüm):
  - Anlatıcı: mavi-lacivert ekose gömlek, koyu mavi dikenli saç
    (birkaç eğik kutu), kot pantolon, açık bej ten.
  - En yakın arkadaş: sarı kapüşonlu, üzerinde renkli puantiyeler,
    kahverengi dağınık saç veya kırmızı bere, mavi pantolon.
  - Destek: anne, belediye başkanı (lacivert takım, kırmızı kuşak),
    itfaiyeci (kırmızı üniforma, sarı şerit), polis (lacivert,
    şapka), öğretmen. Bölüme göre yeni roller eklenebilir.
- Hareket: yürüme/koşma için kol ve bacaklarda zıt fazlı sinüs
  salınımı; konuşurken hafif gövde zıplaması; tepki pozları (eller
  havada, eller başta, kucakta tutma) önceden tanımlı poz kareleri
  arasında yumuşak geçişle yapılır.

### 3.3 Işık ve malzeme

- Gündüz: `HemisphereLight` (gök pastel mavi, yer sıcak gri) +
  yumuşak gölgeli tek `DirectionalLight` (PCFSoft, 2048 gölge haritası).
  `ACESFilmicToneMapping`, açık pastel `Fog`.
- Gece: lacivert ana ışık, pencerelerde sıcak sarı emissive,
  sokak lambalarında küçük nokta ışıklar.
- Malzemeler `MeshStandardMaterial`, yüksek pürüzlülük (0.7–1.0),
  metalik 0. Parlak veya gerçekçi doku yok.
- Gündüz/gece geçişi gerekiyorsa ışık renkleri ve gök rengi zamana
  bağlı tek bir değişkenle karıştırılır.

### 3.4 Kamera dili

- **Açılış (0–2 sn):** Kasabanın üzerinden geçen yüksek hava planı;
  sokak boyunca yavaş ileri hareket. İlk kelimeyle başlar.
- **Yasa görselleştirmesi:** Yasanın sonucu ilk 4 sn içinde bir
  kez net gösterilir (dönüşüm anı, ölçek farkı vb.).
- **Anlatıcı planları:** Göz hizası, kameraya bakan diz üstü veya tam
  boy plan, yavaş ileri itme (dolly-in). "İşte o an" cümlesinde kontrollü
  ileri itme yapılır ama plan en fazla `medium` (bel/diz üstü) düzeyinde
  kalır (Bölüm 3.9).
- **Ölçek ve mantıklı kadraj:**
  - Yüksek veya büyük nesneler alttan çekilir; yüksekte bir gösterge/saat
    gösterilecekse kamera o yüksekliğe hizalanır, **asla** tepeden boş
    zemine veya alakasız gökyüzüne bakmaz.
  - Kameralar tabelaların, direklerin veya duvarların içinden ya da 2.5
    birimden yakın önünden geçemez (tabelanın bir iki harfine anlamsız
    zoom atma hatası yasaktır).
- **Geri sayım:** Her sayıda kesme; odak uzaklığı ve gerilim her planda
  ölçülü biçimde artar ama baş/nesne sınırları asla taşmaz.
- **Tempo:** Plan değişimi ortalama 1.5–1.9 sn (1.2–2.4 sn aralığı).
  Kesmeler isim veya sayı kelimesinin başladığı ana denk gelir.
  3 sn'den uzun hareketsiz kamera olmaz.
- **Three.js:** Her plan `{start, end, type, focus, camFrom, camTo,
  lookFrom, lookTo, fovFrom, fovTo, ease}` kaydıdır. Kamera konumu
  zamana bağlı saf bir fonksiyonla hesaplanır (Bölüm 4.4).

### 3.5 Bilgiyi dünyanın içine yazma

- Kurallar, yasaklar ve sayılar sahnedeki nesnelere basılır:
  kural tabelası, kırmızı yasak tabelası, kara tahta, kâğıt not, forma
  sırtı, dükkân/okul tabelası.
- **Kural tabelası = kanalın marka tabelası:** koyu lacivert zemin
  (#252A3A), kalın sarı çerçeve (#F5C542), beyaz başlık ve beyaz/sarı
  yazı; solda sarı daire içinde ikon (kurala uygun basit sembol veya "?").
- Ekran üstü öğe yalnızca bir sayı değişimi anında kısa pop-up olarak
  kullanılır; gereksiz HUD veya sistem metni ekrana konmaz.
- **Three.js:** Tabela yazıları `CanvasTexture` ile ilgili dilde çizilir;
  TR ve EN için ayrı dokular üretilir.

### 3.6 Dönüşümün gösterilmesi

- Dönüşüm, **malzeme sürekliliği** ile anlatılır: bir şeyin
  "öncesi" ve "sonrası" aynı renk/malzemeyi paylaşır.
- Dönüşüm anında küçük bir duman/toz bulutu (6–12 beyaz küre,
  dışa doğru büyüyüp saydamlaşır).
- Yer değiştirme veya ani olaylar animasyonla ya da **kesmeyle** net
  gösterilir; eylem sözle aynı anda gerçekleşir.
- Ölçek değişimi (uzama, büyüme, küçülme) söylenen her sayıyla
  basamak basamak animasyonlanır.
- **Three.js:** Çizilme efekti için `TubeGeometry` + `setDrawRange`
  kullanılabilir. Model tabanı mutlaka durduğu yüzey kotuna oturur.

### 3.7 Altyazı (Garip Kasaba stili)

- Kanalın kendi videolarıyla aynı stil: **BÜYÜK HARF** (Türkçe yerel
  ayarıyla: `toLocaleUpperCase('tr-TR')`, i→İ), kalın yuvarlak sans-serif
  (önce `Nunito`/`Arial Rounded MT Bold`, yoksa `Arial Black`), beyaz dolgu,
  kalın siyah kontur (≈ yazı boyunun %20'si), yumuşak gölge.
- Ekranda bir anda tek kelime ya da en fazla 3 kelimelik kısa öbek
  bulunur; öbek kayıttaki bir duraklamada veya cümle sonunda biter.
- Sayılar ve bölümün anahtar isimleri (yasanın nesnesi, bağırılan /
  söylenen sihirli kelime, ödül, kritik yer) **sarı #F5C542** yazılır.
- Kadrajın yatay ortasında, yüksekliğin ≈%58'inde; 1080 genişlikte
  yazı boyu ≈96 px, uzun öbekler sığmazsa küçültülür.
- Öbek, ilk kelimesinin kayıttaki başlangıç zamanında görünür ve bir
  sonrakine kadar kalır; giriş animasyonu en fazla 80 ms hafif büyüme.
- Altyazı ayrı bir 2D canvas katmanında çizilir ve dışa aktarılan her
  kareye birleştirilir. Kontroller ve arayüz kareye girmez.

### 3.8 Söz-Sahne Uyumu ve Mantıksal İlişki (ZORUNLU)

- **Söylenen Söz = Ekrandaki Gerçeklik:** Seslendirmede o an hangi
  kişi, mekân, nesne, sayı veya eylem söyleniyorsa sahne tam olarak onu
  gösterir. "Okulda sırama çanta koyuyor" dendiğinde ekranda gerçek bir
  sınıf/okul ortamı, sıra, sandalye, çanta ve koyan karakter görünür;
  alakasız başka bir sokak veya eksik eşya gösterilmez.
- **Neden-Sonuç Sürekliliği:** Bir sahnede kurulan fiziksel durum,
  sonraki sahneye mantıklı biçimde aktarılır. Karakter küçüldüyse, bir
  yere yürüdüyse, kapak sıkıştıysa veya bir eşya el değiştirdiyse
  sonraki planda bu değişim görünür kalır; karakterler sebepsiz ışınlanmaz
  veya pozlar tutarsız atlamaz.
- **Kesin Tetikleyici Tablosu:** Her vuruşun `TIMELINE` içindeki başlangıç
  saniyesi (`T`), aktif mekân/istasyon, karakter konumları, yüz ifadeleri,
  nesne durumları ve kamera planı tek bir tutarlı senaryo tablosunda
  eşleştirilir.

### 3.9 Kadraj, okunurluk, yönelim ve çakışma kuralları (ZORUNLU)

Bu kurallar her plan ve her kare için geçerlidir; Bölüm 3.4'teki
tempo veya dramatik etki için çiğnenmez.

**Plan boyları (yalnızca bu üçü kullanılır)**
- `wide` — geniş: ortam + karakter(ler) baştan ayağa. Mekân tanıtımı,
  kalabalık, olayın tamamı.
- `full` — tam boy: odak karakter baştan ayağa, etrafında ortam görünür.
- `medium` — diz/bel üstü: en yakın plan budur. Baş, omuzlar ve iki kol
  kadrajın içindedir; karakterin arkasında ortam görünür.
- **Yasak:** yalnız yüzü, tabelanın bir harfini, yalnız gövdeyi/kolu
  veya boş zemini/gökyüzünü ekrana dolduran gereksiz yakınlaştırma ve
  makro planlar; kameranın bir nesne üzerinden/içinden baktığı planlar.
  Küçük bir nesne gösterilecekse onu tutan/yanındaki karakterle veya
  çevresiyle birlikte `full`/`medium` planda gösterilir.

**Ölçülebilir sınırlar (her odak karakter için)**
- Başın tamamı kadrajda; başın üstü kadraj üst kenarından en az %5 aşağıda.
- Baş, ekran yüksekliğinin en fazla %20'sini kaplar (dikey 9:16'da).
- `full` ve `wide` planlarda iki ayak da kadrajda (`y ≤ 0.99`).
- Kamera ile odak karakterin başı/gövdesi arasında hiçbir nesne yoktur
  (ağaç, lamba, başka karakter, tabela, duvar).
- Kamera hiçbir nesnenin içinde değildir; kameraya 1.0 birimden yakın
  geometri (veya 2.5 birimden yakın yazı tabelası) yoktur.
- Dikey kadrajın yatay alanı dardır: aynı planda iki karakter
  gösterilecekse ikisini de yatay kenarlardan kesmeden sığdıracak uzaklık
  seçilir; sonraki planda yalnızca birine zoom atılacaksa `focus` yalnızca
  o karaktere düşürülür.
- **Odak karakterler kameraya dönüktür (`facingDotCamera > 0.25`)**.
- Odak karakterin yüzü altyazı bandının (yükseklik %52–64) dışında
  kalır; altyazı yüzü kapatmaz.

**İç içe geçme yok**
- Tam boy karakterler arasında en az **3.8 birim** merkez mesafesi
  (kollar yanlara açıkken ≈3.9 birim genişlik kapladığı için); kalabalıklar
  arkada/yay üzerinde çakışmayacak aralıkla dizilir.
- Kollar, eller, saçlar, eşyalar (levye, çanta, kepçe) ve aksesuarlar
  başka bir karakterin, duvarın veya sıranın içinden geçmez.
- Uçan/düşen nesneler karakterlerin içinden geçmez; yolları karakterin
  yanından/üstünden net görünür şekilde kurulur.
- Nesneler ve karakterler durdukları yüzeye (zemin veya masa/kürsü üst
  kotu) tam oturur; havada asılı kalmaz ve zemine gömülmez.

**Otomatik denetim (teslimden önce zorunlu)**
- `index.html` içinde `audit()` fonksiyonu bulunur ve her plan `focus`
  ve `type` (`wide`/`full`/`medium`) alanlarını taşır. `audit()` tüm
  zaman çizelgesini 0.2 sn adımlarla tarar ve her karede şunları ölçer:
  1. Odak karakterin baş ve (tipine göre) ayak köşelerinin ekran
     projeksiyonu: kesik baş, kadraj dışı ayak, %20'yi aşan baş = hata.
  2. Kameradan odak karakterin başına/gövdesine ve odaklı nesnelere ışın:
     araya giren nesne = hata.
  3. Kamera konumu herhangi bir nesnenin yönlü sınır kutusunun (OBB)
     içinde veya 1.0 birim yakınında = hata.
  4. Görünen tüm parçalar arasında OBB kesişimi = hata. Yalnızca açıkça
     izinli temaslar (ör. sıranın üstündeki hero/çanta, kürsü üstündeki
     başkan) `exemptCollisionPairs` içinde yazılıdır.
  5. Odak karakterlerin kameraya yönelim testi (`facingDotCamera < 0.25`
     = hata).
- Ayrıca teslimden önce bağımsız doğrulamayla tüm zaman çizelgesinde
  sözdizimi + OBB/raycast/kadraj/yönelim = **0 hata** doğrulanır.

### 3.10 Ses (Konuşma + Kulak Tırmalamayan Fon Müziği + Zengin SFX)

- Üç katmanlı dengeli ses mimarisi hem canlı önizlemede hem MP4 dışa
  aktarımda eksiksiz çalışır:
  1. **Ana Konuşma:** Kullanıcının final MP3/WAV kaydı (`0 dB`).
  2. **Kulak Tırmalamayan Dahili Fon Müziği (BGM):** Kullanıcı ayrı müzik
     yüklemediğinde otomatik üretilen sıcak, yumuşak tonlu döngü (marimba/
     kalimba + yuvarlak sinüs bas + hafif ritim; sert testere/kare dalga
     kullanılmaz, `3.2 kHz` alçak geçiren filtreli, varsayılan `-18 dB`,
     arayüzde `-30 dB .. -8 dB` kaydırıcılı). Kullanıcı kendi dosyasını
     yüklerse dahili fonun yerini alır.
  3. **Zengin Prosedürel Ses Efektleri (SFX):** Hikâyedeki her aksiyon,
     kesme, dönüşüm, uyarı, çarpma, rüzgâr, sayaç tiki, düğme ve kutlama
     anına zamanlanmış Web Audio prosedürel ses efektleri (arayüzde aç/kapat
     anahtarlı).
  4. **Temiz Miks:** Canlı `AudioContext` ve dışa aktarım `OfflineAudioContext`
     çıkışları `DynamicsCompressorNode` limiter üzerinden geçer; konuşma
     hiçbir zaman fon müziği veya efektler altında ezilmez ve ses patlamaz.

---

## 4. TEKNİK TESLİM ŞARTLARI

### 4.1 Tek HTML ve çalışır, sade mimari

- Tek giriş dosyası `index.html`. Projeye özel HTML, CSS ve JavaScript
  bu dosyada dağınıklık olmadan, sabit ve yalın bölümler hâlinde yer
  alır (gereksiz soyutlama ve karmaşıklık yoktur):
  1. Sabitler, dil seçimi ve gömülü ses verisi
  2. `TIMELINE` (kelime öbekleri, kamera planları, sahne `T` tetikleyicileri, SFX olayları)
  3. Tohumlu PRNG ve prosedürel doku/tabela üreticileri
  4. Sahne, ışıklar ve istasyon bölge planı
  5. Çakışmasız kasaba arka planı ve bölüme özgü eksiksiz mekânlar
  6. Karakter/hayvan kurucusu (zorunlu ön yüz düzlemi dâhil)
  7. Ses motoru (konuşma + kulak tırmalamayan BGM + prosedürel SFX + limiter)
  8. Deterministik `renderAt(t)` ve 2D altyazı katmanı
  9. Otomatik `audit()` (kadraj + ışın + OBB + yönelim = 0 hata)
  10. Oynatıcı önizleme döngüsü ve gerçek MP4 dışa aktarma (`OfflineAudioContext` + `VideoEncoder` + `mp4-muxer`)
- Three.js sabit sürüm: `three@0.160.0` ve `mp4-muxer@5.1.3`. Vite veya
  paketleyici içeren önizleme ortamlarında bare specifier (`"three"`)
  çözümleme hatası yaşamamak için modüller tam CDN ESM adresinden yüklenir;
  yükleme başarısız olursa ekranda net kırmızı bir uyarı kutusu gösterilir.
- Her bölüm için sahne, eksiksiz mekânlar ve olay dizisi o bölümün
  konusundan türetilir. Önceki bölümün sahne dizisi kopyalanmaz.

### 4.2 Önizleme arayüzü

- Önizleme 9:16 oranında, pencereye sığacak şekilde ölçeklenir;
  iç çözünürlük dışa aktarmada 1080×1920'dir.
- Kontroller: Oynat/Duraklat, Başa dön, zaman çubuğu (sürükleyerek
  ileri-geri sarma), ±1 sn atlama, "geçen / toplam" süre göstergesi,
  MP3/WAV yükleme, fon müziği değiştirme + ses seviyesi kaydırıcısı
  (`-30 .. -8 dB`), ses efektleri aç/kapat anahtarı, dil etiketi (TR/EN),
  "Kadraj Denetimi" ve "MP4 Dışa Aktar" düğmesi.
- Kelime ve plan zamanları HTML içinde tek bir `TIMELINE` nesnesinde
  durur. Arayüzde "Zamanlamayı düzenle" paneli kelime başlangıçlarını
  ±50 ms kaydırmaya ve JSON olarak kopyalamaya izin verir.

### 4.3 Final kaydın kullanılması

- Aşama 3'te ölçülen gerçek zamanlar `TIMELINE` içine işlenir;
  video süresi = kayıt süresi + 0.3 sn kuyruk.
- Kayıt boyutu ≈8 MB'tan küçükse base64 data URI olarak HTML'ye gömülür
  ve açılışta otomatik yüklenir. Değilse yerel seçim istenir; seçilen
  dosyanın süresi `TIMELINE` süresinden 0.2 sn'den fazla farklıysa
  uyarı verilir.
- Ses yüklenmeden önizleme oynatılırsa ekranda "Final kayıt
  yüklenmedi — senkron yok" uyarısı görünür; dışa aktarma devre dışıdır.
- Oynatma sırasında önizleme saati `audio.currentTime`'dan okunur;
  duraklatma ve sarmada dahili fon müziği ile prosedürel ses efektleri
  tam eşzamanlı olarak durur ve yeniden senkronlanır.

### 4.4 Deterministik zaman çizelgesi

- Tek fonksiyon `renderAt(t)`: kamera, karakter pozları, yüz
  ifadeleri, nesne durumları, ışık, parçacıklar ve altyazı yalnızca
  `t`'ye bağlıdır. `Math.random()` kullanılmaz; tohumlu PRNG kullanılır.
- Önizleme ve dışa aktarma aynı `renderAt(t)`'yi çağırır. İleri-geri
  sarıp aynı zamana dönüldüğünde görüntü birebir aynıdır.

### 4.5 Gerçek MP4 dışa aktarma

- Video: `VideoEncoder`, H.264 (`avc1.640028` / `avc1.4d0028` /
  `avc1.42e028`), 1080×1920, 30 fps, ≈10 Mbps, her 60 karede bir anahtar kare.
- Kare üretimi çevrimdışıdır (`t = i / 30; renderAt(t)`). WebGL + altyazı
  katmanı birleştirilir → `VideoFrame(..., { timestamp, duration })`
  (mikrosaniye cinsinden pozitif `duration` verilmelidir; ayrıca
  `VideoEncoder`/`AudioEncoder` çıktısında `chunk.duration == null` ise
  `addVideoChunkRaw` / `addAudioChunkRaw` ile varsayılan kare/örnek
  süresi kullanılır).
- Ses: `OfflineAudioContext` (48 kHz stereo) içinde konuşma + dahili
  (veya yüklenen) fon müziği + prosedürel SFX zaman çizelgesi
  `DynamicsCompressorNode` limiter ile karıştırılır ve `AudioEncoder`
  (AAC `mp4a.40.2`, desteklenmiyorsa açık kullanıcı seçimiyle Opus)
  ile kodlanır.
- Paketleme: `mp4-muxer` ile `garip-kasaba_<bolum>_<tr|en>.mp4` olarak
  indirilir.

### 4.6 Teslim biçimi

- Ortam dosya yazmayı ve uygulama önizlemesini destekliyorsa
  `index.html` oluşturulur ve önizleme/derleme doğrulanır.
- Test edilemeyen adımlar uydurulmaz; yalnızca gerçekten çalıştırılan
  kontrollerin sonucu net biçimde raporlanır.

### 4.7 Aşama 3 iş sırası (kesin ve belirsizliğe yer bırakmayan akış)

1. Kaydı doğrula: format, süre, dil.
2. Kelime/cümle zamanlarını ses kaydından doğrudan ölç; ölçülemiyorsa
   SRT/VTT iste ve dur.
3. Konuşmada geçen **her mekân, nesne ve eylemin** birebir görsel
   karşılığını (eksiksiz yapılar + tutarlı neden-sonuç) planla ve
   tetikleyici zaman damgalarına (`T`) bağla.
4. Bölüme özgü eksiksiz mekânları ve kalıcı kadroyu yüz düzlemleriyle
   kur; istasyon koridorlarını temiz tut.
5. `TIMELINE`, `renderAt(t)`, dahili kulak tırmalamayan BGM, tüm vuruşlara
   uygun prosedürel SFX, önizleme ve MP4 dışa aktarmayı yaz.
6. Her plana `focus`, `type` ve doğru kamera yönü (`facingDotCamera > 0.25`)
   ata; `audit()` + sözdizimi + ışın/kadraj kontrolünü **0 hata** olana
   kadar çalıştır, ardından teslim et.

---

## 5. KANAL PAKETİ — Garip Kasaba (@GaripKasabaTR)

- **Kanal:** Garip Kasaba · **Handle:** @GaripKasabaTR ·
  **Vaat:** "Her gün yeni bir garip kural!"
- Seri formatı YARKO (@BEN-YARKO) kanalının "Bu kasabada…" Shorts'larının
  analizinden türetildi. Kanal kimliği Garip Kasaba'ya aittir: YARKO'nun
  adı, başlıkları, açıklamaları veya görselleri kopyalanmaz.
- Günlük yayın hedeflendiği için Aşama 1 önerileri birbirine benzemeyen,
  hızlı üretilebilir yasalardan seçilir ve önceki bölümlerin yasalarını
  tekrar etmez (kanalda yayınlananlar: gülümseme vergisi, üzülünce yağmur
  bulutu, bağırınca taşa dönüşen sözler).
- **Marka görselleri:** Profil karakteri anlatıcıdır (mavi ekose gömlek,
  mavi dikenli saç). Tabela stili Bölüm 3.5'teki koyu lacivert + sarı
  çerçevedir. Video karakterleri ve tabelalar bu kimlikle uyumlu kalır.

Paket yalnızca Aşama 3'te, video ile birlikte verilir.

**Başlık**
- TR: "Bu Kasabada [yasanın kısa hâli] [2 emoji]". Örnek kalıp:
  "Bu Kasabada [Eylem Yapanın] [Sonucu] 🗣️🧱".
- EN: "In This Town, [short law] [2 emoji]".
- 60 karakteri geçmez; yasayı söyler ama çözümü saklar.

**Açıklama (TR)**
1. Yasa cümlesi ve gerekiyorsa kısa sınırı.
2. Anlatıcının kancası: "Ben kasabanın en … çocuğuydum… ta ki
   [kriz] kadar!" ya da "Bugün … oldu. Peki bunu kim yaptı?"
3. Merak cümlesi: "Sonuna kadar izle, … 👀"
4. Sabit kapanış: "Senin kasabanda hangi garip kural olsaydı? Yorumlara
   yaz 👇 Her gün yeni bir garip kural için abone ol: @GaripKasabaTR"

EN açıklama aynı 1–3 sırasını izler; kapanışta EN kanalı açılana kadar
handle yazılmaz.

**Etiketler**
- TR sabit: `#garipkasaba #bukasabada #roblox #robloxtürkiye
  #robloxhikaye #robloxanimasyon #animasyon #3danimasyon #komik #hikaye
  #shorts` + bölüme özgü 2–4 konu etiketi.
- EN sabit: `#inthistown #roblox #robloxstory #robloxanimation
  #animation #3danimation #funny #story #shorts` + 2–4 konu etiketi.
- Üretim aracı etiketi yalnızca gerçekten kullanılan araç için eklenir:
  video Three.js ile üretildiği için `#blender` kullanılmaz.

**Sabit yorum (TR):** "Senin kasabanda hangi kural olsaydı? 👇 En iyi
fikri bir sonraki videoda yapıyorum!"

**Oynatma listesi:** Her bölüm "Bu Kasabada… (Tüm Bölümler)" listesine;
ayrıca uygunsa "Kahraman Oldum" (kurtarma hikâyeleri) veya "Ters Köşe
Sonlar" (sonuçtan başlayan varyasyon) listesine eklenir. Pakette hangi
listelere ekleneceği yazılır.

**Dosya adı:** MP4 `garip-kasaba_<bolum>_<tr|en>.mp4` olarak indirilir.

---

## 6. DAVRANIŞ DENETİMİ

Bu skill şu girdilere şu biçimde davranır:

- Yeni oturum + "Bu skill ile başlayalım" → beş konu önerisi (TR+EN
  başlık, ilk kadraj, yasa, en zayıf halka, dönüşüm) ve dur.
- "3. konuyu seçiyorum" → o konunun Türkçe ve İngilizce, okunmaya
  hazır seslendirme metinleri, ardından final MP3/WAV isteği ve dur.
- "Metni onayladım, üret" + final ses dosyası yok → MP3/WAV iste ve dur.
- "Önce sessiz pilot yap" + final ses dosyası yok → final kaydı bekle.
- Seçilen konuya ait tek dilin final ses dosyası → o dilin gerçek
  sesle zamanlanmış Three.js animasyonu ve MP4 dışa aktarmalı
  index.html; diğer dil için kendi kaydını iste.
- Kayıt var ama kelime zamanları ölçülemiyor → o kayda ait kelime
  düzeyinde SRT/VTT iste ve dur.
- Üretilen `index.html`'de `audit()` (kadraj/ışın/OBB/yönelim) veya
  sözdizimi hata veriyor, yüzler boş çıkıyor, karakterler iç içe giriyor,
  söylenen mekân eksik kalıyor ya da dahili BGM+SFX eksikse → teslim
  etme, düzelt.
- Kullanıcı yeni bölüm ister → konu önerileri aşamasına dön.
