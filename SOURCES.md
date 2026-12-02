# İkra Oku — Veri Kaynakları

## Bakara 151–200

- Arapça metin: Tanzil Quran Text'in Simple (İmlaî) yazımı; GitHub aynası: tezcane/data-quran, `ayah-text/simple.json`.
  https://github.com/tezcane/data-quran/blob/master/ayah-text/simple.json
- Kaynak depo açıklamasına göre Simple metin Tanzil'den alınmıştır; ayet metinleri değiştirilmeden kullanılmıştır.
- Tanzil metinleri için kaynak ve lisans bilgisi: https://tanzil.net/docs/terms
- Gerekli atıf: Tanzil Quran Text — Copyright © 2007–2024 Tanzil Project; Creative Commons Attribution 3.0 (CC BY 3.0). Kaynak bildirimi bu dosyada korunur.
- Türkçe meal: Damarcreative/QuranAPI, `surah/2/tr-diyanet.json`.
  https://github.com/Damarcreative/QuranAPI/blob/main/surah/2/tr-diyanet.json

Arapça metin, önceki 1–50 ayet dosyasında kullanılan modern/İmlaî yazım ailesiyle uyumlu Simple yazımından alınmıştır. Uthmani yazımdaki küçük üst simge harfler ve özel Mushaf işaretleri bu dosyaya karıştırılmamıştır. Kaynak metin elle harekelenmemiş veya elle düzeltilmemiştir.

Uygulama çalışma sırasında kaynak depoya API isteği göndermez; kendi deposundaki JSON dosyasını okur.

## Araştırma içeriği

Ayet analizleri, Arapça metin ve mealden ayrı olarak kaynaklandırılacak. Nüzul sebebi, kronoloji, etimoloji ve tasavvufi yorum gibi alanlarda kaynak desteği olmayan iddialar kesin bilgi olarak yazılmayacaktır.

## Medine Mushafı – Hafs Smart (ayet düzeyinde görüntüleme)

- Kaynak: King Fahd Glorious Quran Printing Complex verisini temel alan KFGQPC veri deposu.
- Veri dosyası: `hafs-smart/data/hafs_smart_v8.json` (sure/ayet numarası ve `aya_text` alanları).
- Yazı tipi: `hafs-smart/font/hafssmart.8.woff2` (KFGQPC Hafs Smart v8).
- Bu font, ayet düzeyinde metin gösterimi içindir; tam Mushaf sayfa düzeni değildir.
- Yazı tipi, kaynak deponun sabitlenmiş sürümünden CDN üzerinden yüklenir; uygulama deposunda font ikili dosyası kopyalanmaz. Font yüklenemezse ayet JSON’undaki Unicode yedek metin gösterilir.
- Kaynak depo: https://github.com/ibnhazm/KFGQPC
- Asıl kurum: https://qurancomplex.gov.sa/en/techquran/dev/