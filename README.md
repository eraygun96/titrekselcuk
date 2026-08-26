# 101 · Skor Tahtası

Okey taşlarıyla oynanan "101 (Yüzbir)" oyunu için mobil skor tahtası. Tek dosyalık, sunucusuz bir web uygulaması — veriler tarayıcının `localStorage`'ında tutulur.

## Özellikler

- 4 veya 5 oyunculu parti kurulumu, oyuncu listesi yönetimi
- Ayarlanabilir bitiş puanı (10-100 arası, wheel picker ile)
- Canlı sıralama: parti sayısı, ortalama puan, trend, Monte Carlo simülasyonuyla hesaplanan "lider olma ihtimali"
- Ayrı bir "Tabela" hesaplayıcısı (8 partilik ham puan + ceza varyantı)
- Oyun içi olaylar: seriler, kuraklıklar, comeback/çöküş gibi durumlar için kalıcı bildirim listesi
- Geçmiş partiler ve tamamlanmış oyunlar listesi

## Kullanım

`index.html` dosyasını bir tarayıcıda açmak yeterli — kurulum veya derleme adımı yok.

GitHub Pages ile yayınlamak için: Settings → Pages → Branch olarak `main` seçilip kaydedilir.
