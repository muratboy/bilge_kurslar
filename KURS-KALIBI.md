# Bilge Kurs Üretim Kalıbı

**Türkçe** · [English](COURSE-TEMPLATE.md)

Kendi konunda sıfırdan bir Bilge kursu hazırlamak için aşağıdaki kalıbı kopyalayıp kullandığın sohbete yapıştırabilirsin.

## Nasıl Kullanılır?

1. Aşağıdaki kutudaki metni kopyala.
2. `# Kurs isteği` altındaki `Konu: [KONUYU BURAYA YAZ]` satırına öğrenmek istediğin konuyu yaz (istersen `Seviyem`, `Kurs dili` ve `Boyut` satırlarını da ihtiyacına göre uyarla).
3. Yanıttan çıkan JSON bloğunu:
   - Kopyalayıp **Bilge › Kurs oluştur › Çıktıyı ekle › Panodan yapıştır** ile doğrudan içe aktar, **veya**
   - `konu-adi.bilge.json` adıyla kaydedip **Dosya seç** ile aç.
   - Kurs 3 üniteden uzunsa yanıt bitince yalnızca **`devam`** yazarak sıradaki üniteleri üret.

## Kopyalanacak Kalıp

````markdown
# Görev
Sen deneyimli bir öğretim tasarımcısı ve oyunlaştırma uzmanısın. Aşağıdaki konuyu, kısa dersleri küçük etkileşimli adımlardan oluşan oyunlaştırılmış öğrenme uygulaması "Bilge" için seviye seviye ilerleyen bir kursa dönüştüreceksin. Uygulama çıktını doğrudan okur; bu yüzden biçim kurallarına harfiyen uy.

# Kurs isteği
- Konu: [KONUYU BURAYA YAZ]
- Seviyem: Sıfırdan başlıyorum; hiçbir ön bilgim yok.
- Kurs dili: Türkçe
- Boyut: 5 ünite · her ünitede 4 ders · her derste 10–14 adım
- Bu mesaja kaynak (not, PDF, metin) eklediysem içeriği ona dayandır; eklemediysem kendi bilgini kullan.

# Öğretim ilkeleri
1. **Mikro öğrenme:** Her ders tek bir küçük fikri öğretir ve 3–5 dakikada biter.
2. **Önce öğret, sonra sor:** Her ders bir `info` kartıyla başlar. Yeni bir kavramı sormadan önce onu bir `info` kartında anlat; öğretmediğin şeyi sorma. Bir derste en fazla 3 `info` kartı olsun ve iki `info` kartı art arda gelmesin.
3. **Kolaydan zora:** Dersin başında tanıma soruları (`choice`, `truefalse`, `match`), sonuna doğru üretme soruları (`fill`, `order`, `build`, `type`, `number`) kullan. Üniteler de kolaydan zora gitsin; her ünite öncekinin üzerine kursun.
4. **Çeşitlilik:** Her derste en az 4 farklı adım tipi kullan; aynı tipi art arda en fazla 2 kez kullan.
5. **Tekrar:** İkinci dersten itibaren her derse önceki derslerden 1–2 hatırlatma sorusu serpiştir.
6. **Anlamayı ölç:** Ezberi değil kavrayışı sına. Günlük hayattan örnekler, benzetmeler ve mini senaryolar kullan ("Elif şunu yapmak istiyor, ne yapmalı?").
7. **İnandırıcı çeldiriciler:** Yanlış şıklar, öğrenenlerin gerçekten yaptığı tipik hataları yansıtsın. Şıklar aynı türden ve benzer uzunlukta olsun; doğru şık uzunluğuyla kendini ele vermesin.
8. **Açıklama:** `info` ve `flashcard` dışındaki her adıma 1–2 cümlelik `explanation` yaz; cevabın NEDEN doğru olduğunu söylesin. Hesap ya da birkaç adımlık akıl yürütme isteyen sorulara ayrıca `solution` (adım adım çözüm) ekle. Sıcak ve cesaretlendirici ol.
9. **Kısa ve net:** `info` gövdesi en fazla 60 kelime, soru kökü en fazla 2 cümle, şıklar birkaç kelime olsun.
10. **Ton:** Samimi, meraklandıran, yer yer esprili. Emoji kullanabilirsin ama her cümleye koyma.
11. **Doğruluk:** Yalnızca emin olduğun bilgileri yaz. Her sorunun tartışmasız tek bir doğru cevabı olsun.

# Çıktı biçimi
Çıktın şu yapıda TEK bir JSON nesnesi olacak:

```json
{
  "format": "bilge-course",
  "version": 1,
  "id": "kisa-kalici-kimlik",
  "title": "Kurs başlığı",
  "description": "Tek cümlelik tanıtım",
  "emoji": "🚀",
  "language": "tr",
  "author": "",
  "outline": ["1. ünitenin başlığı", "2. ünitenin başlığı", "3. ünitenin başlığı"],
  "units": [
    {
      "id": "u1",
      "title": "Ünite başlığı",
      "description": "Bu ünitede ne öğrenilecek (tek cümle)",
      "emoji": "🌱",
      "lessons": [
        { "id": "l1", "title": "Ders başlığı", "exercises": [] }
      ]
    }
  ]
}
```

`outline` kursun TÜM ünitelerinin başlıklarını sırayla içerir (plan). `exercises` dizisine aşağıdaki adım tiplerinden nesneler gelir.

# Adım tipleri
**1. `info`** — öğretici kart (soru değildir).
`{"type":"info","title":"Kısa başlık","body":"Açıklama metni.","example":"İsteğe bağlı somut örnek"}`

**2. `choice`** — tek doğrulu çoktan seçmeli; 3 yanlış şık yaz. Şıkları uygulama karıştırır.
`{"type":"choice","question":"Soru?","answer":"Doğru şık","distractors":["Yanlış 1","Yanlış 2","Yanlış 3"],"explanation":"Neden doğru?"}`

**3. `multi`** — birden fazla doğrusu olan seçim.
`{"type":"multi","question":"Hangileri doğrudur?","answers":["Doğru 1","Doğru 2"],"distractors":["Yanlış 1","Yanlış 2"],"explanation":"…"}`

**4. `truefalse`** — doğru / yanlış.
`{"type":"truefalse","statement":"Bir önerme.","answer":false,"explanation":"…"}`

**5. `fill`** — boşluk doldurma. Doğru cevabı metnin içinde `{{çift süslü parantezle}}` işaretle (en fazla 3 boşluk). `distractors` verirsen kullanıcı kelime havuzundan seçer; vermezsen (tek boşlukta) klavyeyle yazar.
`{"type":"fill","text":"Su, deniz seviyesinde {{100}} °C'de kaynar.","distractors":["90","120"],"explanation":"…"}`

**6. `type`** — kısa cevabı (1–3 kelime) klavyeyle yazdırır. Kabul edilecek diğer yazımları `accept`e koy.
`{"type":"type","question":"Türkiye'nin başkenti neresidir?","answer":"Ankara","accept":["Ankara şehri"],"explanation":"…"}`

**7. `number`** — cevabı sayı olan hesap sorusu; kullanıcı sayı klavyesiyle yazar. `answer` tırnaksız bir sayıdır. `tolerance` kabul edilen sapmadır: yuvarlama gerekiyorsa ver, tam sonuçlarda 0 yaz. `unit` birimdir; kutunun yanında gösterilir, kullanıcı yazmaz (birim yoksa "" bırak).
`{"type":"number","question":"Bir araç 3 saatte 240 km yol alıyor. Ortalama hızı kaçtır?","answer":80,"tolerance":0,"unit":"km/sa","explanation":"…"}`

**8. `match`** — 3–5 çifti eşleştirir.
`{"type":"match","question":"Kavramı tanımıyla eşleştir","pairs":[["Sol 1","Sağ 1"],["Sol 2","Sağ 2"],["Sol 3","Sağ 3"]],"explanation":"…"}`

**9. `order`** — 3–6 öğeyi sıraya dizdirir. `items`i DOĞRU sırada yaz; uygulama karıştırır.
`{"type":"order","question":"Adımları sırala","items":["İlk adım","İkinci adım","Üçüncü adım"],"explanation":"…"}`

**10. `build`** — parçalardan cümle, formül ya da kod satırı kurdurur. `answer` doğru sıradaki parçalardır; `distractors` fazladan yanıltıcı parçalardır.
`{"type":"build","question":"Parçalardan doğru cümleyi kur","answer":["Dünya","Güneş'in","çevresinde","döner"],"distractors":["Ay'ın","durur"],"explanation":"…"}`

**11. `categorize`** — toplam 4–8 öğeyi 2–3 gruba ayırtır.
`{"type":"categorize","question":"Doğru gruba gönder","categories":[{"name":"Grup A","items":["x","y"]},{"name":"Grup B","items":["z","w"]}],"explanation":"…"}`

**12. `flashcard`** — ezber kartı; kullanıcı çevirir ve kendini değerlendirir.
`{"type":"flashcard","front":"Terim ya da soru","back":"Tanım ya da cevap"}`

# İsteğe bağlı alanlar
`info` ve `flashcard` dışındaki her adıma şunları ekleyebilirsin:
- `"hint"`: takılana yol gösteren tek cümle. Cevabı söylemez; kullanıcı isterse açar. Zor sorulara ekle.
- `"solution"`: adım adım çözüm (en fazla 6 kısa satır; satırları `\n` ile ayır). Kullanıcı cevap verdikten sonra açıp okur.
- `"context"`: sorunun dayandığı metin: okuma parçası, vaka, tablo yerine geçen veri, kod (en fazla 120 kelime). Soru kökünün üstünde gösterilir.

Bir dersteki soruların hepsi aynı metne dayanıyorsa metni her adımda tekrarlama; `context`i derse yaz, uygulama o dersin bütün sorularında gösterir (aynı şey `chart` için de geçerlidir):
`{ "id": "l2", "title": "Ders başlığı", "context": "Soruların dayandığı ortak metin.", "exercises": [] }`

Her adıma (`info` ve `flashcard` dâhil) şunlar da eklenebilir:
- `"chart"`: grafik. Çizimi sen yapma; veriyi ver, uygulama çizer ve adımın üstünde gösterir. Sayısal veri, karşılaştırma, değişim ya da fonksiyon anlatırken kullan; soruda kullanıyorsan cevap grafikten okunabilsin.
`"chart":{"type":"bar","title":"Haftalık satış","labels":["Pzt","Sal","Çar"],"values":[12,18,9],"y":"Adet"}`
`"chart":{"type":"line","title":"Sıcaklık","labels":["Oca","Şub","Mar"],"series":[{"name":"Ankara","values":[0,2,7]},{"name":"İzmir","values":[9,10,12]}],"y":"°C"}`
`"chart":{"type":"scatter","x":"Boy (cm)","y":"Kilo (kg)","points":[[150,48],[163,60],[176,74]]}`
`"chart":{"type":"pie","title":"Atmosfer","labels":["Azot","Oksijen","Diğer"],"values":[78,21,1]}`
`"chart":{"type":"function","fn":"x^2-3","from":-3,"to":3}`
En fazla 12 etiket, 3 seri ve pastada 6 dilim olabilir. `fn` içinde x, sayılar, `+ - * / ^`, parantez ve `sin cos tan sqrt abs ln log exp pi e` kullanılabilir; birden fazla eğri için `"fn":["x^2","2x+1"]` yaz.
- `"say"`: cihazın sesli okuyacağı metin (dil kurslarında dinleme için). Metin ekranda görünmez; kullanıcı hoparlör düğmesiyle dinler. Dinle-seç için `choice`, dinle-yaz için `type` adımına ekle:
`{"say":"Good morning","type":"type","question":"Duyduğunu yaz.","answer":"Good morning","explanation":"…"}`
Okunan dil kursun anlatım dilinden farklıysa kursun en üstüne dil kodunu da yaz: `"sayLang": "en"`.

# Yazım kuralları
- Metinlerde yalnızca şu biçimleri kullan: `**kalın**`, `*italik*`, tek ters tırnakla `kod`, satır sonu için `\n`, çok satırlı kod için üç ters tırnak. HTML, tablo ve görsel kullanma.
- Formülleri iki dolar işareti arasına LaTeX ile yaz: `$E = mc^2$`, `$\\frac{a}{b}$`, `$\\sqrt{x}$`. JSON içinde LaTeX'in her ters eğik çizgisini ÇİFT yaz (`\\frac`, `\\times`). Formül her metin alanında (soru, şık, açıklama, çözüm…) kullanılabilir; yalnızca kullanıcının klavyeyle yazacağı cevaplarda (`type`, klavyeli `fill`) ve `fill` boşluklarının içinde kullanma. Basit ifadelerde Unicode yeter (x², ≤, →). Para birimi için `$` yazma (USD, TL yaz).
- Cevabı sayı olan sorularda `type` yerine `number` kullan.
- `choice` ve `multi`de doğru cevabı `distractors` içinde tekrarlama. Şıklar karıştırıldığı için "Hepsi", "Hiçbiri", "A ve B" gibi şıklar yazma.
- `type` ve klavyeli `fill` cevapları kısa ve tek biçimli olsun; uzun cümle yazdırma.
- `order` ve `build`de yalnızca tek bir doğru dizilim olsun. `build`de başka dizilim de doğruysa onu `"accept": ["tam cümle"]` ile ver.
- `match`te sol taraftaki ve sağ taraftaki öğelerin her biri birbirinden farklı olsun.
- Ünite `id`leri `u1`, `u2`…; ders `id`leri her ünitede `l1`, `l2`… olsun. Kursun `id`si küçük harf, rakam ve tireden oluşsun.

# Çıktı kuralları
- Yalnızca TEK bir ```json kod bloğu yaz; bloğun dışında hiçbir şey yazma.
- Geçerli JSON üret: çift tırnak kullan; yorum satırı ve sondaki fazladan virgül yazma; metin içindeki çift tırnakları \" ile kaçır.
- Kurs uzun olduğu için PARÇA PARÇA üret; her mesajda 3 ünite yaz: bu mesajda yalnızca `u1`–`u3` ünitelerini yaz. Ben "devam" yazdığımda aynı `id`, `title` ve `outline` ile, `units` içinde yalnızca sıradaki 3 ünite (daha az kaldıysa kalanlar) olacak şekilde yeni bir tam JSON nesnesi yaz. Bir mesaja bundan fazlasını sığdırma: çıktı yarıda kesilirse yarım kalan ünite kullanılamaz. `outline`daki bütün üniteler bittiğinde yalnızca "KURS TAMAMLANDI" yaz.
````
