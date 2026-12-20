# Git nedir, GitHub nedir?

## Git Nedir?
 Bilgisayarda çalışan, kodun sürümlerini takip eden bir araçtır.Kodun eski haline dönmesini sağlar ve internet olamdan da çalışır.

 ## GitHub Nedir?
 GitHub, Git ile yönettiğimiz projeler ve kodlarımızı internette saklamamıza,yedeklememize paylaşmamıza ve grup çalışması yapmamızı sağlayan platformdur.

 ## Git ve Githube Arasındaki Farklar;
 Git bilgisayarımıza kurduğumuz bir sistemken, GitHub web sitesi/bulut hizmeti olarak çalışan bir platfromdur.
 kısacası; Git: araç GitHub: o araçların kullanıldığı platfromdur.
 Github, Git olamdan çalışmaz
 
 # Repo Nedir? Bir Repoda Neler Bulunur?
 ## Repo Nedir?
 Repo bir projenin ve değişiklik geçmişinin tutulduğu klasörüdür.
 ## Bir Repoda Neler Bulunur?
 Proje dosyaları:Kod, görseller,ayar dosyaları
 Değişiklik geçmişi: Tüm commmitler kimmin neyi ne zaman değiştirdiği 
 Branch'ler: Projenin farklı çalışma dalları 
 README dosyası: Projenin ne olduğunu ve nasıl kullanıldığını  anlatan açıklıma
 .gitignore: Git'in takip etmemsiş gereken dosyaların listesi

 # Commit Nedir? İyi Bir Commit Mesajı Nasıl Yazılır?
 ## Commit Nedir?
 Commit, dosyalardaki değişikliklerin o anki durumunu bir kayıt noktası (anlık fotoğraf) olarak Git geçmişine kaydetmektedir. Her kaydın bir kimliği, zamanı ve ne yapıldığını anlatan kısa bir mesajı olur.
 ## İyi Bir Commit Mesajı Nasıl Yazılır?
 Kısa ve net olur
 Ne yapıldığını söyler
 Emir ya da bitmiş eylem biçiminde yazılır
 Tek commit'te tek iş yapılır
 ÖRNEK:
 Kötü;düzeltim,son hali,asdf
 İyi;Giriş sayfasındaki şifre giriş hatası düzeltildi

# Push ve Pull Nedir? Hangisi Ne Zaman Kullanılır?
## PUSH
Bilgisayardaki commit'leri GitHub'a gönderir.
## PULL
GitHub'daki güncel halini bilgisayara çeker.
### Ne Zaman Kullanılır?
Pull: Çalışmaya başlamadan önce. Ekip arkadaşların bir şey eklediyse onu alırsın, böylece eski kod üzerinde çalışmazsın.
Push: Değişikliklerini commit'ledikten sonra. Böylece yaptığın iş GitHu'a gider ve ekip görebilir.
Kısacası önce pull,çalış,commit,sonra push.

# Branch Nedir? Ekipte Neden Herkes Kendi Branch'inde Çalışır?
Branch (dal): ana koddan ayrılan bağımsız çalışma hattıdır. Ana dosya bozmadan doğrudan ayrı bir taslak hattında çalışmasına imkan sağlar.
## Ekipte Neden Herkes Kendi Branch'inde Çalışır?
Ana kod bozulmaz: Biri hata yaparsa ya da işi yarım kalırsa main etkilenmez.
Karışıklık olamz: Aynı anda birkç kişi farklı işler üzerinde çalışabilir,birbirinin dosyasını ezmez.
Kontrol kolaylaşır: İş bitince değişiklikler pull request ile incelenip main'e eklenir.

# Pull Request Nedir? Neden Doğrudan main Yerine PR Açarız?
Pull Request (PR): kendi branch’inizde yaptığınız değişiklikleri ana dala (main) eklemek için açtığınız “Değişikliklerimi inceleyin ve ana dala alın” isteğidir.
## Neden Doğrudan main Yerine PR Açarız?
Kod incelenir: Ekip arkadaşları değişikliğe bakar, hata ya da eksik varsa yakalar.
Main korunur: Bozuk ya da yarım kod ana projeye girmez.
Tartışma ve kayıt olur: Yorumlar, düzeltme istekleri ve onay aynı yerde tutulur.
Otomatik testler çalışabilir: Birçok ekip PR açılınca testleri  otomatik çalıştırır.

# Merge Nedir? “Merge Conflict” Ne Demek, Ne Zaman Olur?
Merge (birleştirme), bir branch’teki değişiklikleri başka bir branch’le çoğunlukla bir özellik dalını main ile birleştirme işlemidir.
Merge conflict (birleştirme çakışması): Git'in iki değişikliği kendi başına birleştirmediği durumdur.
Şu Durumlarda Ortaya Çıkar:
 İki kişi aynı dosyadaki aynı satırı farklı şekilde değiştirdiğinde.
 Bir dalda bir satır veya dosya düzenlenirken diğer dalda silindiğinde.
Çakışma oluştuğunda ilgili satırlar işaretlenir; hangi kısmın kalacağı seçilip dosya kaydedilerek birleştirme tamamlanır.

# Issue Nedir? Bir Ekip Issue’ları Nasıl Kullanır?
Issue, GitHub’da açılan bir görev, hata kaydı, özellik isteği veya tartışma kartıdır. Yapılacak işin tanımını ve durumunu görünür kılar.

### Ekipler issue’ları şu amaçlarla kullanır:
 İş açma: Yapılacak işleri ayrı issue olarak açıp ilgili kişiye atar.
 Hata takibi: Görülen hataları ve çözüm adımlarını tek kayıtta toplar.
 İlerleme izleme: Hangi işin açık, hangisinin PR aşamasında ve hangisinin bittiğini takip eder.
 Kapatma: İş bitince issue kapatılır. PR'a "closes#12" yazılırsa PR merge olunca issue otomatik kapanır.

## Bir Görev GitHub’da Baştan Sona Nasıl İlerler;
1- Bir issue (görev) oluşturulur.Ekip lideri görev tanımlar.
2-Branch oluşturur: Görevi alan pull yapıp main'i günceller sonra main'den branch'ini açar.
3-Çalışılır ve commit atılır.
4-Push edilir ve değişiklikler GitHub'a kaydedilir.
5-Pull Request kod incelemeye sunulur.
6-Kod incelenir.
7-Merge edilir.
8-Issue kapanır.
