# kartmanya-data

[KartManya](https://play.google.com/store/apps/details?id=com.ferdizarifoglu.kartmanya) oyunlarının soru ve kelimeleri. Uygulama yeni içeriği buradan indirir.

| Dosya | Oyun |
|---|---|
| `oyun/yasak_kelime.json` | Yasak Kelime |
| `oyun/dogruluk_cesaret.json` | Doğruluk mu Cesaret mi |
| `oyun/bilgi.json` | Bilgi Düellosu |
| `oyun/kampus_fethi.json` | Kampüs Fethi |
| `oyun/kelimeler.json` | Kelime Avı (beş harfli kelimeler ve ipuçları) |
| `oyun/birlestir.json` | Kelime Birleştirme (bölümler) |

Her dosyanın on beş dili vardır: sonu eksiz olan Türkçe; `_en`, `_de`, `_es`, `_fr`, `_it`, `_pt`, `_ru`, `_id`, `_az`, `_uk`, `_pl`, `_nl`, `_ro`, `_ar` ötekilerdir.

## Soru eklemek

1. İlgili dosyaya aynı biçimde yeni satırı ekle.
2. Dosyanın başındaki `"surum"` sayısını **bir artır**. Sayı artmazsa uygulama dosyayı yeni saymaz.
3. Kaydet (commit). Telefonlar günde en fazla bir kez bakar.

Bozuk bir dosya uygulamayı bozmaz; telefon elindeki son sağlam içerikle devam eder.

## Biçimler

- `bilgi.json`: `id`, `k` kategori, `s` soru, `c` dört seçenek, `d` doğru seçeneğin sırası (0-3)
- `kampus_fethi.json`: yukarıdakilere ek olarak `z` zorluk (1-3) ve `a` kısa açıklama
- `yasak_kelime.json`: `k` kelime, `y` yasak kelimeler (en az 3), `z` zorluk
- `dogruluk_cesaret.json`: `id`, `tur` (`DOGRULUK` / `CESARET`), `mod`, `metin`
- `kelimeler.json`: büyük harfle, beş harfli `kelimeler`; `ipuclari` içinde "tür|açıklama"
- `birlestir.json`: `h` harfler, `k` bulmacadaki kelimeler (kelime, satır, sütun, yön), `b` ek kelimeler

[Gizlilik politikası](GIZLILIK.md) · © Rahan Yazılım
