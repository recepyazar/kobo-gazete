# Kobo Gazete

Her sabah kendi gazeteni üretir: seçtiğin RSS akışlarını toplar, istersen Claude ile
özetler, EPUB yapar ve KOReader'dan indirebileceğin bir katalog olarak yayınlar.
Sunucu gerekmez, GitHub Actions ve GitHub Pages üzerinde çalışır.

*Builds a daily EPUB newspaper from RSS feeds and serves it to KOReader over OPDS.
Runs entirely on GitHub Actions and Pages. The interface and prompts are in Turkish.*

## Kendi gazeteni kur

1. Bu sayfada **Use this template > Create a new repository**. Ücretsiz GitHub
   planında Pages için reponun **public** olması gerekir.
2. Yeni repoda **Settings > Pages > Source: GitHub Actions**.
3. `config.yaml` dosyasını düzenle: bölümler, kaynaklar, başlık.
4. **Actions > Sabah Gazetesi > Run workflow** ile ilk sayıyı bas. Sonrası her sabah
   otomatik (gece 02:17-06:17 arası üç deneme; GitHub gecikebilir).

### İsteğe bağlı: Claude ile özet

Claude aboneliğin varsa API anahtarı gerekmez. Bilgisayarında `claude setup-token` çalıştır,
çıkan anahtarı **Settings > Secrets and variables > Actions** altına
`CLAUDE_CODE_OAUTH_TOKEN` adıyla ekle. Kullanım abonelik limitinden düşer, anahtar bir yıl
geçerlidir. Anahtar yoksa ya da limit dolmuşsa gazete özetsiz basılır. Anahtarı hiçbir
dosyaya yazma.

## E-kitap okuyucudan erişim

Cihazda [KOReader](https://github.com/koreader/koreader) kurulu olmalı.
Büyüteç menüsü > OPDS catalog > yeni katalog ekle:

    https://KULLANICI.github.io/REPO/katalog.xml

Sonraki sabahlar Wi-Fi'ı aç, katalogdan o günün sayısını indir.

## Bilgisayarda deneme

    pip install -r requirements.txt
    python gazete.py --ai-yok

## Bilmen gerekenler

- Gazetenin adresi ve public repodaki `config.yaml` herkese açıktır.
- Özetler yalnızca RSS'teki kısa metinden çıkar ve hatalı olabilir; önemli haberi
  kaynağından doğrula.
- Actions kaydında `!` ile başlayan satırlar okunamayan kaynakları gösterir.
- Public repoda 60 gün hareket olmazsa GitHub zamanlamayı durdurur; Actions
  sayfasından yeniden açılır.
- Kaynak eklerken sitenin RSS kullanım koşullarına bak.

## Lisans

MIT
