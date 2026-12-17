# Git nedir, GitHub nedir?

## Git Nedir?
Git, yazılım projelerindeki dosya ve kodlardaki değişiklikleri kaydedip takip etmemizi sağlayan bir sürümdür.Bir projede çalışırken kodun bozulduğunda veya eski haline çevirmek istediğimizde,Git sayesinde geçmiş kayıtlara dönebilir, yaptığımız her değişikliği not alabilir ve farklı fikirlerle ana projeyi bozmadan ayrı deneyebiliriz

 ## GitHub Nedir?
 GitHub, Git ile yönettiğimiz projeler ve kodlarımızı internette saklamamıza,yedeklememize paylaşmamıza ve grup çalışması yapmamızı sağlayan platformdur.

 ## Git ve Githube Arasındaki Farklar;
 Git bilgisayarımıza kurduğumuz bir sistemken, GitHub web sitesi/bulut hizmeti olarak çalışan bir platfromdur.
 Git kendi bilgisayarımızda çalışır; internete bağlı olmadan da yapmış olduğumuz değişiklikler kaydedilebilir ve geçmişe dönebiliriz.GitHub ise internetteki sunucularda çalışır; projelerinizi bulutta tutar ve başkalarına erişimi açar.
 Git, dosya geçmişi ve dallanma mantığını yönetir.GitHub ise bunun üzerine görsel arayüz,depo barındırma,değişiklik, görev, hata takibi,kod inceleme ve ekip yönetimi gibi özellikler vardır.
 Kısacası Git, yazdığımız her taslağı tutan ve gerektiğinde önceki sayfaya dönmemizi sağlayan akıllı defter/kayıt sistemidir.Github ise o defteri güvenle sakladığımız ekip arkadaşlarımızla paylaştığımız ve birlikte düzenleyebildiğimiz ortak çalışma alanıdır.
 
 # Repo Nedir? Bir Repoda Neler Bulunur?
 ## Repo Nedir?
 Repo (repository kelimesinin kısaltmasıdır, Türkçesi depo), bir projenin tüm dosyalarının klasörlerinin ve bu dosyalarda yapılan tüm değişikliklerin geçmişini bir arada tutan dijital klasör,alandır.Bilgisayardaki klasöre "yerel repo"(local),Github'daki karşılığı ise "uzak repo"(remote) olur.
 ## Bir Repoda Neler Bulunur?
 Proje dosyaları ve klasörler: Kod dosyaları(.html, .js, .py vb.), belgeler ve alt klasörler.
 .git Gizli klasör: Git'in tüm geçmiş kayıtlarını, dallarını ve ayarları tuttuğu sistem klasörü;normal bir klasörü repo yapan temel yapıdır.
 README.md: Projenin ne işe yaradığını ve nasıl kullanıldığını anlatan açıklama dosyası.
 .gİtignore: Git'in takip etmesini ve GitHube'a göndermesini istemediğimiz geçici, gereksiz veya hassas dosyaların listesi.
 Değişiklik geçmişi ve dallar: Yapılan kayıtların zincirini ve ayrı çalışma kolları.

 # Commit Nedir? İyi Bir Commit Mesajı Nasıl Yazılır?
 ## Commit Nedir?
 Commit, dosyalardaki değişikliklerin o anki durumunu bir kayıt noktası (anlık fotoğraf) olarak Git geçmişine kaydetmektedir. Her kaydın bir kimliği, zamanı ve ne yapıldığını anlatan kısa bir mesajı olur.
 ## İyi Bir Commit Mesajı Nasıl Yazılır?
 Açık ve kısa olmak satırda ne eklendiğini, düzeltildiğini veya güncellendiğini net biçimde belirtir.
 Belirsiz ifadeler ve anlamsız harfler yerine işin özünü yazmalıyız.
 Tek bir işe odaklanıp alakasız değişiklikleri tek bir kayda sıkıştırmak yerine anlamlı adımlarla kaydet.
 KÖTÜ ÖRNEK: asdfg veya değişiklik yapıldı (Sonradan bakıldığında neyin neden değiştiği anlaşılmaz.)
 İYİ ÖRNEK: README.md dosyasina Git ve GitHub aciklamalari eklendi.

# Push ve Pull Nedir? Hangisi Ne Zaman Kullanılır?
## PUSH
Bilgisayardaki yerel repoda aldığımız COMMİT kayıtlarını uzak repoya (GitHub'a) göndermektedir.
## PULL
Uzak repodaki (GitHub'daki) son değişiklikleri indirip kendi bilgisayarımızdaki yerel repoya almaktır.
### Ne Zaman Kullanılır?
Pull: Çalışmaya başlamadan önce gün içinde başkalarının eklediği ywnilikleri almak için veya kendi kodumuzu göndermeden önce kullanılır.
Push: Kendi bilgisayarımızdaki işimizi bitirip commit aldıktan sonra değişiklikleri GitHub'a yüklemek ve ekiple paylaşmak için kullanılır.

# Branch Nedir? Ekipte Neden Herkes Kendi Branch'inde Çalışır?
Branch (dal): ana koddan ayrılan bağımsız çalışma hattıdır. Ana dosya bozmadan doğrudan ayrı bir taslak hattında çalışmasına imkan sağlar.
Ekipte Neden Herkes Kendi Branch'inde Çalışır?
Yarım kalmış veya hatalı bir kodu tüm ekibin çaliştığı ana hattı bozmaması için, paralel ilerlemek farklı kişiler farklı görevler üzerinde aynı anda çalışırken birbirinin işini ezmez.Güvenli deneme yapmak, bir çözüm tutmazsa o dal kolayca silinir,ana proje etkilenmez.

# Pull Request Nedir? Neden Doğrudan main Yerine PR Açarız?
Pull Request (PR): kendi branch’inizde yaptığınız değişiklikleri ana dala (main) eklemek için açtığınız “Değişikliklerimi inceleyin ve ana dala alın” isteğidir.
## Neden Doğrudan main Yerine PR Açarız?
Madde işareti Kod incelemesi (code review), Ekip arkadaşlarınız değişiklikleri onaylamadan önce hataları veya eksikleri yakalayabilir.
Madde işareti Otomatik kontroller, Testler ve biçim/kod denetimleri PR aşamasında çalışarak sorunlu kodun ana dala girmesini engeller.
Madde işareti Kayıt bırakmak, Değişikliğin gerekçesi, yorumlar ve onay geçmişi tek yerde saklanır.

# Merge Nedir? “Merge Conflict” Ne Demek, Ne Zaman Olur?e

Merge (birleştirme), bir branch’teki değişiklikleri başka bir branch’le çoğunlukla bir özellik dalını main ile birleştirme işlemidir.

Merge conflict (birleştirme çakışması) ise iki farklı dalda aynı dosyanın aynı satırında birbiriyle çelişen değişiklikler yapıldığında Git’in “Hangi sürüm kalacak, karar verin” diyerek birleştirmeyi durdurmasıdır.

Şu Durumlarda Ortaya Çıkar:
Madde işareti İki kişi aynı dosyadaki aynı satırı farklı şekilde değiştirdiğinde.
Madde işareti Bir dalda bir satır veya dosya düzenlenirken diğer dalda silindiğinde.

Çakışma oluştuğunda ilgili satırlar işaretlenir; hangi kısmın kalacağı seçilip dosya kaydedilerek birleştirme tamamlanır.

# Issue Nedir? Bir Ekip Issue’ları Nasıl Kullanır?

Issue, GitHub’da açılan bir görev, hata kaydı, özellik isteği veya tartışma kartıdır. Yapılacak işin tanımını ve durumunu görünür kılar.

### Ekipler issue’ları şu amaçlarla kullanır:
Madde işareti Görev dağıtımı: Yapılacak işleri ayrı issue olarak açıp ilgili kişiye atar.
Madde işareti Hata takibi: Görülen hataları ve çözüm adımlarını tek kayıtta toplar.
Madde işareti İlerleme izleme: Hangi işin açık, hangisinin PR aşamasında ve hangisinin bittiğini takip eder.

## Bir Görev GitHub’da Baştan Sona Nasıl İlerler;
1- Bir issue (görev) oluşturulur.Ekip lideri görev tanımlar.
2-Branch ile yeni çalışma dalı açılır.
3-Commit ile yapılan değişiklikler kaydedilir.
4-Push ile değişiklikler GitHub'a kaydedilir.
5-Pull Request kod incelemeye sunulur.
6-Merge kod ana projeyle birleştirilir.