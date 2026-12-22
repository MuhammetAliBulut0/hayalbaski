# Hayalbaskı

Fotoğraflarını, notlarını ve stickerlarını bir hayal panosuna (vision board) dönüştüren web uygulaması.

## Özellikler

- **4 stil:** Riso baskı, kolaj, mantar pano ve vintage
- **Akıllı yerleşim:** Fotoğraflar boşluksuz dizilir. "Tam boyut" seçilen fotoğraf kırpılmaz, diğer parçalar ona göre yerleşir.
- **Kırpma ekranı:** Fotoğrafa çift dokunarak açılır. Sürükleyerek kaydırma, iki parmakla ya da tekerlekle yakınlaştırma yapılır.
- **Parlat:** En çok istenen fotoğraflar büyür ve ışıltılı çerçeve alır.
- **32 sticker ve 12 yazı stili:** Neon, kurdele, etiket makinesi, retro 3D, gazete kesiği, yapışkan not ve daha fazlası. Hepsi taşınabilir, büyütülebilir ve döndürülebilir.
- **Not kartları:** Panonun düzenine yerleşir ve boşlukları doldurur.
- **Renkler:** Stickerlarda, yazılarda, not kartlarında, mürekkeplerde ve pano arka planında istenen her renk seçilebilir.
- **Boyutlar:** Story (9:16), gönderi (4:5) ve yatay (16:9)
- **Geri al:** Son 50 değişiklik geri alınabilir.
- **Editör düzeni:** Pano hep ekranda kalır. Bilgisayarda araçlar yanda, telefonda altta sekmelerde durur.

## Gizlilik

Hiçbir kişisel veri toplanmaz. Fotoğraflar ve yazılar yalnızca kullanıcının tarayıcısında işlenir, sunucuya yüklenmez. Çerez, analiz aracı ya da üçüncü taraf istek yoktur: yazı tipleri de `fonts/` klasöründen yüklenir. Ayrıntılar sitedeki KVKK aydınlatma metnindedir.

## Çalıştırma

Derleme adımı yoktur, tek bir statik sayfadır.

- **Yerelde:** `python3 -m http.server` çalıştırıp `http://localhost:8000` adresini aç. Yazı tiplerinin yüklenmesi için dosyayı doğrudan çift tıklayarak değil, bir sunucu üzerinden açmak gerekir.
- **Firebase Hosting:** `npm install -g firebase-tools`, `firebase login`, ardından `firebase deploy`. Proje kimliği `.firebaserc` dosyasında.
- **Vercel:** Repoyu içe aktar, framework olarak "Other" seç ve ayarları değiştirmeden dağıt. (Not: vercel.app adresleri Türkiye'de zaman zaman erişime kapanabiliyor.)

## Yazı tipleri

Archivo Black, Space Mono, DM Serif Display ve Caveat (SIL Open Font License), [Fontsource](https://fontsource.org) paketlerinden alındı.

---

Muhammet Ali Bulut
