# Araştırma Soruları
## 1-git nedir? GitHub nedir? ikisinin arasındaki fark ne?
-git= Yazdığın kodların geçmişini takip eden sistemdir. Bilgisayarındaki projeni takip eder.
-GitHub= Yazdığın projeleri internet üzerinde saklayabileceğin, paylaşabileceğin platformdur.
-arasındaki fark= git bir program ve bilgisayarda çalışır, GitHub internet platformudur, internet üzerinde çalışır.
## 2-repo(repository) nedir? bir repoda neler bulunur?
-repo= bir projenin sakladığı dijital depodur. 
-neler bulunur= kod dosyaları, klasörler, README, commit, branch bulunur.
## 3-commit nedir? iyi bir commit mesajı nasıl yazılır? örnek?
-commit= yaptığın değişiklikleri kaydetmek anlamına gelir.
-iyi bir commit nasıl yazılır= kısa ve anlaşılır olmalı, değişiklik belirtilmeli, gereksiz kelime kullanılmamalı şeklinde yazılır.
örnek;
-kötü commit= değişiklik
-iyi commit= ana sayfa güncellendi.
## 4-push ve pull nedir? hangisi ne zaman kullanılır?
-push= bilgisayardaki değişiklikleri GitHuba'a gönderir.
-pull= GitHub'daki değişiklikleri bilgisayara alır.
-ne zaman kullanılır= projede değişiklik yaptığında, GitHub'da kodları bilgisayara almak istediğinde kullanılır.
## 5-branch(dal)nedir? ekipte neden herkes kendi branch'inde çalışır?
-branch= aynı proje üzerinde farklı çalışmalar yapabilmeyi sağlayan ayrı çalışma alanıdır.
-neden herkes kendi branch'inde çalışır= hatalı kodların projeyi bozmasını engellemek, birden fazla kişinin aynı anda iş üretebilmesini sağlamaktır.
## 6-pull request(PR) nedir? neden doğrudan ana dala değişiklik eklemek yerine pull request açarız?
-pull request= branch'ta yapılan değişiklikleri ana branch'e dahil etmeden ekiple incelemeye, tartışmaya açılan alandır.
-neden dahil edilmez= çünkü, doğrudan ana dala değişiklik göndermek büyüyen projelerde riskli olabilir, doğrudan ana dala(main) atılan tek bir yazım hatası aynı kodu yazan ekibin çalışmasını riske atabilir.
## 7-merge nedir? merge conflict (birleştirme çakışması) ne demek, ne zaman olur?
-merge= yapılan değişikliklerini tek bir ortak dalda buluşturma işlemidir.
-merge conflict (birleştirme çakışması)= iki farklı branch'i birleştirirken aynı dosyanın aynı satırlarında birbiriyle çelişen değişiklikler sonucu işlemi durdurup kararın sana bırakmasıdır.
-ne zaman olur= iki farklı branch'teki değişiklikleri tek başına birleştiremediği zaman ortaya çıkar.
## 8-issue nedir? bir ekip issue'ları nasıl kullanır?
-issue= hatayı bildirmek, yeni özellik önermek, yapılacak görevi takip etmek için kullanılan karttır.
-bir ekip issue'ları nasıl kullanır= ekip, hataları paylaşması, yapılan işleri takip etmesi için kullanır.
## 9-bir yazılım ekibinde bir görev baştan sona GitHub'da nasıl ilerler?
1-bir issue (görev) oluşturulur. (ekip lideri görev tanımlar.)
2-görev ekip üyesine atanır. (assignee)
3-proje incelenir ve branch açılır.
4-proje bilgisayara aktarılır. (clone)
5-kod yazılır ve düzenlenir.
6-değişiklikler kaydedilir. (commit)
7-GitHub'a gönderilir. (push)
8-pull request açılır. (ekipten inceleme istenir.)
9-code review yapılır. (ekip kodu inceler, hata varsa düzeltir.)
10-merge yapılır. (ana dala (main) eklenir.)
11-issue kapatılır. (görev tamamlanmış olur.)           
## Hala Anlamadıklarım
-'git add', 'git commit' komutları her zaman terminale mi yazılır?