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
| `puan_esikleri` | `[15, 40, 80]` | puan penceresinin istendiği bölümler (3 artan sayı) |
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
