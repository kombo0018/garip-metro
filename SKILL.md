---
name: garip-kasaba-3d-shorts
description: Three.js ile 9:16 (1080x1920) dikey kısa video sahneleri, insan anatomisine uygun karakter rigleri, gerçekçi oran ve yüzey temasları, sıfır iç içe geçme (anti-clipping), deterministik kamera/altyazı senkronu ve WebCodecs MP4 dışa aktarımı için üretim standardı.
---

# Garip Kasaba 3D Shorts Üretim Skill'i

Bu skill, Türkçe seslendirmeyle birebir senkron çalışan, **9:16 (1080×1920)** dikey formatta, deterministik `renderAtTime(t)` mimarisine sahip Three.js kısa video oynatıcı ve MP4 dışa aktarıcı projelerin standart kurallarını tanımlar.

---

## 1. Teknik Mimari ve Dosya Yapısı

- **Motor ve Kütüphaneler:** `three@0.160.0` (`RoomEnvironment`, `RoundedBoxGeometry`, `OBB`) + `mp4-muxer@5.1.3` (`VideoEncoder` `avc1.4d0032` + `AudioEncoder` `mp4a.40.2` veya Opus fallback).
- **Çift Katmanlı Sahne:**
  - `#gl-canvas` (`1080×1920`, `pixelRatio = 1`, `ACESFilmicToneMapping`, `PCFSoftShadowMap`)
  - `#sub-canvas` (`1080×1920`, 2D yüksek kontrastlı altyazı katmanı)
- **Deterministik Zaman Çizelgesi (`renderAtTime(t)`):**
  - Tüm hareketler kare hızından bağımsız olarak doğrudan `t` (saniye) parametresinden hesaplanır; böylece canlı önizleme ile 30 FPS offline MP4 çıktısı birebir aynı kareleri üretir.
  - `TIMELINE.cues` (altyazılar), `TIMELINE.shots` (kamera planları), `TIMELINE.sfx` (prosedürel ses efektleri) ve `AUDIO_DURATION` gömülü/yüklenen ses süresiyle tam senkron olmalıdır.
- **Ses Miksajı:**
  - Konuşma sesi (`EMBEDDED_TR_AUDIO` veya yüklenen WAV/MP3) + dahili/özel fon müziği (varsayılan `-19 dB`) + bölüme özel prosedürel SFX + master limiter (`DynamicsCompressorNode`) ile patlamasız, temiz yayın sesi elde edilir.

---

## 2. İnsan Anatomisi ve Karakter Rig Standartları (KRİTİK)

Karakterler bloklu stilize yapıda olsa bile eklem yönleri ve hareketleri insan anatomisine birebir uymalıdır:

1. **İki Parçalı Kol Hiyerarşisi:**
   - `armLPivot` / `armRPivot` (omuz eklemi) → `upperArm` + `elbowLPivot` / `elbowRPivot` (dirsek eklemi) → `foreArm` + `hand`.
2. **Dirsekler Asla Arkaya Kırılmaz:**
   - Karakterin yüzü yerel `-Z` yönüne bakar (`facePlane.position.z = -0.504`, `rotation.y = Math.PI`).
   - Kolun öne kalkması `armPivot.rotation.x > 0`, dirseğin insan anatomisi gibi **öne bükülmesi** ise daima `elbowPivot.rotation.x >= 0` ile sağlanır.
   - `setPose()` içinde dirsek açısı **her zaman** alt sınıra kilitlenir:
     ```js
     elbowLPivot.rotation.set(Math.max(0, elbowL + Math.max(0, swingL) * 0.3), 0, 0);
     elbowRPivot.rotation.set(Math.max(0, elbowR + Math.max(0, swingR) * 0.3), 0, 0);
     ```
   - Negatif dirsek rotasyonu (`< 0`) kesinlikle yasaktır.
3. **El Aksesuarları Ön Kola Bağlanır:**
   - Dondurma, tava, çanta, çıngırak, fener vb. aksesuarlar omuza değil `elbowRPivot` / `elbowLPivot` grubuna eklenir; böylece dirsek büküldüğünde aksesuar doğal olarak elle birlikte hareket eder.
4. **Şapka / Kask / Bere ve Saç Çakışması:**
   - Başlık takıldığında `setHasHat(true)` çağrılıp çıkıntılı saç tutamı (`hairTuft`) gizlenir, saç tabanı hafifçe küçültülür (`scale(0.86, 0.55, 0.86)`); şapkanın dışına saç taşması engellenir.
5. **Etkileşim Gerçekçiliği:**
   - Senaryoda "el sıkışma", "tutma", "itme" gibi fiziksel bir temas varsa karakterler gerçekten birbirine/nesneye yeterince yaklaşmalı ve eller ortak temas noktasına uzanmalıdır; uzaktan havaya sahte hareket yapılmamalıdır.

---

## 3. Gerçek Hayat Oranları, Zemin Teması ve Sıfır İç İçe Geçme

Görsellerin gerçek hayattaki gibi inandırıcı görünmesi için şu fiziksel ve geometrik kurallar zorunludur:

1. **Gerçekçi Ölçek Oranları:**
   - Karakter boyu `~5.05 m` ölçeğindeyse araçlar, binalar ve kapılar gerçekçi biçimde onlardan büyük olmalıdır (ör. kargo kamyonu `~6.6 m` boy, `~10.4 m` uzunluk, `4.05 m` genişlik — kamyon asla insandan küçük görünmemelidir).
2. **Yüzeye Temiz Oturtma (Grounding):**
   - Kaldırım üstü (`y = 0.14`) veya yol/zemin (`y = 0`) referans alınır; her duran nesnenin alt yüzeyi tam olarak üzerinde durduğu yüzeyin yüksekliğine oturtulur (`center.y = yüzeyY + yükseklik / 2`).
   - Karakter ayakları `y = 0` veya oturduğu minderin üst yüzeyi (`y = stInnerTop`) üzerinde durur; asla zemine gömülmez veya havada asılı kalmaz.
3. **Devrilme / Eğilme Matematik Kontrolü:**
   - Bir araç veya büyük prop öne/yana devrildiğinde (`rotation.x`, `rotation.z`), dönüş sonrası en alt köşenin yüksekliği kontrol edilir ve `truckPivot.position.y` devrilme oranıyla orantılı yükseltilerek (`0.14 + truckTip * 1.18`) alt gövdenin/tekerleklerin kaldırımın içine batması önlenir.
4. **Sıfır İç İçe Geçme (Zero Clipping / Overlap):**
   - **Araç + Prop + Karakter Ayrımı:** Devrilen kamyonun ön/üst kenarının en ileri `+Z` noktası hesaplanır; dökülen kasalar, şişeler, birikintiler ve yumurtalar bu sınırın ilerisinde ve kendi aralarında ayrık kulvarlarda konumlandırılır. Sürücü ve çevre karakterleri bu prop alanının da önünde/yanında temiz güvenlik mesafesinde durur.
   - **Dönen Mekanizmalar:** Döner kapı gibi süpürme alanı olan yapılarda (`R = 2.21 m`), karakter mutlaka dönüş yarıçapının dışında (`merkez mesafesi > R + 0.45 m`) konumlandırılır; cam kanatlar karakterin içinden geçmez.
   - **Açık Önlü Objeler (Bebek Arabası, Tezgah, Vitrin):** Körük/gölgelik ve tutma kolu arka tarafa (`-Z`) yerleştirilir; içindeki bebek/nesne minderin tam üstünde, önü açık biçimde kameraya doğru görünür.
   - **Dekor Temizliği:** Sokak lambaları, ağaçlar ve tabelalar aktif kamera/aksiyon koridorunun dışında konumlandırılır.

---

## 4. Çevre, Açık İç Mekanlar ve Sahne Anlaşılırlığı

- **Şeffaf Vitrin ve İç Mekan Derinliği:** Binalar kapalı düz prizmalar olarak bırakılmaz. Ön cephelerde şeffaf cam (`opacity: 0.26, depthWrite: false`) ardında iç zemin, tezgah, masa, halı ve tavan aydınlatması görünür biçimde modellenir.
- **İstasyon İzolasyonu:** Her sahne istasyonu X ekseninde geniş aralıklarla ayrılır; o anda kullanılmayan karakterler sahne dışına (`z = 12, x = -46..-102`) park edilir, böylece hiçbir planda istenmeyen figüran görünmez.

---

## 5. 3D Durum Rozetleri, Tabelalar ve 2D Altyazılar

- **Şeffaf 3D Rozetler (`statusBadge`):**
  - `PlaneGeometry` üzerinde `transparent: true, alphaTest: 0.05` kullanılır; siyah arka plan kutusu kesinlikle bırakılmaz.
  - `makeBubbleTex()` içinde `ctx.measureText` ile metin genişliği ölçülür ve taşma olmaması için font boyutu otomatik küçültülür (`34px → 18px`).
  - Rozetler karakter kafalarının ve dev objelerin (ör. kamyon tavanı) üstünde (`y = 6.0..7.6`) yerleştirilir; karakter yüzünü veya ana olayı asla kapatmaz.
- **2D Altyazılar (`drawSubtitles`):**
  - `1080×1920` tuvalde `y = 1920 * 0.68` bandında, kalın koyu dış kontur (`#0b0e17`) + yumuşak gölge ile yüksek okunaklı `Nunito 900` yazı tipiyle çizilir; vurgulanan kelimeler `#F5C542` (altın sarısı) renkle öne çıkarılır.

---

## 6. Zorunlu Kadraj ve Otomatik Denetim (`runAudit()`)

Her video üretimi tamamlanmadan önce zaman çizelgesi `0.2 s` adımlarla taranarak şu kontrollerden **0 hata** almalıdır:

1. **Dikey Kadraj:** Odak karakterlerin tepe noktası `syTop >= 0.03` (hedef `0.20..0.46`); geniş/tam planlarda ayaklar `syFeet <= 0.90` ve kesilmemiş.
2. **Yatay Güvenlik:** Odak karakterlerin merkezi ve açık kol uçları `[0.04, 0.96]` aralığında; kenarlardan taşma yok.
3. **Baş Oranı:** Baş yüksekliği ekran yüksekliğinin `%4`–`%18` aralığında (`<= %20`).
4. **Kamera Yönelimi:** Dönüş (`spinning: true`) olmayan tüm sahnelerde karakterlerin yüzü kameraya dönük (`dot >= 0.45`).
5. **Görüş Hattı ve OBB Çarpışması:** `Raycaster` ile kamera–karakter arasında engelleyici duvar/tabela yok; `OBB` ile kamera–duvar ve karakter–duvar/araç çarpışması `0`.
