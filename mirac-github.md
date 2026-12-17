## Git ile GitHub nedir?
Git: Yerel olarak calisan acik kaynakli bir versiyon kontrol sistemidir.
GitHub: Git depolarini bulutta barindiran, paylasim ve ekip calismalari saglayan web tabanli platformdur.
## Repo nedir?
Repo: Yazilim projelerinin dosyalarini, kodlarini ve tum degisiklik gecmisini barindiran depo alanidir.
## Bir depoda neler bulunur?
Kaynak kodlar: Yazilim dosyalari.
Surum ve degisiklik gecmisi: Kim, ne zaman, hangi degisikligi yapti.
README dosyasi: Projenin ne ise yaradigi ve nasil kurulacagi.
Bagimlilik yapilandirma dosyasi: Harici kutuphaneler.
Lisans dosyasi: Hangi sartlar altinda kullanilabilecegini belirten yasal metin.
Yok sayma dosyasi: Sifreler, gecici sistem dosyalari veya buyuk derleme klasorleri gibi depoya yuklenmemesi gereken dosyalar.
Medya ve dokumantasyon: Projeye ait gorseller, metinler, test dosyalari ve kullanim kilavuzlari.
## Taahhut nedir? Iyi bir taahhut mesaji nasil yazilir?
Taahhut, bir kisinin veya kurumun belirli bir isi yapmayi, bir kurala uymayi ya da bir sozu yerine getirmeyi ustlenmesidir.
Net ve somut olun. Zaman siniri koyun. Sorumlulugu ustlenin. Kisa ve profesyonel tutun.
## Kotu Taahhut Mesaji Ornegi
Merhaba, istediginiz tasarim revizeleriyle ilgili arkadaslarla konusuyoruz. Yogunluktan dolayi biraz gecikme oldu ama elimizden geleni yapiyoruz. En kisa surede halledip size donus yapmaya calisacagiz. Iyi calismalar.
## Iyi Taahhut Mesaji Ornegi
Merhaba [Isim]
Talep ettiginiz tasarim revizelerinin tamamini eksiksiz sekilde guncelliyorum. Revize edilmis son dosyayi en gec yarin (Cuma) saat 15.00'e kadar e-posta adresinize iletmis olacagim.
Herhangi bir sorunuz olursa bana dogrudan ulasabilirsiniz.
Iyi calismalar.
## Itme ve cekme nedir? Hangisi ne zaman kullanilir?
Push: Yerel depoda yaptigin degisiklikleri GitHub uzerindeki uzak depoya yukleme islemidir.
Pull: Uzak depodaki en guncel degisiklikleri kendi bilgisayarina indirme ve mevcut kodlarla birlestirme islemidir.
## Sube nedir? Ekipte neden herkes kendi subesinde calisir?
Hatalari izole etmek, cakismalari azaltmak, paralel gelistirme saglamak ve kod kontrolunu kolaylastirmak icin kullanilir.
## Pull Request nedir? Neden dogrudan ana dala degisiklik yapmayiz?
Pull Request, bir dalda yapilan degisikliklerin hedef dala birlestirilmesi icin sunulan degisiklik onerisi ve inceleme talebidir.
Tartisma alani acar: Satir bazli yorumlar yapilmasini, degisikliklerin nedenlerinin konusulmasini ve yeni commitlerin otomatik eklenmesini saglar.
## Neden dogrudan ana dala degisiklik yapmayiz?
Hatalari canliya girmeden yakalamak.
Otomatik kontrolleri calistirmak.
Cakismalari izole etmek.
Bilgi paylasimi ve kayit saglamak.
Yetki ve guvenligi korumak.
## Birlestirme nedir? Birlestirme cakismasi ne demektir?
Iki dalin ayni dosyanin ayni satirini farkli sekillerde degistirmesi durumunda sistemin hangi degisikligi sececegine otomatik karar verememesidir.
## Birlestirme (Merge) nedir?
Birden fazla gelistiricinin ayni proje uzerinde birbirini etkilemeden calisabilmesi icin ana kod tabanindan yeni dallar olusturulur. Gelistirici kendi dalinda ozelligini tamamladiginda bu yeni kodlari ana projeye dahil etmek icin birlestirme islemi yapar. Sistem cogu zaman bu degisiklikleri otomatik olarak birlestirir.
## Birlestirme Cakismasi (Merge Conflict) nedir?
Ayni satirin farkli duzenlenmesi: Iki farkli gelistirici ayni dosyanin ayni satirini farkli kodlarla degistirirse cakisma olusabilir.
Bir dalda silinen dosyanin digerinde duzenlenmesi: Bir gelistirici dosyayi silerken diger gelistirici ayni dosyada degisiklik yaparsa cakisma yasanabilir.
Ayni isimde yeni dosya olusturulmasi: Iki farkli dalda ayni konumda ayni isimle farkli dosyalar olusturulursa cakisma yasanabilir.
## Issue nedir? Bir ekip meselesi nasil kullanilir?
Issue, bir projedeki hatalari, yapilacak isleri, ozellik isteklerini ve tartismalari tek bir yerde takip etmeyi saglayan gorev kaydidir.
## Bir yazilim ekibinde bir gorev sonunda GitHub'da nasil ilerler?
Gelistirici, uzerinde calistigi gorev icin actigi kendi dalinda (feature branch) kodunu tamamlar ve yerel testlerini yapar.
Degisikliklerin gonderilmesi (Push).
Pull Request acilmasi.
Otomatik kontrollerin yapilmasi.
Kod incelemesi.
Birlestirme (Merge) ve temizlik.
Dagitim.
## Issue olusturma
Amac: Yapilacak isleri, eklenecek ozelligi veya cozulecek hatayi tanimlamaktir.
Nasil ilerler? Proje yoneticisi veya bir gelistirici GitHub uzerinde bir Issue acar. Gorevin detaylari yazilir ve ilgili gelistiriciye atanir. Artik herkes kimin ne uzerinde calistigini bilir.
## Sube (Branch)
Amac: Ana projeyi etkilemeden izole bir calisma alani yaratmaktir.
Nasil ilerler? Gelistirici ana kodun guncel bir kopyasini alarak kendi gorevi icin yeni bir sube acar. Yapilan tum denemeler ve degisiklikler sadece bu subede kalir.
## Taahhut (Commit) etme
Amac: Yapilan kod degisikliklerini kucuk ve anlamli paketler halinde kaydetmektir.
Nasil ilerler? Gelistirici kodunu yazdikca belli asamalarda dosyalarini yerel bilgisayarinda kaydeder. Her kayda ne yapildigini anlatan kisa bir not ekler.
## Gonderme (Push) etme
Amac: Yerel bilgisayarda kaydedilen kodlari GitHub'a yuklemektir.
Nasil ilerler? Gelistirici kendi subesindeki degisiklikleri git push komutuyla uzak sunucuya gonderir. Boylece yazdigi kodlar bulutta saklanir.
## Cekme istegi (Pull Request)
Amac: Yazilan kodun ana projeye dahil edilmeden once ekip tarafindan incelenmesini saglamaktir.
Nasil ilerler? Gorev bittiginde gelistirici kendi subesindeki kodlarin ana subeye aktarilmasi icin bir Pull Request acar. Diger ekip uyeleri kodu satir satir inceleyerek hata varsa yorum yapar veya onay verir.
## Birlestirme (Merge) etme
Amac: Onaylanan yeni kodu ana proje ile birlestirmektir.
Nasil ilerler? Kod incelemesi tamamlanip onay alindiginda Merge butonuna basilir. Gelistiricinin subesindeki kodlar ana subeye aktarilir. Gorev tamamlandiginda ilgili Issue otomatik olarak kapanabilir ve gecici olarak acilan sube genellikle silinir.