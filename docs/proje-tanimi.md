# QR Menü — Proje Tanımı

> Bu doküman grubun ortak çalışmasıdır. Her bölümü bir kişi yazar, herkes hepsini okur.
> Kendi bölümünü yazmadan önce `main`'i pull et, kendi branch'inde çalış, pull request ile ekle.

## 1. Proje nedir, kim kullanacak?
_Yazan: Berat (Issue #10)_

## 2. Müşteri tarafı: ekranlar ve kullanım akışı
_Yazan: Aleyna (Issue #11)_

## 3. Restoran tarafı: yönetim paneli ekranları ve kullanım akışı
_Yazan: Mirac (Issue #12)_

### Arastirma kararlari

#### Restoran sisteme nasil katilir?
Restoran sahibi kendi kayit olur.
- Artisi: Her restoran kendi basina katilir, bizim elle hesap acmamiz gerekmez.
- Eksisi: Bir "Kayit ol" ekrani gerekir. Sifre ve sahte kayit gibi konulari da dusunmek gerekir.

#### Restoran sahibi menude neleri degistirmek ister?
- Kategori ekleme, silme ve adini degistirme
- Urun ekleme, silme ve duzenleme
- Fiyat degistirme
- Urune aciklama ve fotograf ekleme
- Kategorilerin ve urunlerin sirasini degistirme
- QR kodunu indirme

#### Urun gecici bitince ne yapilir?
Urun silinir.
- Artisi: Panel basit kalir, "gizli" gibi ekstra bir durum tutmaya gerek kalmaz.
- Eksisi: Urun geri geldiginde fiyat, aciklama ve fotograf bastan girilmelidir. Yanlislikla silmeyi onlemek icin silmeden once "Emin misin?" onay penceresi cikar.

#### Siralama nasil belirlenir?
Restoran sahibi kategorileri ve urunleri yukari/asagi oklari ile siralar. Yeni eklenen kategori ya da urun listenin sonuna girer. Sistem her birinin sira numarasini saklar.

#### QR kodu nereden alinir?
Panelde bir QR ekrani vardir. Sistem restoranin menu adresini QR koda cevirir. Restoran sahibi QR kodunu resim ya da PDF olarak indirir, yazdirir ve masalara koyar.

### Yonetim paneli ekranlari

#### 1. Kayit ol
- Gosterir: Restoran adi, e-posta ve sifre alanlari.
- Yapilabilir: Yeni restoran hesabi acilir.

#### 2. Giris
- Gosterir: E-posta ve sifre alanlari.
- Yapilabilir: Restoran sahibi panele giris yapar.

#### 3. Ana panel
- Gosterir: Restoranin adi ve kategoriler, urunler, QR kodu icin kisayollar.
- Yapilabilir: Diger ekranlara gecilir.

#### 4. Kategori yonetimi
- Gosterir: Kategorilerin sirali listesi.
- Yapilabilir: Kategori eklenir, adi degistirilir, silinir, sirasi degistirilir.

#### 5. Urun yonetimi
- Gosterir: Secilen kategorideki urunlerin listesi (ad ve fiyat).
- Yapilabilir: Urun eklenir, duzenlenir, silinir, sirasi degistirilir.

#### 6. Urun formu
- Gosterir: Ad, fiyat, aciklama ve fotograf alanlari.
- Yapilabilir: Yeni urun kaydedilir ya da var olan urun guncellenir.

#### 7. QR kodu
- Gosterir: Restoranin menu QR kodu.
- Yapilabilir: QR kodu resim ya da PDF olarak indirilir.

### Kullanim akislari

#### (a) Restoran sahibi yeni bir urun ekler
1. Restoran sahibi giris ekraninda e-posta ve sifresini girer.
2. Ana panelde "Urunler" kisayoluna dokunur.
3. Urun yonetimi ekraninda urunun eklenecegi kategoriyi secer.
4. "Urun ekle" dugmesine dokunur.
5. Urun formunda ad, fiyat ve aciklamayi yazar, fotograf secer.
6. "Kaydet" dugmesine dokunur.
7. Urun, kategorinin urun listesinin sonunda gorunur.

#### (b) Restoran sahibi bir urunun fiyatini degistirir
1. Restoran sahibi giris yapar ve ana panelde "Urunler" kisayoluna dokunur.
2. Urun yonetimi ekraninda urunun kategorisini secer.
3. Listeden urunu bulur ve "Duzenle" dugmesine dokunur.
4. Urun formunda fiyat alanini yeni fiyatla degistirir.
5. "Kaydet" dugmesine dokunur.
6. Urun listesine doner ve yeni fiyat gorunur.

### Wireframe: Urun yonetimi ekrani

Asagidaki taslak cizim, restoran sahibinin urunleri yonettigi ekrani gosterir. Ekranda kategoriler, urun adi, fiyat, duzenle ve sil dugmeleri, yukari/asagi siralama oklari ve "Urun Ekle" dugmesi bulunur.

![Urun yonetimi ekrani wireframe](gorseller/urun-yonetimi-wireframe.jpg)


## 4. Tutulacak veriler
_Yazan: İkbal (Issue #13)_
#### 1-Veritabanı nedir? bir Excel tablosuyla benzerliği ve farkı ne?
Veritabanı= Verilerin düzenli bir şekilde saklanması, güvenliliğin sağlanması için kullanılan yapıdır.
-Benzerlik ve farklar:
*Benzerlik;
-Veritabanlarındaki tablolar da tıpkı Excel gibi kayıtları satırlarda, özellikleri sütunlarda tutar. 
-Her ikisinde de belirli koşullara uyan kayıtları, sıralayabilir, toplulaştırma yapılabilir. 
-Metin, sayı, tarih gibi kavramlar ortaktır.
*Farklar;
-Excel'de özgürlük vardır, veritabanında kurallar katıdır. 
-Excel temelde tek bir dosyadır, veritabanı ise çok kullanıcı olarak tasarlanır.
-Excel tüm veriyi bilgisayarın belleğine yükleyerek çalışır, veritabanı veriyi diskte saklar.
-Excel'de dosya paylaşıldığında her şey görünür, veritabanında yetkilendirme vardır.

#### 2-Sistemde hangi şeyler var?
-Sistemde 4 temel tablo olacaktır:
1-Restoran: Restoranın temel bilgileri.
2-Kategori: Ürünlerin gruplandırıldığı bölümler.
3-Ürün: Restoranda listelenen yiyecek ve içecekler.
4-QR Kod: Restorana ait menü bağlantısını tanımlayan bilgiler.

#### 3-Bu şeyler birbirine nasıl bağlı?
-Birbiriyle ilişkili çalışır.
*örneğin:
-Bir restoran birden fazla kategorisi olabilir.
-Bir kategorinin birden fazla ürünü olabilir.
-Her kategori bir restorana bağlıdır.
-Her ürün bir restorana bağlıdır.
-Bir restoranın birden fazla masası olabilir.
*örnek: pizza ürünü, yemekler kategorisine; yemekler kategorisi restorana bağlıdır.

#### 4-Sepet bilgisini saklamamız mı gerekiyor? Neden?
-V1'de sipariş sistemi olmadığı için sepet bilgisini veritabanında saklamamız gerekmiyor, çünkü müşteriler yalnızca QR kodu okutarak menüyü görüntüleyecek ve ürünleri inceleyecek.

#### 5-QR kodun içinde ne yazıyor? Bir QR kod okutulunca telefon bunu nasıl bir adrese çeviriyor?
-QR kodun içerisinde internet bağlantısı (URL) bulunur.
-Kullanıcı QR kodu okuttuğunda telefon, QR kodun içindeki bağlantıyı algılar ve kullanıcıyı açılabilir bir internet adresini gösterir, kullanıcı bağlantıya tıkladığında restoranın dijital menüsünü görür.

#### 6- Her restoranın  QR'ı neden farklı olmalı?
-Her restoranın kendine ait menüsü, bilgileri olduğu için QR kodlarının farklı olması gerekir. Çünkü:
-Müşterinin QR'ı okuttuğunda doğru restoran menüsünü açabilmesini sağlamak.
-Restoranların birbirlerinin menülerini görmesini engellemek.

### Wireframe: Tutulacak Veriler
![Tutulacak veriler wireframe](../gorseller/tutulacak-veriler-wireframe.jpg) 

## 5. v1'de olmayacaklar
- Sipariş verme (sepet sadece toplam fiyatı gösterir, sipariş gönderilmez)
- Şube desteği
- Online ödeme

## 6. Açık sorular
_Herkes ekleyebilir: cevabını bilmediğimiz, Berk'e ya da restorana soracağımız şeyler._
