RABİ MOBİLYA – PRES TAKİP (PWA) – KURULUM
Dosyalar: index.html, sw.js, manifest.json, icon.svg, icon-192.png, icon-512.png (hepsi aynı klasörde).

1) Ücretsiz HTTPS barındırma (bir kez internet gerekir): klasörü GitHub Pages / Netlify Drop / Cloudflare Pages'e yükle.
2) Android Chrome'da adresi aç > ⋮ menü > "Ana ekrana ekle / Uygulamayı yükle". Sonra internetsiz de çalışır.
3) Ayarlar > "Bildirimi aç" ile izin ver.
Not: Yerel dosya (file://) olarak açılırsa çalışır ama çevrimdışı önbellek/kurulum ve bildirim çalışmaz.

PRES KURALLARI (sürüm 2):
- Makineler: RIBEX ROBO, WEMHÖNER, KOCAYUSUF. KOCAYUSUF tablası daha büyüktür; pres hesabı WEMHÖNER ile aynıdır.
- Kapak boyutları 210, 180, 162, 134. Farklı model ve boyutlar aynı preste toplanır. 3 kapak = 1 pres. Artan kapak aynı makinede sonraki girişe devreder.
- Portmanto eni geniştir: 2 adet = 1 pres. Kapakla aynı göze karışmaz.
- WEMHÖNER ve KOCAYUSUF boş göze çekmece veya küçük kapak alır. Dolgu ek pres açmaz; açık kapak presini kapatabilir. RIBEX ROBO dolgu almaz.
- Çift kişide ikinci çalışanın adı zorunludur. Çift üretim ikiye bölünmez.

BİLDİRİM: Uygulama açıkken/arka planda canlıyken 19:55, 22:25, 01:25, 03:55'te (ayarlanabilir), o blokta kayıt YOKSA bildirir. Aynı blok için günde bir kez. Uygulama tamamen kapalıyken Chrome PWA bildirim gönderemez; bunun için Capacitor + Yerel Bildirimler ile Android uygulaması gerekir (bu sürümde YOK).
YEDEK: Ayarlar > JSON yedek al / Yedekten geri yükle / CSV. Tarayıcı verisini temizlemek kayıtları silebilir.
