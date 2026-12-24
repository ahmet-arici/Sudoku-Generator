# Çini Sudoku

Çözdükçe çini panosu açılan Türkçe sudoku: https://ahmetarici.tr/Sudoku-Generator/

- Dört zorluk ve günün bulmacası. Her bulmaca tek çözümlüdür ve tahmin yapmadan çözülür.
- Nedenini anlatan ipuçları, notlar, geri alma, otomatik kayıt ve istatistik.
- 1, 2, 4 veya 6 bulmacalık sayfaları çözümleriyle yazdırma.

Zorluk, gereken tekniğe göre belirlenir: Kolay ve Orta tek hücre mantığıyla, Zor kilitli aday ve ikililerle, Uzman üçlüler, X kanadı, XY kanadı ve kılıç balığıyla çözülür.

## Geliştirme

Derleme adımı ve bağımlılık yok. `python -m http.server` ile aç, `npm test` ile testleri çalıştır (Node 22+).
