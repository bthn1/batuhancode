# BatuhanCode

BatuhanCode, tarayıcıda çalışan Arduino Uno odaklı bir devre kurma ve temel kod davranışı simülatörüdür.

## Çalıştırma
GitHub Pages'i etkinleştirmek için repository **Settings → Pages → Deploy from a branch → main → /(root)** seçeneğini kullanın. Ardından site `https://bthn1.github.io/batuhancode/` adresinde yayınlanır.

## Şu anki prototip
- Arduino Uno kartı ve pin noktaları
- LED, 220 Ω direnç, buton, potansiyometre, buzzer ve RGB LED yerleştirme
- Parçaları sürükleyerek taşıma ve pinler arasında kablo çizme
- Projeyi JSON olarak kaydetme ve tekrar açma
- Temel kod yorumlayıcısı: `pinMode`, `digitalWrite`, `digitalRead`, `analogRead`, `delay`, `Serial.begin`, `Serial.print/println`, `tone`, `noTone`

## Önemli teknik sınır
Bu sürüm Arduino C++ derleyicisi veya ATmega328P devre düzeyinde emülatör değildir. Kod alanı listelenen temel komutları yorumlayarak görsel durum üretir. Zamanlayıcılar, elektriksel kurallar, tüm Arduino kütüphaneleri ve gerçek donanım davranışı henüz modellenmez. Bir bileşen yalnızca arayüzde bulunuyor diye gerçekçi olarak simüle edildiği varsayılmamalıdır.

## Geliştirme yol haritası
1. Devre bağlantı kurallarını ve elektriksel doğrulamayı eklemek.
2. Gerçek AVR8js tabanlı ATmega328P emülasyonu ve doğrulanmış Arduino derleme hattı kurmak.
3. Her parça için otomatik testler ve destek matrisi eklemek.
4. Seri monitör, zamanlama ve proje dışa aktarma akışını genişletmek.

Katkılar ve hata bildirimleri memnuniyetle karşılanır.
