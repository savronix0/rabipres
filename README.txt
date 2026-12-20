RABİ MOBİLYA – PRES TAKİP (PWA) – KURULUM
Dosyalar: index.html, sw.js, manifest.json, icon.svg, icon-192.png, icon-512.png (hepsi aynı klasörde).

1) Ücretsiz HTTPS barındırma (bir kez internet gerekir): klasörü GitHub Pages / Netlify Drop / Cloudflare Pages'e yükle.
2) Android Chrome'da adresi aç > ⋮ menü > "Ana ekrana ekle / Uygulamayı yükle". Sonra internetsiz de çalışır.
3) Ayarlar > "Bildirimi aç" ile izin ver.
Not: Yerel dosya (file://) olarak açılırsa çalışır ama çevrimdışı önbellek/kurulum ve bildirim çalışmaz.

BİLDİRİM: Uygulama açıkken/arka planda canlıyken 19:55, 22:25, 01:25, 03:55'te (ayarlanabilir), o blokta kayıt YOKSA bildirir. Aynı blok için günde bir kez. Uygulama tamamen kapalıyken Chrome PWA bildirim gönderemez; bunun için Capacitor + Yerel Bildirimler ile Android uygulaması gerekir (bu sürümde YOK).
YEDEK: Ayarlar > JSON yedek al / Yedekten geri yükle / CSV. Tarayıcı verisini temizlemek kayıtları silebilir.
