# Bağ-Daş uzaktan içerik deposu (`eymuremre/bagdas-icerik`)

Bu klasör GitHub'daki **herkese açık** `eymuremre/bagdas-icerik` deposunun içeriğidir (depo Emre'nin onayıyla açılacak;
dal `main`). Oyun her açılışta şu adresi okur:

    https://raw.githubusercontent.com/eymuremre/bagdas-icerik/main/icerik.json

Yalnız VERİ vardır (kod yok; Apple kuralı 2.5.2). İnternet yoksa, dosya bozuksa ya da ulaşılamazsa oyun hiçbir şey
göstermeden kendi içindeki bölümlerle devam eder. Oyun tarafı: `oyun/kodlar/icerik_guncelleme.gd`.

## Dosya: `icerik.json`

```json
{
 "bicim": 1,
 "icerik_surumu": 1,
 "min_uygulama_build": 0,
 "bolumler": [],
 "gunluk": [],
 "ayarlar": {"reklam_kapali": false}
}
```

| Alan | Ne işe yarar |
|---|---|
| `bicim` | Hep `1`. |
| `icerik_surumu` | **Her değişiklikte 1 artır.** Oyun yalnız elindekinden BÜYÜK sürümü alır. Geri almak için eski içeriği daha büyük numarayla yayınla. |
| `min_uygulama_build` | Bu içerik yalnız bu build ve üstündeki uygulamalara gider (0 = herkese). |
| `bolumler` | Düzeltilen ya da eklenen bölümler (aşağıda). |
| `gunluk` | Günün bulmacaları (aşağıda). |
| `ayarlar` | Uzaktan anahtarlar (aşağıda). |
| `tanitim` | (İsteğe bağlı) çapraz tanıtım paketi: `[{"dosya", "sha256", "boyut"}]` (aşağıda). |

Dosya en çok 4 MB. Kayıtların biçimi `oyun/veri/bulmacalar.json` ile aynıdır.

### Bölüm düzeltme / ekleme / kaldırma (`bolumler`)
- **Düzeltme:** oyundaki bir bölümle AYNI `id` (ör. `"b0042"`) → o bölümün yerine geçer. `sira` yazılmazsa bölüm
  numarası aynı kalır.
- **Ekleme:** yeni `id` + boş bir `sira` (ör. 101, 102…) → o numarada yeni bölüm olarak eklenir. `sira` başka bir
  bölümde kullanılıyorsa kayıt ATLANIR.
- **Kaldırma:** `{"id": "b0042", "yedek": true}` → o bölüm oyundan kalkar.
- Bozuk kayıt (4 ya da 6 grup değil, grupta 4 kelime yok, aynı kelime iki kez, renkler çakışıyor…) tek başına atlanır;
  diğer kayıtlar yine uygulanır.

### Günün bulmacaları (`gunluk`)
Her kayıt bir gün: bölüm kaydıyla aynı biçim + `"tur": "gunluk"` + `"tarih": "YYYY-MM-DD"`, yalnız **4 grup (4×4)**.
Gün dönümü Türkiye saatiyle (00:00). Oyundaki `veri/gunluk.json`'da aynı tarih varsa buradaki onun yerine geçer.
Haftalık zorluk ritmi (pazartesi en kolay → pazar en zor) içerikte ayarlanır; oyun tarihe bakıp gösterir.

### Ayarlar (`ayarlar`)
| Anahtar | Varsayılan | Ne yapar |
|---|---|---|
| `reklam_kapali` | `false` | `true` → hiçbir reklam yüklenmez / gösterilmez (acil anahtar; REKLAM KURALI 4) |
| `puan_acik` | `true` | `false` → Apple puan penceresi hiç istenmez |
| `puan_esikleri` | `[4, 30, 60]` | puan penceresinin istendiği bölümler (3 artan sayı) |
| `tanitim_acik` | `false` | çapraz tanıtım ana anahtarı |
| `tanitim_kart_acik` | `false` | ana ekran kartı (günün bulmacası kutusunun altında yatay şerit) |
| `tanitim_tam_ekran_acik` | `false` | bölüm sonu tam ekran (geçiş reklamının yerine) |
| `tanitim_baslangic_bolum` | `30` | tanıtım bu bölümden itibaren |
| `tanitim_gunluk_en_cok` | `2` | günde en çok tam ekran tanıtım |
| `tanitim_tam_ekran_aralik` | `3` | kaç reklam fırsatında bir tanıtım |

Yanlış tip ya da aralık dışı değer → oyun varsayılanı kullanır.

### Çapraz tanıtım paketi (`tanitim`)
Purrfect Sort'takiyle aynı biçim (`OYUN_SISTEMLERI_REHBERI.md` §29): tanıtım JSON'u + görseller bu depoya konur,
`icerik.json`'a `"tanitim": [{"dosya": "tanitim_x.json", "sha256": "...", "boyut": 1234}]` yazılır. Bağ-Daş'ta kart
görseli YATAY şerittir (önerilen 1000×250 px), tam ekran ~1080×1620. Görseller kodla çizilmez; Emre'nin onayıyla
ChatGPT'de üretilir. Paket ya da görsel bozuksa hiçbir şey görünmez.

## Nasıl güncellenir
1. `icerik.json`'u düzenle (Claude'a "şu bölümü düzelt / şu günlükleri ekle" demen yeterli), `icerik_surumu`'nu 1 artır.
2. JSON'un geçerli olduğundan emin ol (Claude kontrol eder; ya da `python3 -m json.tool icerik.json`).
3. GitHub Desktop ile commit + push (`main`).
4. raw.githubusercontent ~5 dakika önbellekler: oyuncular en geç birkaç dakika sonra, **bir sonraki açılışta** alır.
   Oynanmakta olan bulmaca değişmez.

## "Oyunlarımız" listesi (`oyunlarimiz`)
Ana ekranın alt ortasındaki **"Oyunlarımız"** ikonu ve açtığı sayfa bu listeden beslenir (oyun tarafı:
`oyun/kodlar/oyunlarimiz.gd`, `oyunlarimiz_sayfasi.gd`). Sayfa yatay kaydırılan büyük kartlardan oluşur: üstte oyunun
mağaza ekran görüntüsü, altında ikon + ad + kısa açıklama + "İndir" / "Yakında". Listede gösterilecek öğe yoksa ikon
hiç görünmez. Dosyalar bu depodaki `oyunlarimiz/` klasöründedir:
- ikonlar: 256×256 PNG, köşeleri yuvarlatılmış uygulama ikonu;
- mağaza ekran görüntüleri: oyunun App Store'daki **ilk** görüntüsü, **540 px genişlikte JPG (~%82 kalite)**, her biri
  hedef ≤250 KB (en çok 512 KB, en çok 2048 px). Kartta görüntü varsayılan olarak **kırpılmadan bütün** gösterilir
  (oranı korunur, görsel alanına sığar, yanlarda kart zemini görünür); istenirse `kirp` alanıyla doldurup kırptırılır.

**İki dilli alanlar (diğer oyunlar da aynı biçimi kullanır).** `ad`, `aciklama`, `app_store_id`, `ikon` ve `gorsel`
ya düz değerdir (dize / tek dosya kaydı) ya da dil sözlüğüdür: `{"tr": ..., "en": ...}`. Her oyun alan alan önce
**kendi dilini**, yoksa `"en"`'i, o da yoksa `"tr"`'yi seçer (Bağ-Daş'ın dili `tr`). Hiçbiri yoksa: `ad` / `ikon` →
öğe gösterilmez; `aciklama` → boş; `app_store_id` → boş ("Yakında" gibi); `gorsel` → görselsiz kart. Seçilen dilin
değeri bozuksa öteki dile düşülmez (o alanın "bozuk" kuralı uygulanır). Oyun yalnız seçtiği dilin dosyalarını indirir.

```json
"oyunlarimiz": [
 {"kimlik": "purrfect_sort", "ad": "Purrfect Sort: Luna's Shop",
  "aciklama": {"tr": "Luna'nın dükkânında rafları düzenle, aynı üç eşyayı eşleştir.",
               "en": "Tidy the shelves in Luna's shop and match three of the same item."},
  "app_store_id": "6834770628", "durum": "yayinda", "sira": 1,
  "ikon": {"dosya": "oyunlarimiz/purrfect_sort.png", "sha256": "...", "boyut": 114585},
  "gorsel": {"tr": {"dosya": "oyunlarimiz/purrfect_sort_tr.jpg", "sha256": "...", "boyut": 123091},
             "en": {"dosya": "oyunlarimiz/purrfect_sort_en.jpg", "sha256": "...", "boyut": 119848}}},
 {"kimlik": "kelime_bahcesi", "ad": {"tr": "Kelime Bahçesi - Luna", "en": "Word Meadow - Luna"},
  "app_store_id": {"tr": "6829068594", "en": "6829181967"}, "durum": "yakinda", "sira": 3,
  "ikon": {"dosya": "oyunlarimiz/kelime_bahcesi.png", "sha256": "...", "boyut": 79592}}
]
```

| Alan | Ne işe yarar |
|---|---|
| `kimlik` | Kısa, benzersiz ad (harf, rakam, `_`, `-`; en çok 40). Ölçümde (Firestore `tanitim_olaylari`, `hedef`) bu görünür. Dilsiz. |
| `ad` | Oyunun adı (en çok 40 karakter). Düz ya da dil sözlüğü. |
| `aciklama` | Kısa açıklama, **en çok 80 karakter** (uzunsa öğe gösterilmez). Düz ya da dil sözlüğü. |
| `app_store_id` | App Store sayısal kimliği (yalnız rakam, ör. `"6834770628"`); henüz yoksa `""`. Düz ya da dil sözlüğü (ör. TR uygulaması / EN uygulaması ayrı). |
| `durum` | `"yayinda"`, `"yakinda"` ya da `"gizli"` (aşağıda). Dilsiz. |
| `sira` | Kartların sırası (küçük sayı önce). Dilsiz. |
| `ikon` | `{"dosya": "oyunlarimiz/<ad>.png", "sha256", "boyut"}` ya da dil sözlüğü — dosya bu depoda olmalı; sha256 / boyut tutmazsa öğe gösterilmez. |
| `gorsel` | (İsteğe bağlı) mağaza ekran görüntüsü `{"dosya": "oyunlarimiz/<ad>.jpg", "sha256", "boyut"}` ya da dil sözlüğü. Yoksa / bozuksa kart görselsiz (ikon büyük) gösterilir, öğe gizlenmez. |
| `kirp` | (İsteğe bağlı) görselin karta yerleşimi: yoksa ya da `"yok"` → görsel **kırpılmadan bütün** gösterilir (varsayılan); `"ust"` / `"orta"` / `"alt"` → görsel alanını doldurur, fazlası o hizadan kırpılır (üst kısmı / ortası / alt kısmı görünür). Geçersiz değer → varsayılan (öğe yine gösterilir). Düz değer ya da dil sözlüğü (ör. `{"tr": "alt", "en": "ust"}`). |
| `video` | (İsteğe bağlı) 3-5 sn **sessiz oynanış videosu** `{"dosya": "oyunlarimiz/<ad>.ogv", "sha256", "boyut"}` ya da dil sözlüğü. Yalnız **.ogv (Theora, ses yok)**, en çok **3 MB** (hedef 0,5-1,5 MB, 540 px genişlik, 30 fps, dikey). Kartta görselin yerinde, aynı `kirp` kuralı ve aynı yuvarlak köşelerle döngüde oynar; yalnız ekrandaki kartınki oynar (kaydırınca önceki durur). Yoksa / bozuksa / oynatılamazsa görsel gösterilir, öğe gizlenmez. Gerçek oynanış kaydından kesilir (sinematik / menü / satın alma ekranı değil). |

**Durum değerleri**
- `yayinda` → kartta **"İndir"** düğmesi; "İndir"e ya da kartın görseline dokununca
  `https://apps.apple.com/app/id<app_store_id>` açılır (`app_store_id` boşsa "Yakında" gibi davranır).
- `yakinda` → görünür, dokunulamaz, kartta soluk **"Yakında"** yazar.
- `gizli` → hiç görünmez (oyunu listeden geçici kaldırmak için).
- Bağ-Daş'ın kendi kimliği (`6841696549`) yazılsa bile listede gösterilmez.
- Bozuk öğe (eksik alan, yanlış tip, ikonu inmeyen) tek başına atlanır; diğerleri görünür. İnternet yoksa oyun son
  indirdiği listeyi, ikonları, görselleri ve videoları kullanır.

**Yeni oyun eklemek**
1. Oyunun 1024 px uygulama ikonunu 256×256 PNG'ye küçült (Claude yapar: köşeler iPhone ikonu gibi yuvarlatılır),
   `oyunlarimiz/<ad>.png` olarak bu depoya koy.
2. Oyunun ilk mağaza ekran görüntüsünü (her dil için) 540 px genişliğe küçültüp JPG (~%82) yap:
   `oyunlarimiz/<ad>_tr.jpg`, `oyunlarimiz/<ad>_en.jpg` (iki dilde aynıysa tek dosya, düz kayıt).
   (İsteğe bağlı) oynanış videosu: telefon ekran kaydından 3-5 sn oyun alanı kesiti, sessiz Theora:
   `ffmpeg -ss <başlangıç> -i kayit.mp4 -t 4.5 -an -vf "crop=...,scale=540:-2,fps=30" -c:v libtheora -q:v 7 oyunlarimiz/<ad>.ogv`.
3. Her dosyanın `sha256` ve `boyut`unu hesapla: `shasum -a 256 oyunlarimiz/<dosya>` ve `stat -f%z oyunlarimiz/<dosya>`.
4. `oyunlarimiz` listesine yeni öğeyi ekle (`durum`: henüz çıkmadıysa `"yakinda"`), `icerik_surumu`'nu 1 artır.
5. GitHub Desktop ile commit + push (dosyalar ve `icerik.json` birlikte).

**Yayın günü ("yakinda" → "yayinda")**
1. Oyun App Store'da yayına girdikten sonra öğenin `durum`unu `"yayinda"` yap; `app_store_id`'nin (dil sözlüğüyse
   her dilin) doğru olduğundan emin ol (App Store Connect > Uygulama Bilgileri > Apple Kimliği).
2. `icerik_surumu`'nu 1 artır, commit + push. Oyuncular bir sonraki açılışta "İndir" düğmesini görür.

**Ölçüm (Firestore `tanitim_olaylari`, yerleşim `liste`, tanıtım `oyunlarimiz`)**: sayfa açılışı bir kez
(`tanitim_goster`, hedef `sayfa`); her kart o açılışta ilk kez göründüğünde bir kez (`tanitim_goster`, hedef = kimlik);
dokunuş (`tanitim_dokun`, hedef = kimlik).
