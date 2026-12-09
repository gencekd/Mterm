FOREST / ARCHITECTURE — META QUEST 3 / WEBXR

KURULUM (GitHub Pages)
1. ZIP'i bilgisayarında aç.
2. GitHub'da bir repository oluştur. ZIP içindeki dosyaların tamamını repository ana dizinine yükle (ZIP dosyasını değil).
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. GitHub Pages tarafından verilen HTTPS adresini Meta Quest Browser'da aç.
5. Explore in VR > Enter VR. Gözlük izin isterse onayla.

KONTROLLER
- Quest: Sol joystick ile hareket, sağ joystick yatay ekseni ile 30 derece dönüş. Sağ joystick dikey ekseni de ileri/geri hareket sağlar.
- El takibi: Bir menü öğesine işaret edip pinch ile seç. Menü dışında pinch'i basılı tutarak baktığın yatay yönde ilerle; bırakınca dur. Quest sisteminde el takibi etkin olmalı.
- VR içindeki üç nokta: rota A/B/C/direct, hız 0.75/1.5/2.5 m/s, başlangıç, VR'dan çıkış.
- Masaüstü: WASD / ok tuşları; fareyle sürükleyerek bakış. Overview düğmesi üstten görünüm sağlar.
- Research bağlantısı: orijinal 21 sayfalık sunum ve interaktif 2B analizler.

VERİ VE SINIRLAR
- 4.420 kayıt, 2010 tarihli 100 x 100 m alt parsel. Yerel x/y konumları ve mevcut DBH değerleri korunmuştur.
- 3B yükseklikler, taçlar, eksik DBH için görsel çap, düz zemin ve deck/platform geometresi temsilidir; ölçülmüş 3B orman veya yapım projesi değildir. Geometrik çakışmaların giderildiği iddia edilmez. Doğrudan rota da yalnızca karşılaştırma içindir.
- VR sahnesinde alternatifler orijinal modelin varsayılan buffer=6 değerindeki başlangıç karşılaştırmasına dayanır; interaktif 2B toprak simülasyonu sunumda bulunur ve VR ile canlı eşzamanlı değildir.
- 3B motoru sabit sürüm Three.js 0.170.0 olarak jsDelivr CDN'den yüklenir. İnternet gerekir. WebXR için HTTPS, uyumlu tarayıcı ve cihaz gerekir. Research bölümü harici kaynak bağlantıları dışında tek başına çalışır.
- JavaScript sözdizimi kontrol edilmiştir. Fiziksel Quest 3 cihazında VR/hand tracking testi yapılmamıştır.
