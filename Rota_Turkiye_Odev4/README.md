# Rota Türkiye

Türkiye'nin 81 ilinden seçilmiş turistik yerleri keşfetmek için hazırlanmış mobil uyumlu gezi rehberi.

## Özellikler
- 81 ilin tamamından en az iki seçilmiş destinasyon (toplam 162 kayıt)\n- 7 coğrafi bölge filtresi ve şehir filtresi
- Şehir, bölge ve gezi türüne göre arama/filtreleme
- Destinasyon detay penceresi
- Supabase üzerinden ziyaretçi yorumu ekleme ve listeleme
- Mobil uyumlu tasarım

## Kurulum
1. Dosyaları bir klasöre çıkar.
2. Supabase projesinde `supabase.sql` dosyasındaki SQL komutlarını çalıştır.
3. `script.js` içindeki `SUPABASE_URL` ve `SUPABASE_KEY` alanlarına kendi Project URL ve Publishable Key bilgilerini ekle.
4. `index.html` dosyasını Live Server ile açarak test et.
5. Dosyaları GitHub deposuna yükle.
6. GitHub deposunda Settings → Pages → Deploy from a branch → `main` ve `/ (root)` seçerek yayınla.

## Güvenlik
Yalnızca Publishable Key kullanılır. Secret/service_role anahtarını tarayıcı koduna veya GitHub'a koyma. RLS açık tutulmalıdır.

## Canlı site
[GitHub Pages bağlantısı yayınlandıktan sonra buraya eklenecek.]

## Yapay zekâ kullanım beyanı
Projenin planlama, kod taslağı ve hata ayıklama aşamalarında ChatGPT'den destek alınmıştır. Kodlar proje sahibi tarafından kontrol edilip test edilerek düzenlenecektir.

## Ekran görüntüleri
`screenshots/` klasörüne masaüstü görünümü, 390 px telefon görünümü ve Supabase kayıt ekranı eklenecektir.
\n## İçerik kaynağı notu\n81 il kapsamı ve içerik kategorileri için Kültür ve Turizm Bakanlığının Türkiye Kültür Portalı referans alınmıştır: https://www.kulturportali.gov.tr/\nListelenen noktalar seçilmiş örneklerdir; tüm turistik noktaların eksiksiz envanteri değildir.\n

### Fotoğraflar
Gezi kartları, her destinasyon için ayrı arama yaparak Wikimedia Commons üzerinden fotoğraf yükler. Fotoğraf kaynağı bağlantısı kartın üzerinde görünür. Fotoğrafların yüklenmesi için internet bağlantısı gerekir. İlgili yer için uygun görsel bulunamazsa başka bir yerin fotoğrafı kullanılmaz; bunun yerine nötr bir görsel alanı gösterilir.


## Açıklamalar ve bilgi kaynakları

Gezi noktalarının açıklamaları genişletilerek tarihî dönem, mimari özellik, kültürel önem veya doğal oluşum bilgileri eklendi. Bazı daha az belgelenmiş noktalar için açıklamalar genel tanıtım düzeyindedir; ziyaret öncesinde güncel ve ayrıntılı bilgi için [Türkiye Kültür Portalı](https://www.kulturportali.gov.tr/) ve [Kültür Varlıkları ve Müzeler Genel Müdürlüğü](https://muze.gov.tr/) kayıtları kontrol edilmelidir.


### Fotoğraf arama ve yedekleme
Gezi noktalarının fotoğrafları Wikimedia Commons üzerinden yer adına göre aranır.
Bazı bilinen noktalar için doğrulanmış görsel yedekleri de tanımlanmıştır.
Fotoğrafların yüklenebilmesi için internet bağlantısı gerekir. Görsel kaynakları
kart üzerindeki kaynak bağlantısından açılabilir. Wikimedia Commons fotoğrafları
kendi lisans koşullarına tabidir.
