VERİ YAPILARI
10. Özyineleme
10. Özyineleme



Özlü Söz
 
 

“Yinelemek insanidir, tekrarlamak ise ilahi.”

L. Peter Deutsch

 

 


Kazanımlar
1. Özyinelemenin (recursion) temel mantığını ve çalışma prensibini açıklayabilir.

2. Özyinelemenin avantajlarını ve dezavantajlarını değerlendirebilir.

3. Özyineleme ile çözülebilecek problem türlerini ve uygulama alanlarını örnekleyebilir.

4. Özyinelemeli ve iteratif yöntemleri karşılaştırarak uygun çözüm yolunu seçebilir.

5. C++ ile özyinelemeli fonksiyonlar yazarak faktöriyel ve Fibonacci gibi klasik problemleri çözebilir.

 


Birlikte Düşünelim
 
 

1. Hangi tür problemler özyineleme ile daha kolay ve anlaşılır şekilde çözülebilir?

2. Temel durum (base case) eksik veya hatalı tanımlanırsa programda ne gibi sorunlar ortaya çıkar?

3. Özyinelemeli ve iteratif çözümler arasında seçim yaparken hangi kriterleri göz önünde bulundurmalısınız?

4. Naive özyinelemeli Fibonacci algoritmasının verimsizliğini nasıl iyileştirebilirsiniz?

5. Derin özyineleme gerektiren bir problemde stack overflow riskini azaltmak için hangi teknikler kullanılabilir?

 

 

 


Başlamadan Önce
 
 

Özyineleme, bir fonksiyonun kendisini çağırmasıyla karmaşık problemleri daha sade ve doğal bir şekilde çözmeyi sağlar.

Ancak, her özyinelemeli fonksiyonun mutlaka bir temel durumu olması gerektiğini ve yanlış tasarımda sonsuz döngüye girilebileceğini unutulmamalı.

Bu bölümde, özyinelemenin mantığını, avantajlarını ve uygulama alanlarını öğrenerek, programlamada daha esnek ve güçlü çözüm yolları geliştirmeye başlayacaksınız.

 

 

 

10.1. Özyineleme Nedir? Temel Mantığı
10.1.1. Özyinelemeli Tanımı
Özyineleme (recursion), bir fonksiyonun kendisini doğrudan veya dolaylı olarak çağırdığı programlama tekniğidir (Bilgioloji.com). Her özyinelemeli fonksiyonun mutlaka bir temel durum (base case) ve özyinelemeli durum (recursive case) içermesi gerekir.

 

 

Şekil 10.1: Özyineleme Akış Diyagramı

10.1.2. Temel Durum (Base Case)
Özyinelemenin sona erdiği, fonksiyonun kendini çağırmadığı durumdur (Erkaya, 2019). Temel durum olmazsa, fonksiyon sonsuz döngüye girer ve program çöker (stack overflow).

10.1.3. Özyinelemeli Durum (Recursive Case)
Fonksiyonun kendisini, genellikle daha küçük bir problemle çağırdığı kısımdır.

10.2. Özyinelemenin Avantajları ve Dezavantajları
10.2.1. Avantajları
· Karmaşık Problemleri Basitçe Çözme: Özellikle kendini tekrar eden, alt problemlere bölünebilen sorunlarda kodu sadeleştirir (Erkaya, 2019).

· Daha Az Kod: Bazı algoritmalar (ör. ağaç gezme, Hanoi kuleleri) özyineleme ile çok daha kısa ve anlaşılır yazılır.

· Doğal Problem Modelleme: Matematiksel tanımı özyinelemeli olan problemlerde (faktöriyel, Fibonacci, permütasyon) doğrudan uygulanabilir.

10.2.2. Dezavantajları
· Bellek Kullanımı: Her özyinelemeli çağrı için çağrı yığınına (call stack) yeni bir kayıt eklenir. Derin özyineleme stack overflow’a yol açabilir.

· Yavaşlık: Fonksiyon çağrısı maliyetlidir, özellikle gereksiz tekrarlar varsa (ör. naive Fibonacci).

· Zor Hata Ayıklama: Hatalı temel durum veya yanlış çağrı sonsuz döngüye neden olabilir.

Tablo 10.1: Özyinelemenin Avantaj ve Dezavantajları

Avantajlar

Dezavantajlar

Karmaşık problemleri sadeleştirir

Fazla bellek kullanımı

Daha az kod

Yavaşlık (fazla çağrı)

Doğal modelleme

Hata ayıklama zorluğu

 

10.3. Özyineleme ile Çözülebilecek Problemler
· Matematiksel Hesaplamalar: Faktöriyel, Fibonacci, üs alma, kombinasyon, permütasyon (Webailesi.com).

· Veri Yapıları: Ağaç ve grafik gezme (DFS, preorder, inorder, postorder).

· Böl ve Yönet (Divide and Conquer): Quick Sort, Merge Sort, Binary Search.

· Oyunlar ve Yapay Zekâ: Labirent çözme, hamle ağaçları.

· Backtracking: Sudoku, sekiz kraliçe problemi, kombinasyon/permütasyon üretimi.

Tablo 10.2: Özyineleme Kullanım Alanları

Problem Türü

Açıklama

Matematiksel

Faktöriyel, Fibonacci, üs alma

Veri yapıları

Ağaç, grafik gezme

Sıralama/Arama

Merge sort, quick sort, binary search

Oyun/AI

Labirent, hamle ağaçları

Backtracking

Sudoku, sekiz kraliçe, kombinasyon

 

10.4. Özyinelemenin İteratif Yöntemlerle Karşılaştırılması
10.4.1. İteratif Yöntem
· Döngüler (for, while) ile çözüm.

· Genellikle daha hızlı ve daha az bellek kullanır.

· Kod bazen daha uzun ve karmaşık olabilir.

Tablo 10.3: Özyineleme karşılaştırma

Kriter

Özyineleme

İterasyon

Kod Kısalığı

Genellikle kısa

Uzun olabilir

Bellek Kullanımı

Fazla (call stack)

Az

Hız

Yavaş olabilir

Genellikle hızlı

Anlaşılabilirlik

Yüksek (bazı durumlarda)

Orta

Hata Riski

Stack overflow

Döngü hatası

Not: Bazı özyinelemeli algoritmalar, “tail recursion” ile derleyici tarafından otomatik olarak döngüye çevrilebilir (tail call optimization).

10.5. Uygulama: C++ ile Faktöriyel ve Fibonacci Hesaplama
10.5.1. Faktöriyel Hesaplama
Kod Örneği: Özyinelemeli Faktöriyel

int faktoriyel(int n) { 

 if (n == 0) // Temel durum 

 return 1; 

 else 

 return n * faktoriyel(n - 1); // Özyinelemeli durum 

} 

Kod Örneği: İteratif Faktöriyel

int faktoriyelIteratif(int n) { 

 int sonuc = 1; 

 for (int i = 1; i <= n; i++) 

 sonuc *= i; 

 return sonuc; 

} 

Kod Örneği: Kullanıcıdan Veri Alarak Faktöriyel Hesaplama

#include <iostream> 

using namespace std; 

 

int faktoriyel(int n) { 

 if (n == 0) 

 return 1; 

 else 

 return n * faktoriyel(n - 1); 

} 

 

int main() { 

 int n; 

 cout << "Faktöriyeli hesaplanacak sayıyı girin: "; 

 cin >> n; 

 cout << n << "! = " << faktoriyel(n) << endl; 

 return 0; 

} 

 

10.5.2. Fibonacci Serisi Hesaplama
Kod Örneği: Özyinelemeli Fibonacci

int fibonacci(int n) { 

 if (n == 0) 

 return 0; 

 else if (n == 1) 

 return 1; 

 else 

 return fibonacci(n - 1) + fibonacci(n - 2); 

} 

Kod Örneği: İteratif Fibonacci

int fibonacciIteratif(int n) { 

 if (n == 0) return 0; 

 if (n == 1) return 1; 

 int a = 0, b = 1, c; 

 for (int i = 2; i <= n; i++) { 

 c = a + b; 

 a = b; 

 b = c; 

 } 

 return b; 

} 

Kod Örneği: Kullanıcıdan Veri Alarak Fibonacci Hesaplama

#include <iostream> 

using namespace std; 

 

int fibonacci(int n) { 

 if (n == 0) 

 return 0; 

 else if (n == 1) 

 return 1; 

 else 

 return fibonacci(n - 1) + fibonacci(n - 2); 

} 

 

int main() { 

 int n; 

 cout << "Fibonacci serisinin kaçıncı terimi hesaplanacak? "; 

 cin >> n; 

 cout << n << ". terim: " << fibonacci(n) << endl; 

 return 0; 

} 

 

10.5.3. Özyineleme ve İterasyonun Performans Karşılaştırması
· Faktöriyel: Hem özyinelemeli hem iteratif yöntem O(n) karmaşıklığa sahiptir, ancak iteratif daha az bellek kullanır.

· Fibonacci: Naive özyinelemeli yöntem O(2^n) karmaşıklığa sahiptir (çok yavaştır), iteratif yöntem O(n) ve çok daha hızlıdır.

· Bellek Kullanımı: Özyineleme, her çağrıda call stack’i kullanır. Derin özyineleme stack overflow’a yol açabilir.

Tablo 10.3: Faktöriyel ve Fibonacci için Yöntem Karşılaştırması

Problem

Yöntem

Zaman Karmaşıklığı

Bellek Kullanımı

Hız

Faktöriyel

Özyineleme

O(n)

Fazla

Orta

Faktöriyel

İterasyon

O(n)

Az

Hızlı

Fibonacci

Özyineleme

O(2^n)

Fazla

Çok yavaş

Fibonacci

İterasyon

O(n)

Az

Hızlı

 

10.6. Hatalar, İpuçları ve İleri Düzey Notlar
· Temel Durumun Unutulması: Sonsuz özyineleme ve stack overflow’a yol açar.

· Verimsiz Özyineleme: Özellikle Fibonacci gibi tekrar eden alt problemler için “memoization” veya “dinamik programlama” kullanılmalı.

· Stack Overflow: Çok derin özyineleme (ör. büyük n için faktöriyel) stack overflow’a neden olabilir.

· Tail Recursion: Eğer mümkünse, fonksiyonun son satırında kendini çağırması (tail recursion) ile derleyici optimizasyonu sağlanabilir.

· Modern C++: Lambda fonksiyonları ve std::function ile özyineleme daha esnek yazılabilir.

 


Bölüm Özeti
Bu bölümde, özyineleme (recursion) kavramının temel mantığı, avantajları, dezavantajları, uygulama alanları ve iteratif yöntemlerle karşılaştırılması ayrıntılı olarak ele alındı. Özyinelemenin, bir fonksiyonun kendisini doğrudan veya dolaylı olarak çağırdığı bir programlama tekniği olduğu ve her özyinelemeli fonksiyonun mutlaka bir temel durum (base case) ve özyinelemeli durum (recursive case) içermesi gerektiği vurgulandı. Temel durumun eksik veya hatalı tanımlanmasının, sonsuz döngüye ve stack overflow hatasına yol açabileceği belirtildi.

Özyinelemenin avantajları arasında, karmaşık ve kendini tekrar eden problemlerin daha sade ve anlaşılır bir şekilde çözülebilmesi, kodun kısalığı ve matematiksel olarak doğal modelleme imkânı öne çıktı. Dezavantajlar olarak ise, her çağrıda çağrı yığınına eklenen kayıtlar nedeniyle fazla bellek kullanımı, yavaşlık (özellikle gereksiz tekrarlar varsa) ve hata ayıklama zorluğu sıralandı.

Bölümde, özyineleme ile çözülebilecek problem türleri ve uygulama alanları örneklerle açıklandı. Faktöriyel, Fibonacci, üs alma, kombinasyon, permütasyon gibi matematiksel hesaplamalar; ağaç ve grafik gezme, sıralama ve arama algoritmaları (merge sort, quick sort, binary search), oyunlar ve yapay zekâda hamle ağaçları, backtracking gerektiren sudoku ve sekiz kraliçe gibi problemler özyineleme ile kolayca çözülebilir.

Özyinelemenin iteratif yöntemlerle karşılaştırılması yapılarak, kodun kısalığı, bellek kullanımı, hız ve hata riski gibi kriterler üzerinden iki yaklaşımın avantaj ve dezavantajları tartışıldı. Özellikle faktöriyel ve Fibonacci hesaplamalarında özyinelemeli ve iteratif yöntemlerin performans ve bellek kullanımı açısından farkları uygulamalı olarak gösterildi. Naive özyinelemeli Fibonacci algoritmasının verimsizliği ve bu tür durumlarda dinamik programlama veya memoization gibi tekniklerin gerekliliği vurgulandı.

Uygulama kısmında, C++ ile özyinelemeli ve iteratif faktöriyel ve Fibonacci hesaplama fonksiyonları örneklerle sunulmuştur. Kullanıcıdan veri alarak bu fonksiyonların nasıl kullanılacağı gösterildi. Ayrıca, özyinelemenin yanlış kullanımı sonucu oluşabilecek stack overflow hatası, temel durumun önemi ve tail recursion gibi ileri düzey konulara da değinildi.

 


Kaynakça
Akcayol, M. A. (2016). DSL5: Recursion. Gazi Üniversitesi, Bilgisayar Mühendisliği Bölümü. https://bigdata.gazi.edu.tr/akcayol/files/DSL5Recursion.pdf

Erkaya, L. (2019). Python’da recursion (özyineleme) ve örnek problemler. https://lutfullaherkaya.medium.com/pythonda-recursion-%C3%B6zyineleme-ve-%C3%B6rnek-problemler-b93e44da936d

Göksungur, A. E. (2020). Özyineleme (Recursion). http://www.goksungur.net/notlar/nisantasi/algoritma/recursive.pdf

Rumeysa, E. (2024). Recursion (Özyineleme) fonksiyon: Basit adımlarla derinlere inmek. Medium. https://medium.com/@edarumeysa/recursion-%C3%B6zyineleme-fonksiyon-basit-ad%C4%B1mlarla-derinlere-i%CC%87nmek-3f4f1f8e17c1

Öztürk, İ. (2012). C programlama ders notları. https://oku.ozturkibrahim.com/clab/booksTR/C_Programlama_2.pdf

Kaya, Ö. (2022). Özyineli (recursive) fonksiyon nedir? Kodcular. https://medium.com/kodcular/%C3%B6zyineli-recursive-fonksiyon-nedir-d98439707a8d
VERİ YAPILARI
10. Özyineleme
Soru 1:
Özyineleme (recursion) nedir?

(Çoktan Seçmeli)


Bir fonksiyonun başka bir fonksiyonu çağırması


Bir fonksiyonun döngüyle çalışması


Bir fonksiyonun parametre alması


Bir fonksiyonun değer döndürmesi


Bir fonksiyonun kendisini çağırması



Soru 2:
Özyinelemeli bir fonksiyonda hangi iki temel kısım bulunmalıdır?

(Çoktan Seçmeli)


Döngü ve koşul


Parametre ve dönüş değeri


Girdi ve çıktı


Temel durum ve özyinelemeli durum


Sıralama ve arama



Soru 3:
Temel durum (base case) nedir?

(Çoktan Seçmeli)


Fonksiyonun kendini çağırmadığı, özyinelemenin bittiği durum


Fonksiyonun sonsuz döngüye girdiği durum


Fonksiyonun ilk çağrıldığı durum


Fonksiyonun parametre aldığı durum


Fonksiyonun hata verdiği durum



Soru 4:
Özyinelemenin avantajlarından biri aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Daha fazla bellek kullanımı


Kodun sadeleşmesi


Daha yavaş çalışması


Hata ayıklamanın kolay olması


Sonsuz döngü riski



Soru 5:
Aşağıdakilerden hangisi özyinelemenin dezavantajıdır?

(Çoktan Seçmeli)


Kodun kısa olması


Karmaşık problemlerde kolaylık


Fazla bellek kullanımı


Doğal modelleme


Alt problemlere bölünebilme



Soru 6:
Özyineleme ile çözülebilecek bir problem aşağıdakilerden hangisidir?

(Çoktan Seçmeli)


Faktöriyel hesaplama


Dosya açma


Ekrana yazı yazma


Bellek tahsisi


Klavye girişi



Soru 7:
Özyinelemeli fonksiyonlarda temel durum unutulursa ne olur?

(Çoktan Seçmeli)


Program daha hızlı çalışır


Sonsuz özyineleme ve stack overflow oluşur


Bellek tasarrufu sağlanır


Kod daha okunaklı olur


Hiçbir şey olmaz



Soru 8:
Aşağıdakilerden hangisi özyinelemeli bir algoritmanın iteratif bir algoritmaya göre dezavantajıdır?

(Çoktan Seçmeli)


Daha az bellek kullanımı


Daha hızlı çalışması


Stack overflow riski


Kodun uzun olması


Daha az hata riski



Soru 9:
Fibonacci serisinin özyinelemeli tanımı nasıldır?

(Çoktan Seçmeli)


F(n) = n * F(n-1)


F(n) = n + F(n-1)


F(n) = F(n-1) - F(n-2)


F(n) = F(n-1) + F(n-2)


F(n) = n / F(n-1)



Soru 10:
Aşağıdakilerden hangisi özyineleme ile çözülebilen bir veri yapısı problemidir?

(Çoktan Seçmeli)


Dizi sıralama


Ağaç gezme


Dosya okuma


Bellek yönetimi


Klavye girişi
