# ROTA TÜRKİYE – PROJE BİLGİ DOSYASI

## 1. Projenin Amacı
Rota Türkiye, Türkiye'nin 81 ilindeki seçilmiş turistik yerleri tanıtmak ve kullanıcıların yeni gezi rotaları keşfetmesini sağlamak amacıyla hazırlanmış bir web uygulamasıdır.

## 2. Hedef Kitle
- Türkiye'de gezilecek yerler arayan kişiler
- Turistik ve tarihî mekânları keşfetmek isteyenler
- Gezi planı hazırlayan öğrenciler ve gezginler
- Türkiye'nin doğal ve kültürel zenginliklerini tanımak isteyenler

## 3. Uygulamanın Bölümleri
- Ana sayfa ve öne çıkan destinasyonlar
- Türkiye'nin yedi coğrafi bölgesi
- Şehir ve turistik yer listeleri
- Turistik yerlerin açıklama ve fotoğrafları
- Şehir, bölge ve gezi türüne göre arama ve filtreleme
- Ziyaretçi yorumları
- Supabase üzerinden yorumların kaydedilmesi ve listelenmesi

## 4. İçerik Kategorileri\nİlk içerik kataloğunda 81 ilin her birinden en az iki örnek destinasyon yer alır. Bu liste kapsamlı bir başlangıç rehberidir; Türkiye'deki bütün turistik noktaların eksiksiz listesi olduğu iddia edilmez.\n
- Tarihî ve kültürel yerler
- Doğal güzellikler
- Müzeler ve antik kentler
- Plajlar ve sahil bölgeleri
- Yaylalar ve millî parklar

## 5. Tasarım ve Kullanıcı Deneyimi
Modern, sade, fotoğraf odaklı ve mobil uyumlu tasarım. Renk paleti krem, lacivert/yeşil ve toprak tonlarından oluşur.

## 6. Veri Tabanı
Supabase üzerinde `gezi_yorumlari` tablosu oluşturulur. Alanlar: `id`, `yer_adi`, `kullanici_rumuzu`, `yorum`, `created_at`. Kullanıcılar rumuz ve yorum bilgisi ekleyebilir; ziyaretçiler kayıtlı yorumları okuyabilir.

## 7. Teknik Gereksinimler
HTML, CSS, JavaScript, Supabase JavaScript CDN ve GitHub Pages.

## 8. Güvenlik ve Gizlilik
- Yalnızca Supabase Publishable Key istemci tarafında kullanılır.
- Secret key istemci tarafına veya GitHub deposuna konulmaz.
- RLS etkin tutulur; yalnızca gerekli okuma ve ekleme izinleri verilir.
- Gerçek kişisel veri istenmez.
- Kullanıcı tarafından girilen metinler DOM'a `textContent` ile eklenir.

## 9. Uygulamada Olmayacaklar
- Gerçek kimlik bilgilerinin toplanması
- Gerçek zamanlı rezervasyon ve ödeme sistemi
- Doğrulanmamış turistik fiyat ve saat bilgileri
- Özel mesajlaşma

## 10. Projenin Hedefi
Türkiye'nin farklı bölgelerindeki turistik yerleri tek platformda bir araya getiren, kullanımı kolay, mobil uyumlu ve Supabase destekli bir gezi rehberi geliştirmek.
