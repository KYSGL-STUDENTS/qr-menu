# QR Menü — Proje Tanımı

> Bu doküman grubun ortak çalışmasıdır. Her bölümü bir kişi yazar, herkes hepsini okur.
> Kendi bölümünü yazmadan önce `main`'i pull et, kendi branch'inde çalış, pull request ile ekle.

## 1. Proje nedir, kim kullanacak?
_Yazan: Berat (Issue #10)_

## 2. Müşteri tarafı: ekranlar ve kullanım akışı
_Yazan: Aleyna (Issue #11)_
# Müşteri QR Kodu Okuttuğunda Ekranda Ne Açılır?
Müşteri, masadaki QR kodu telefonunda okuttuğunda restoranın menü sayfasını açmış olur.Bu sayfada restoranın adı,menü kategorileri,ürünün fotoğrafları,ürün adları, fiyatları ve açıklamaları gösterilir.Müşteri istediği ürünü seçerek inceleyebilir.
# Bu İşlem İçin Müşterinin Uygulama İndirmesi Gerekir Mi? 
Hayır, müşterinin ayrıca bir uygulama indirmesine gerek yoktur.
## Neden?
Çünkü müşteri QR kodu okuttuğunda direkt olarak restoranın internet üzerindeki menü bağlantısını açmış olur. Müşteri safari veya Chrome gibi tarayıcıları kullanarak menüyü görüntüleyebilir. Bu sayede uygulama indirmesine de gerek kalmadan kolay ve hızlıca menüye erişebilir.
# Telefondan İncelediğim QR Menüler
## Hangi Ekranlar Var?/Kategoriler Nasıl Gösteriliyor?/Ürüne Dokununca Ne Oluyor?
### NOCK COFFEE
QR kod okutulduktan sonra işletmenin dijital menü sayfası açıldı. Ekranda "T"üm kategoriler" başlığı altında menü kategorileri listelenir.Sayfanın üst kısmında "arama,hakkımızda ve garson çağır butonları" bulunmaktadır.Yatay kategori şeridi ve urun kartların "ekle" butonu yer alır.Ürüne dokunluduğunda açılan panelde ürün adı ,fiyatı, -/+ adet seçme var bazı ürünlerde görsel ve açıklama eksik
### BECEREN RESTAURANT
QR menü ile giriş yaptıktan sonra ekranda "sofrada neler var?/ Güncel menü aç" alanı rezervasyon kategoriler "kahvaltı,Bursa kebabı ,ızgaralar ve Bursa mutfağı" ve öne çıkan yemek gorselleri mevcuttur.Altta form,yol tarifi ve whatsapp'tan yaz yonlendirmeleri bulunur.Ara kutusu yatay kategori şeridi yer alır ürüne dokunulduğunda detay ekranı açılır büuük görsel, ürün adı,fiyat ve paylaş butonu vardır bu örnekte açıklama ve alerjen metni sepete ekleme bulunmamaktadır.
# Bir Menüde Bir Ürün İçin Müşteriye Hangi Bilgiler Gösterilmeli?
Bir ürün için müşteriye ürün adı,fotoğrafı,fiyatı,açıklaması,içindekiler,alerjen bilgiler,porsiyon miktarı ve kalori bilgisi gösterilmelidir.Ayrıca ürünün farklı boyut ve ekstra malzeme seçenekleri bulunuyorsa bunlarda belirtilmelidir.Böylece müşteri ürün hakkında yeterli bilgi alarak seçim yapalibir.
# Sepet Nasıl Çalışmalı?
Sepet, müşterinin seçtiği ürünleri görüntüleyebildiği ,düzenleyebildiği bir bölüm olmalı.Müşteri istediği ürünü sepete ekleyebilmeli ,aynı üründen birden fazla eklediğinde ürün adedi artmalı iatemediği ürünü sepetten çıkarabilmeli ve ürün adetlerini değiştirebilmelidir.
# Aynı Üründen 2 Adet Eklendiğinde Ne Olur?
Müşteri aynı üründen tekrar ekledğinde sepetteki ürün adedi 1 artmalı,ürün ayrı bir satır olarak değil mevcut ürün miktarı olark eklenmelidir.Ürün adedine göre toplam fiyatta yeniden güncellenmelidir.
# Ürün Nasıl Çıkartılır?
Müşteri, sepetinde bulunan istemediği ürünün yanında bulunan sil veya çöp kutusu butonuna baasarak ürünü sepetten çıkartabilir.
# Toplam Fiyat Ne Zaman Güncellenir?
Sepete yeni ürün eklendiğinde,ürün çıkarıldığında veya ürün adedi değiştirildiğinde toplam fiyat otomatik olarak güncellenmelidir.Böylece müşteri sepetindeki ürünlerin güncel toplam tutarını her zaman görebilir.
# Müşteri Sayfayı Kapatıp Tekrar Açarsa Sepeti Duruyor Olmalı Mı? Neden?
Evet, sepet aynı şekilde kalmalıdır. Müşteri sayfayı kapatıp tekrar açtığında daha önce seçtiği ürünleri,ürün adetleri ve toplam fiyatı görebilmelidir. Böylece yanlışlıkla bile sayfadan çıkması durumunda seçimlerini kaybetmez ve menüyü kullanmaya devam edebilir.
# Müşteri Kullanım Akışı
- Müşteri masadaki QRkodu telefonuyla okutur.
- QR kod açıldığında dişital menü sayfasına yönlendirilir.
- Ana menü ekranında restoranın kategorilerini görür.
- ilgilendiği kategoriye çıklar.
- Kategori içerisindeki ürünleri inceler.
- Ürüne tıklayarak ürün detaylarını,açıklamasını,fiyatını görür.g
- İstediği ürünü sepete ekler.
- Başka ürün ekleek isterse menüye dönerek alışverişe devam eder.
- Sepeti açarak eklediği ürünleri, adetlerini kontrol eder.
- Ürün ekleyip çıkarabilir veya ürün adetini değiştirebilir.
- Sepette ödemesi gereken toplam tutarı görür.
! [Musteri Ekranları wireframe](görseller/musteri-ekranı-wireframe.jpg)

## 3. Restoran tarafı: yönetim paneli ekranları ve kullanım akışı
_Yazan: Miraç (Issue #12)_

## 4. Tutulacak veriler
_Yazan: İkbal (Issue #13)_

## 5. v1'de olmayacaklar
- Sipariş verme (sepet sadece toplam fiyatı gösterir, sipariş gönderilmez)
- Şube desteği
- Online ödeme

## 6. Açık sorular
_Herkes ekleyebilir: cevabını bilmediğimiz, Berk'e ya da restorana soracağımız şeyler._
