VERİ YAPILARI
13. Sıralama Algoritmaları
13. Sıralama Algoritmaları



Özlü Söz

Kazanımlar

Birlikte Düşünelim
 
 

1. Bubble Sort, Selection Sort ve Insertion Sort algoritmalarının hangi durumlarda tercih edilmesi daha uygundur?

2. Sıralama algoritmalarında kararlılık (stability) neden önemlidir ve hangi uygulamalarda kritik rol oynar?

3. Büyük veri setlerinde bu temel sıralama algoritmalarının verimsiz olmasının sebepleri nelerdir?

4. Bubble Sort’ta erken çıkış (swapped kontrolü) neden performansı artırır?

5. Modern programlama dillerinde yerleşik sıralama fonksiyonları (ör. std::sort) genellikle hangi gelişmiş algoritmaları kullanır ve neden?

 

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, diziler ve temel algoritma kavramları hakkında bilgi sahibi olunmalı. Daha önce öğrendiğiniz arama ve veri işleme işlemlerinin, verinin sıralı olup olmamasına göre nasıl değiştiğini düşünülmeli.

Sıralama, bilgisayar bilimlerinde en sık karşılaşılan ve birçok algoritmanın temelini oluşturan bir işlemdir. Farklı sıralama algoritmalarının, veri yapısına ve uygulama amacına göre nasıl avantajlar ve dezavantajlar sunduğunu gözlemlenecektir.

Bu bölümde, temel sıralama algoritmalarını öğrenerek, verileri daha verimli işleyebilecek ve algoritma analizinde önemli bir adım atmış olacaksınız.

 

 

 

13.1. Sıralama Algoritmalarına Giriş
13.1.1. Sıralama Tanımı
Sıralama (sorting), bir veri kümesindeki elemanların belirli bir düzene (genellikle artan veya azalan) göre yeniden düzenlenmesidir (Yurtaslan, 2024). Sıralama, arama, veri analizi ve algoritma verimliliği için temel bir işlemdir (Bayram, 2025).

13.1.2. Sıralama Algoritmalarının Önemi
· Veri Arama: Sıralı veri üzerinde arama algoritmaları (ör. binary search) daha hızlı çalışır.

· Veri Analizi: Sıralı veri, istatistiksel analiz ve raporlama için gereklidir.

· Algoritma Verimliliği: Birçok algoritma, verinin sıralı olmasını varsayar.

Tablo 13.1: Sıralama Algoritmalarının Sınıflandırılması

Kriter

Açıklama

Kararlı (Stable)

Aynı anahtara sahip elemanların sırası korunur

Yerinde (In-place)

Ekstra bellek kullanmaz (O(1) alan)

Zaman Karmaşıklığı

Ortalama, en iyi, en kötü durum

 

13.2. Temel Sıralama Algoritmaları
Bu bölümde üç temel sıralama algoritmasını inceleyeceğiz: Bubble Sort, Selection Sort, Insertion Sort (Teknik Zeka Net, 2024).

13.2.1. Bubble Sort (Kabarcık Sıralama)
Bubble Sort, bitişik elemanları karşılaştırır ve gerekirse yer değiştirir. Her geçişte en büyük eleman sona "kabarcık" gibi çıkar (Ozdamar, 2020).

Örnek:

Dizi: [5, 2, 9, 1, 5]

Ø 5 ve 2 karşılaştırılır, yer değiştirir: [2, 5, 9, 1, 5]

Ø 5 ve 9 karşılaştırılır, değişmez.

Ø 9 ve 1 karşılaştırılır, yer değiştirir: [2, 5, 1, 9, 5]

Ø 9 ve 5 karşılaştırılır, yer değiştirir: [2, 5, 1, 5, 9]

Sonraki geçişlerde işlem tekrarlanır.

 

Kod Örneği:

void bubbleSort(int dizi[], int n) { 

 for (int i = 0; i < n-1; i++) { 

 bool swapped = false; 

 for (int j = 0; j < n-i-1; j++) { 

 if (dizi[j] > dizi[j+1]) { 

 swap(dizi[j], dizi[j+1]); 

 swapped = true; 

 } 

 } 

 if (!swapped) break; // Erken çıkış 

 } 

} 

Tablo 13.2: Bubble Sort Özellikler ve Analiz

Özellik

Açıklama

Kararlı

Evet

Yerinde

Evet

Ortalama Durum

O(n²)

En İyi Durum

O(n) (sıralıysa)

En Kötü Durum

O(n²)

Ekstra Alan

O(1)

 

13.2.2. Selection Sort (Seçmeli Sıralama)
Her geçişte kalan dizinin en küçük elemanını bulur ve başa alır (Kuzucu, 2011).

Örnek:

Dizi: [5, 2, 9, 1, 5]

Ø En küçük (1) bulunur, başa alınır: [1, 2, 9, 5, 5]

Ø Kalan dizide en küçük (2) zaten yerinde.

Ø Kalan dizide en küçük (5) 9 ile yer değiştirir: [1, 2, 5, 9, 5]

Ø Son olarak 5 ve 9 yer değiştirir: [1, 2, 5, 5, 9]

 

Kod Örneği:

void selectionSort(int dizi[], int n) { 

 for (int i = 0; i < n-1; i++) { 

 int min_idx = i; 

 for (int j = i+1; j < n; j++) 

 if (dizi[j] < dizi[min_idx]) 

 min_idx = j; 

 swap(dizi[i], dizi[min_idx]); 

 } 

} 

 

Tablo 13.3: Selection Sort Özellikler ve Analiz

Özellik

Açıklama

Kararlı

Hayır (genellikle)

Yerinde

Evet

Ortalama Durum

O(n²)

En İyi Durum

O(n²)

En Kötü Durum

O(n²)

Ekstra Alan

O(1)

 

13.2.3. Insertion Sort (Eklemeli Sıralama)
Diziyi iki parçaya böler: sıralı ve sırasız. Sırasızdan bir eleman alır, sıralı kısımda uygun yere ekler (Kuzucu, 2011).

Örnek:

Dizi: [5, 2, 9, 1, 5]

Ø 2, 5’in önüne eklenir: [2, 5, 9, 1, 5]

Ø 9, yerinde kalır.

Ø 1, başa eklenir: [1, 2, 5, 9, 5]

Ø 5, 9’un önüne eklenir: [1, 2, 5, 5, 9]

Kod Örneği:

void insertionSort(int dizi[], int n) { 

 for (int i = 1; i < n; i++) { 

 int key = dizi[i]; 

 int j = i - 1; 

 while (j >= 0 && dizi[j] > key) { 

 dizi[j + 1] = dizi[j]; 

 j--; 

 } 

 dizi[j + 1] = key; } }

Tablo 13.3: Insertion Sort Özellikler ve Analiz

Özellik

Açıklama

Kararlı

Evet

Yerinde

Evet

Ortalama Durum

O(n²)

En İyi Durum

O(n) (sıralıysa)

En Kötü Durum

O(n²)

Ekstra Alan

O(1)

 

13.3. Sıralama Algoritmalarının İşlem Adımları
13.3.1. Bubble Sort İşlem Adımları
Her geçişte en büyük eleman sona "kabarcık" gibi çıkar.

Örnek:

Başlangıç: [5, 2, 9, 1, 5]

1. Geçiş: [2, 5, 1, 5, 9]

2. Geçiş: [2, 1, 5, 5, 9]

3. Geçiş: [1, 2, 5, 5, 9]

4. Geçiş: [1, 2, 5, 5, 9] (sıralı)

13.3.2. Selection Sort İşlem Adımları
Her adımda kalan dizinin en küçüğü başa alınır.

Örnek:

Başlangıç: [5, 2, 9, 1, 5]

1. Adım: [1, 2, 9, 5, 5]

2. Adım: [1, 2, 9, 5, 5]

3. Adım: [1, 2, 5, 9, 5]

4. Adım: [1, 2, 5, 5, 9]

13.3.3. Insertion Sort İşlem Adımları
Her adımda bir eleman sıralı kısma eklenir.

Örnek:

Başlangıç: [5, 2, 9, 1, 5]

1. Adım: [2, 5, 9, 1, 5]

2. Adım: [2, 5, 9, 1, 5]

3. Adım: [1, 2, 5, 9, 5]

4. Adım: [1, 2, 5, 5, 9]

 

13.4. Uygulama: C++ ile Sıralama Algoritmalarını Uygulama
Kod Örneği: Ana Program

#include <iostream> 

using namespace std; 

void bubbleSort(int dizi[], int n) { 

 for (int i = 0; i < n-1; i++) { 

 bool swapped = false; 

 for (int j = 0; j < n-i-1; j++) { 

 if (dizi[j] > dizi[j+1]) { 

 swap(dizi[j], dizi[j+1]); 

 swapped = true; 

 } 

 } 

 if (!swapped) break; 

 } 

} 

void selectionSort(int dizi[], int n) { 

 for (int i = 0; i < n-1; i++) { 

 int min_idx = i; 

 for (int j = i+1; j < n; j++) 

 if (dizi[j] < dizi[min_idx]) 

 min_idx = j; 

 swap(dizi[i], dizi[min_idx]); 

 } 

} 

void insertionSort(int dizi[], int n) { 

 for (int i = 1; i < n; i++) { 

 int key = dizi[i]; 

 int j = i - 1; 

 while (j >= 0 && dizi[j] > key) { 

 dizi[j + 1] = dizi[j]; 

 j--; 

 } 

 dizi[j + 1] = key; 

 } 

} 

void yazdir(int dizi[], int n) { 

 for (int i = 0; i < n; i++) 

 cout << dizi[i] << " "; 

 cout << endl; 

} 

int main() { 

 int n; 

 cout << "Dizi boyutunu girin: "; 

 cin >> n; 

 int* dizi = new int[n]; 

 cout << "Dizi elemanlarını girin:\n"; 

 for (int i = 0; i < n; i++) 

 cin >> dizi[i]; 

 int* dizi1 = new int[n]; 

 int* dizi2 = new int[n]; 

 int* dizi3 = new int[n]; 

 for (int i = 0; i < n; i++) { 

 dizi1[i] = dizi2[i] = dizi3[i] = dizi[i]; 

 } 

 cout << "Bubble Sort: "; 

 bubbleSort(dizi1, n); 

 yazdir(dizi1, n); 

 cout << "Selection Sort: "; 

 selectionSort(dizi2, n); 

 yazdir(dizi2, n); 

 cout << "Insertion Sort: "; 

 insertionSort(dizi3, n); 

 yazdir(dizi3, n); 

 delete[] dizi; 

 delete[] dizi1; 

 delete[] dizi2; 

 delete[] dizi3; 

 return 0; 

} 

 

13.5. Hatalar, İpuçları ve İleri Düzey Notlar
· Kararlılık: Bubble ve Insertion Sort kararlıdır, Selection Sort genellikle değildir.

· Küçük Veri Setleri: Bu algoritmalar küçük veri setlerinde hızlı ve basittir, büyük veri setlerinde verimsizdir.

· Erken Çıkış: Bubble Sort’ta swapped kontrolü ile sıralı dizide erken çıkış sağlanabilir.

· Yerinde Sıralama: Üç algoritma da ekstra alan kullanmaz (in-place).

· Modern C++: std::sort (genellikle quick sort, merge sort veya introsort kullanır) büyük veri setleri için daha uygundur.

 


Bölüm Özeti
Bu bölümde, sıralama (sorting) kavramı ve temel sıralama algoritmaları ayrıntılı olarak incelendi. Sıralamanın, bir veri kümesindeki elemanları belirli bir düzene (genellikle artan veya azalan) göre yeniden düzenleme işlemi olduğu ve arama, veri analizi, algoritma verimliliği gibi alanlarda temel bir rol oynadığı vurgulandı. Sıralama algoritmalarının sınıflandırılması, kararlılık (stable), yerinde (in-place) olma ve zaman karmaşıklığı kriterlerine göre yapıldı.

Üç temel sıralama algoritması olan Bubble Sort (Kabarcık Sıralama), Selection Sort (Seçmeli Sıralama) ve Insertion Sort (Eklemeli Sıralama) detaylı olarak ele alındı. Her algoritmanın çalışma prensibi adım adım örneklerle açıklandı ve C++ kodları sunulmuştur.

Uygulama bölümünde, C++ ile bu sıralama algoritmalarının nasıl uygulanacağı tam programlarla gösterildi. Ayrıca, dizinin boyutunu ve elemanlarını kullanıcıdan alarak farklı sıralama algoritmalarının nasıl çalıştığı gözlemlendi.

Bölümün sonunda, sıralama algoritmalarıyla ilgili hatalar, ipuçları ve ileri düzey notlar paylaşıldı. Kararlılığın önemi, küçük veri setlerinde bu algoritmaların hızlı ve basit olduğu, büyük veri setlerinde ise verimsiz oldukları vurgulandı. Bubble Sort’ta erken çıkışın performansı nasıl artırdığı ve modern C++’ta std::sort fonksiyonunun (genellikle quicksort, mergesort veya introsort kullanır) büyük veri setleri için daha uygun olduğu belirtildi.

 


Kaynakça
Yurtaslan, N. O. (2024). O (n²) sıralama algoritmaları: Örnek senaryo ve çözümler. https://nurhayatyurtaslan.medium.com/o-n%C2%B2-s%C4%B1ralama-algoritmalar%C4%B1-%C3%B6rnek-senaryo-ve-%C3%A7%C3%B6z%C3%BCmler-720a54600fb9

Bayram, A. (2025). Sıralama algoritmaları: Python ile örnekler ve anlatım. https://alibayram-02.medium.com/s%C4%B1ralama-algoritmaları-python-ile-%C3%B6rnekler-ve-anlat%C4%B1m-0766d56b0aea

Şeker, Ş. E. (2008). Sıralama algoritmaları (sorting algorithms). Bilgisayar Kavramları. https://bilgisayarkavramlari.com/2008/08/09/siralama-algoritmalari-sorting-algorithms/

Teknik Zeka Net. (2024). Sıralama algoritmaları: Temel kavramlar ve örnekler. https://teknikzeka.net/s%C4%B1ralama-algoritmalar%C4%B1-temel-kavramlar-ve-%C3%B6rnekler

Ozdamar, Y. (2020). Sıralama algoritmaları nelerdir? Nasıl çalışırlar? Teknoloji.org. https://www.teknoloji.org/siralama-algoritmalari-nelerdir-nasil-calisirlar/

Kuzucu, S. (2011). Sıralama algoritmaları. https://serdarkuzucu.com/siralama-algoritmalari/

VERİ YAPILARI
13. Sıralama Algoritmaları
Soru 1:
Sıralama (sorting) işleminin temel amacı nedir?

(Çoktan Seçmeli)


Verileri silmek


Verileri şifrelemek


Verileri çoğaltmak


Verileri rastgeleleştirmek


Verileri belirli bir düzene göre düzenlemek



Soru 2:
Sıralı veri üzerinde hangi arama algoritması daha hızlı çalışır?

(Çoktan Seçmeli)


Binary search


Linear search


Hash search


BFS


DFS



Soru 3:
Bubble Sort algoritmasının temel çalışma prensibi nedir?

(Çoktan Seçmeli)


En küçük elemanı sona taşır


Her adımda diziyi ikiye böler


Her elemanı sıralı kısma ekler


Bitişik elemanları karşılaştırıp yer değiştirir


Rastgele yer değiştirir



Soru 4:
Selection Sort algoritmasında her adımda ne yapılır?

(Çoktan Seçmeli)


En büyük eleman başa alınır


En küçük eleman sona alınır


Kalan dizinin en küçük elemanı başa alınır


Bitişik elemanlar karşılaştırılır


Sadece ilk iki eleman karşılaştırılır



Soru 5:
Insertion Sort algoritmasında hangi işlem yapılır?

(Çoktan Seçmeli)


Her eleman rastgele bir yere eklenir


Sıralı kısma uygun yere ekleme yapılır


En büyük eleman sona alınır


En küçük eleman başa alınır


Elemanlar ters çevrilir



Soru 6:
Bubble Sort algoritmasının en iyi durum karmaşıklığı nedir?

(Çoktan Seçmeli)


O(1)


O(n)


O(n log n)


O(n²)


O(log n)



Soru 7:
Selection Sort algoritmasının ortalama ve en kötü durum karmaşıklığı nedir?

(Çoktan Seçmeli)


O(n)


O(n log n)


O(n²)


O(log n)


O(n!)



Soru 8:
Insertion Sort algoritmasının en iyi durumda karmaşıklığı nedir?

(Çoktan Seçmeli)


O(n)


O(1)


O(n log n)


O(n²)


O(log n)



Soru 9:
Aşağıdakilerden hangisi kararlı (stable) bir sıralama algoritmasıdır?

(Çoktan Seçmeli)


Bubble Sort


Selection Sort


Insertion Sort


A ve C


B ve C



Soru 10:
Üç temel sıralama algoritmasında (Bubble, Selection, Insertion) hangisi genellikle kararlı değildir?

(Çoktan Seçmeli)


Bubble Sort


Insertion Sort


Hepsi kararlı


Hiçbiri kararlı değil


Selection Sort
