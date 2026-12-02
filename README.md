# Yakamoz — Güncellemesiz Canlı İçerik (Remote Content) Rehberi

Yakamoz, açılışta arka planda şu adresteki JSON paketini okur (aylık **$0** · GitHub Pages):
`https://kakmese.github.io/yakamoz-content/v1/manifest.json`

## App Store / Google Play Onayı Beklemeden Neler Ekleyebilirsin?
1. **Yeni Takım Eşyaları (`catalog`):** Kamış (`rod`), makara (`reel`), misina (`line`), şamandıra/kurşun (`float`), iğne (`hook`), buzluk (`cooler`), çanta (`bag`), yuva (`holder`), motor (`motor`), yöntem (`method`).
   - 3B modeller `look` renk/desen parametrelerinden otomatik üretilir; ekstra uygulama güncellemesi gerekmez.
2. **Yeni Kıyafet & Tekne Süsleri (`cosmetics`):** Şapka, gözlük, kıyafet takımı, kafa feneri, nazarlık, fener, özel yem/buzluk paketleri.
3. **Yeni Balık Türleri (`fish`):** İstersen mevcut siluet + `tint` ile, istersen `v1/assets/fish/<ad>.webp` dosyası koyup `imgUrl` vererek!
4. **Yeni Görevler (`quests`) ve Temalı Setler (`bundles`).**
5. **Canlı Etkinlikler & İndirim Kampanyaları (`events`):** Tarih aralıklı `+%20 Akçe`, `+%15 XP`, `+1 İnci`, `%15 Dükkân İndirimi` — tarih bitince otomatik kapanır.
6. **Hediye / Promosyon Kodları (`giftCodes`):** Sosyal medyada paylaş (örn. `YAKAMOZ2026`); oyuncular **Ayarlar → Kayıt → Hediye Kodu** alanına yazınca tek seferlik ödül kazanır.
7. **8 Dil Çevirisi (`i18n`):** Eklediğin her yeni eşya/balık/etkinlik adını `en, de, es, fr, pt, ru, ja` olarak yazabilirsin.

## Nasıl Yayınlanır? (30 Saniye)
1. `v1/manifest.json` dosyasını düzenle (örnekler `v1/ORNEK-YENI-ESYA.json` içinde).
2. `"version"` numarasını bir artır (ör. `"1.0.0"` → `"1.0.1"`).
3. GitHub'da `kakmese/yakamoz-content` deposuna kaydet/push yap (web arayüzünden bile düzenlenebilir!).
4. 1–2 dakika içinde tüm iOS ve Android oyuncuları oyunu açtığında yeni içerik otomatik iner (internet yoksa eski önbellekle sorunsuz çalışmaya devam eder).
