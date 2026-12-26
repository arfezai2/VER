VERİ YAPILARI
14. Sıralama Algoritmalarının Karşılaştırılması
14. Sıralama Algoritmalarının Karşılaştırılması



Özlü Söz
 
 

“Sıralama algoritmasının seçimi, verilerin özelliklerine ve uygulamanın gereksinimlerine bağlıdır.”

Niklaus Wirth

 

 


Kazanımlar
1. Farklı sıralama algoritmalarının zaman ve bellek karmaşıklıklarını karşılaştırabilir.

2. Hangi sıralama algoritmasının hangi durumlarda tercih edilmesi gerektiğini açıklayabilir.

3. Merge Sort ve Quick Sort gibi karmaşık sıralama algoritmalarının temel prensiplerini özetleyebilir.

4. Farklı sıralama algoritmalarını aynı veri üzerinde uygulayarak performanslarını gözlemleyebilir.

5. Sıralama algoritması seçiminin veri yapısı, kararlılık ve bellek kısıtları gibi faktörlere göre nasıl değiştiğini değerlendirebilir.

6.

 


Birlikte Düşünelim
 
 

1. Neden tek bir sıralama algoritması her durumda en iyi performansı göstermez?

2. Merge Sort ve Quick Sort’un avantajları ve dezavantajları nelerdir? Hangi durumlarda biri diğerine tercih edilir?

3. Kararlılık (stability) ve yerinde (in-place) olma özellikleri, algoritma seçimini nasıl etkiler?

4. Büyük veri setlerinde bellek kısıtları ve işlem süresi göz önüne alındığında hangi algoritmalar daha uygundur?

5. Gerçek hayatta kullanılan modern sıralama fonksiyonları (ör. std::sort) neden birden fazla algoritmayı birleştirerek çalışır?

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, temel sıralama algoritmalarının (Bubble Sort, Selection Sort, Insertion Sort) nasıl çalıştığını ve hangi durumlarda kullanıldığını gözden geçirilmeli. Sıralama işleminin, veri analizi ve algoritma verimliliği açısından neden önemli olduğunu tekrar düşünülmeli.

Farklı sıralama algoritmalarının zaman ve bellek karmaşıklıklarının, veri büyüklüğü ve uygulama gereksinimlerine göre nasıl değişebileceğini anlamaya hazır olun. Ayrıca, kararlılık ve yerinde (in-place) çalışma gibi kavramların, algoritma seçimini nasıl etkilediğini gözlemlemeye çalışılmalı.

Bu bölümde hem temel hem de karmaşık sıralama algoritmalarını karşılaştırarak, gerçek hayatta doğru algoritma seçimi yapabilmek için gerekli bilgi ve bakış açısı hedeflenmektedir.

 

 

 

14.1. Sıralama Algoritmalarının Zaman ve Bellek Karmaşıklıkları
14.1.1. Temel Karmaşıklık Kavramları
· Zaman Karmaşıklığı (Time Complexity): Algoritmanın çalışması için gereken adım sayısı (girdi büyüklüğüne göre) (Ak, 2019).

· Bellek Karmaşıklığı (Space Complexity): Algoritmanın çalışması için gereken ek bellek miktarı.

14.1.2. Temel ve Karmaşık Sıralama Algoritmalarının Analizi
Tablo 14.1: Sıralama Algoritmalarının Zaman ve Bellek Karmaşıklıkları

Algoritma

En İyi Durum

Ortalama Durum

En Kötü Durum

Bellek Karmaşıklığı

Kararlılık

Yerinde (In-place)

Bubble Sort

O(n)

O(n²)

O(n²)

O(1)

Evet

Evet

Selection Sort

O(n²)

O(n²)

O(n²)

O(1)

Hayır

Evet

Insertion Sort

O(n)

O(n²)

O(n²)

O(1)

Evet

Evet

Merge Sort

O(n log n)

O(n log n)

O(n log n)

O(n)

Evet

Hayır

Quick Sort

O(n log n)

O(n log n)

O(n²)

O(log n)

Hayır

Evet

Heap Sort

O(n log n)

O(n log n)

O(n log n)

O(1)

Hayır

Evet

Notlar:

· Kararlı algoritmalar, aynı anahtara sahip elemanların sırasını korur (Bayram, 2025).

· Yerinde (in-place) algoritmalar, ek olarak büyük bir dizi kullanmaz.

14.2. Hangi Algoritma Ne Zaman Tercih Edilir?
14.2.1. Küçük Veri Setleri
· Insertion Sort ve Bubble Sort: Küçük ve neredeyse sıralı dizilerde hızlı ve basit.

· Selection Sort: Kararlılık gerekmiyorsa ve bellek kısıtlıysa.

14.2.2. Büyük Veri Setleri
· Merge Sort: Büyük, kararlılık gerektiren ve harici (diskte) sıralama için idealdir.

· Quick Sort: Bellek kısıtlıysa ve ortalama durumda hızlı sıralama isteniyorsa.

· Heap Sort: Ekstra bellek kullanmadan O(n log n) sıralama gerektiğinde.

14.2.3. Kararlılık ve Bellek Kısıtları
· Kararlılık önemliyse: Merge Sort, Insertion Sort, Bubble Sort.

· Bellek kısıtlıysa: Quick Sort, Heap Sort, Insertion Sort.

14.2.4. Gerçek Hayat Senaryoları
Senaryo

Tercih Edilen Algoritma

Gerekçe

Küçük, neredeyse sıralı dizi

Insertion Sort

O(n) performans, kararlılık

Büyük, kararlılık önemli

Merge Sort

Kararlı, O(n log n)

Büyük, bellek kısıtlı

Heap Sort, Quick Sort

O(n log n), in-place

Harici sıralama (diskte)

Merge Sort

Parçalı sıralama, kararlılık

Gerçek zamanlı sistem

Heap Sort

Kestirilebilir performans

 

14.3. Karmaşık Sıralama Algoritmaları
14.3.1. Merge Sort
· Böl ve yönet (divide and conquer) yaklaşımı (Kulcu, 2022).

· Dizi ikiye bölünür, alt diziler sıralanır ve birleştirilir.

· Kararlı, O(n log n), ekstra O(n) bellek.

· Büyük veri setlerinde ve harici sıralamada çok etkilidir.

Kod Örneği:

void merge(int dizi[], int sol, int orta, int sag) { 

 int n1 = orta - sol + 1; 

 int n2 = sag - orta; 

 int* L = new int[n1]; 

 int* R = new int[n2]; 

 for (int i = 0; i < n1; i++) L[i] = dizi[sol + i]; 

 for (int j = 0; j < n2; j++) R[j] = dizi[orta + 1 + j]; 

 int i = 0, j = 0, k = sol; 

 while (i < n1 && j < n2) { 

 if (L[i] <= R[j]) dizi[k++] = L[i++]; 

 else dizi[k++] = R[j++]; 

 } 

 while (i < n1) dizi[k++] = L[i++]; 

 while (j < n2) dizi[k++] = R[j++]; 

 delete[] L; delete[] R; 

} 

void mergeSort(int dizi[], int sol, int sag) { 

 if (sol < sag) { 

 int orta = sol + (sag - sol) / 2; 

 mergeSort(dizi, sol, orta); 

 mergeSort(dizi, orta + 1, sag); 

 merge(dizi, sol, orta, sag); 

 } 

} 

14.3.2. Quick Sort
· Bir pivot seçilir, dizi pivot’tan küçük ve büyük olarak ikiye ayrılır (Yasin Hoca).

· Alt dizilerde aynı işlem tekrarlanır.

· Ortalama O(n log n), en kötü durumda O(n²).

· Yerinde (in-place), genellikle çok hızlı.

· Kararlı değildir.

Kod Örneği:

int partition(int dizi[], int low, int high) { 

 int pivot = dizi[high]; 

 int i = low - 1; 

 for (int j = low; j < high; j++) { 

 if (dizi[j] < pivot) { 

 i++; 

 swap(dizi[i], dizi[j]); 

 } 

 } 

 swap(dizi[i + 1], dizi[high]); 

 return i + 1; 

} 

void quickSort(int dizi[], int low, int high) { 

 if (low < high) { 

 int pi = partition(dizi, low, high); 

 quickSort(dizi, low, pi - 1); 

 quickSort(dizi, pi + 1, high); 

 } 

} 

 

14.4. Farklı Sıralama Algoritmalarını Aynı Veri Üzerinde Karşılaştırma
Kod Örneği: Ana program

#include <iostream> 

#include <ctime> 

using namespace std; 

// Bubble Sort 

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

// Selection Sort 

void selectionSort(int dizi[], int n) { 

 for (int i = 0; i < n-1; i++) { 

 int min_idx = i; 

 for (int j = i+1; j < n; j++) 

 if (dizi[j] < dizi[min_idx]) 

 min_idx = j; 

 swap(dizi[i], dizi[min_idx]); 

 } 

} 

// Insertion Sort 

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

// Merge Sort 

void merge(int dizi[], int sol, int orta, int sag) { 

 int n1 = orta - sol + 1; 

 int n2 = sag - orta; 

 int* L = new int[n1]; 

 int* R = new int[n2]; 

 for (int i = 0; i < n1; i++) L[i] = dizi[sol + i]; 

 for (int j = 0; j < n2; j++) R[j] = dizi[orta + 1 + j]; 

 int i = 0, j = 0, k = sol; 

 while (i < n1 && j < n2) { 

 if (L[i] <= R[j]) dizi[k++] = L[i++]; 

 else dizi[k++] = R[j++]; 

 } 

 while (i < n1) dizi[k++] = L[i++]; 

 while (j < n2) dizi[k++] = R[j++]; 

 delete[] L; delete[] R; 

} 

void mergeSort(int dizi[], int sol, int sag) { 

 if (sol < sag) { 

 int orta = sol + (sag - sol) / 2; 

 mergeSort(dizi, sol, orta); 

 mergeSort(dizi, orta + 1, sag); 

 merge(dizi, sol, orta, sag); 

 } 

} 

// Quick Sort 

int partition(int dizi[], int low, int high) { 

 int pivot = dizi[high]; 

 int i = low - 1; 

 for (int j = low; j < high; j++) { 

 if (dizi[j] < pivot) { 

 i++; 

 swap(dizi[i], dizi[j]); 

 } 

 } 

 swap(dizi[i + 1], dizi[high]); 

 return i + 1; 

} 

void quickSort(int dizi[], int low, int high) { 

 if (low < high) { 

 int pi = partition(dizi, low, high); 

 quickSort(dizi, low, pi - 1); 

 quickSort(dizi, pi + 1, high); 

 } 

} 

void yazdir(int dizi[], int n) { 

 for (int i = 0; i < n; i++) 

 cout << dizi[i] << " "; 

 cout << endl; 

} 

void kopyala(int* kaynak, int* hedef, int n) { 

 for (int i = 0; i < n; i++) 

 hedef[i] = kaynak[i]; 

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

 int* dizi4 = new int[n]; 

 int* dizi5 = new int[n]; 

 kopyala(dizi, dizi1, n); 

 kopyala(dizi, dizi2, n); 

 kopyala(dizi, dizi3, n); 

 kopyala(dizi, dizi4, n); 

 kopyala(dizi, dizi5, n); 

 clock_t start, end; 

 start = clock(); 

 bubbleSort(dizi1, n); 

 end = clock(); 

 cout << "Bubble Sort: "; 

 yazdir(dizi1, n); 

 cout << "Süre: " << double(end - start) / CLOCKS_PER_SEC << " sn\n"; 

 start = clock(); 

 selectionSort(dizi2, n); 

 end = clock(); 

 cout << "Selection Sort: "; 

 yazdir(dizi2, n); 

 cout << "Süre: " << double(end - start) / CLOCKS_PER_SEC << " sn\n"; 

 start = clock(); 

 insertionSort(dizi3, n); 

 end = clock(); 

 cout << "Insertion Sort: "; 

 yazdir(dizi3, n); 

 cout << "Süre: " << double(end - start) / CLOCKS_PER_SEC << " sn\n"; 

 start = clock(); 

 mergeSort(dizi4, 0, n-1); 

 end = clock(); 

 cout << "Merge Sort: "; 

 yazdir(dizi4, n); 

 cout << "Süre: " << double(end - start) / CLOCKS_PER_SEC << " sn\n"; 

 start = clock(); 

 quickSort(dizi5, 0, n-1); 

 end = clock(); 

 cout << "Quick Sort: "; 

 yazdir(dizi5, n); 

 cout << "Süre: " << double(end - start) / CLOCKS_PER_SEC << " sn\n"; 

 delete[] dizi; 

 delete[] dizi1; 

 delete[] dizi2; 

 delete[] dizi3; 

 delete[] dizi4; 

 delete[] dizi5; 

 return 0; 

} 

 

14.5. Hatalar, İpuçları ve İleri Düzey Notlar
· Pivot Seçimi (Quick Sort): Kötü pivot seçimi (ör. sıralı dizi) O(n²) performansa yol açar. Rastgele pivot veya median-of-three seçimi önerilir.

· Bellek Kullanımı: Merge Sort, O(n) ek bellek gerektirir. Quick Sort, in-place çalışır ama özyineleme derinliği O(log n) kadar stack kullanır.

· Kararlılık: Merge Sort kararlıdır, Quick Sort ve Heap Sort değildir.

· Gerçek Hayat: Modern kütüphanelerde (ör. C++ STL std::sort), genellikle introsort (quick + heap + insertion) kullanılır.

· Küçük Dizilerde: Insertion Sort, küçük dizilerde Merge/Quick Sort’tan daha hızlı olabilir.

 


Bölüm Özeti
Bu bölümde, farklı sıralama algoritmalarının zaman ve bellek karmaşıklıkları, kararlılık ve yerinde (in-place) çalışma gibi temel özellikleri karşılaştırmalı olarak ele alındı. Sıralama algoritmalarının performansının, veri büyüklüğü, veri yapısı, kararlılık gereksinimi ve bellek kısıtları gibi faktörlere göre değişebileceği vurgulandı.

Bubble Sort, Selection Sort ve Insertion Sort gibi temel algoritmaların yanı sıra, Merge Sort ve Quick Sort gibi daha karmaşık ve verimli algoritmaların da çalışma prensipleri, avantajları ve dezavantajları detaylı olarak açıklandı. Tablo ve örneklerle, her algoritmanın en iyi, ortalama ve en kötü durum zaman karmaşıklıkları ile bellek gereksinimleri karşılaştırıldı.

Merge Sort’un kararlı ve büyük veri setlerinde etkili olduğu, ancak ek bellek gerektirdiği belirtildi. Quick Sort’un ise genellikle çok hızlı ve yerinde çalıştığı, fakat en kötü durumda O(n²) zaman karmaşıklığına sahip olabileceği ve kararlı olmadığı vurgulandı. Heap Sort, büyük veri setlerinde ekstra bellek kullanmadan O(n log n) performans sunmasıyla öne çıktı.

Bölümde ayrıca, hangi algoritmanın hangi durumlarda tercih edilmesi gerektiği, kararlılık ve bellek kısıtlarının seçimdeki rolü, gerçek hayat senaryoları ve modern kütüphanelerde (ör. C++ STL std::sort) neden birden fazla algoritmanın bir arada kullanıldığı gibi konulara da değinildi.

Uygulama kısmında, farklı sıralama algoritmalarının aynı veri üzerinde çalıştırılarak performanslarının karşılaştırılması sağlandı ve elde edilen sonuçlar analiz edildi.

 


Kaynakça
Ak, H. (2019). Sıralama algoritmalarının karşılaştırılması. https://halisak.medium.com/s%C4%B1ralama-algoritmalar%C4%B1n%C4%B1n-kar%C5%9F%C4%B1la%C5%9Ft%C4%B1r%C4%B1lmas%C4%B1-dae2a88de6b

Bayram, A. (2025). Sıralama algoritmaları: Python ile örnekler ve anlatım. https://alibayram-02.medium.com/s%C4%B1ralama-algoritmaları-python-ile-%C3%B6rnekler-ve-anlat%C4%B1m-0766d56b0aea

Kulcu, S. (2022). Bölüm 2: Sıralama algoritmaları (PDF). My Lecture Library. https://sercankulcu.github.io/files/algorithms/slides/Bolum_02_Siralama.pdf

Ozdamar, Y. (2020). Sıralama algoritmaları nelerdir? Nasıl çalışırlar? Teknoloji.org. https://www.teknoloji.org/siralama-algoritmalari-nelerdir-nasil-calisirlar/

Yasin Hoca. (2016). Sıralama algoritmaları. http://www.yasinhoca.com/2016/11/sralama-algoritmalar.html

VERİ YAPILARI
14. Sıralama Algoritmalarının Karşılaştırılması
Soru 1:
Zaman karmaşıklığı nedir?

(Çoktan Seçmeli)


Algoritmanın kullandığı bellek miktarı


Algoritmanın kararlılığı


Algoritmanın doğruluğu


Algoritmanın kod uzunluğu


Algoritmanın çalışması için gereken adım sayısı



Soru 2:
Bellek karmaşıklığı nedir?

(Çoktan Seçmeli)


Algoritmanın çalışma süresi


Algoritmanın kullandığı ek bellek miktarı


Algoritmanın kararlılığı


Algoritmanın doğruluğu


Algoritmanın kod uzunluğu



Soru 3:
Aşağıdaki algoritmalardan hangisi kararlıdır?

(Çoktan Seçmeli)


Merge Sort


Selection Sort


Heap Sort


Quick Sort


Heap Sort ve Quick Sort



Soru 4:
Hangi algoritma in-place (yerinde) değildir?

(Çoktan Seçmeli)


Bubble Sort


Insertion Sort


Quick Sort


Merge Sort


Selection Sort



Soru 5:
Quick Sort algoritmasının en kötü durum zaman karmaşıklığı nedir?

(Çoktan Seçmeli)


O(n)


O(n log n)


O(n²)


O(log n)


O(1)



Soru 6:
Merge Sort algoritmasının bellek karmaşıklığı nedir?

(Çoktan Seçmeli)


O(1)


O(log n)


O(n²)


O(n)


O(n log n)



Soru 7:
Hangi algoritma genellikle küçük ve neredeyse sıralı dizilerde tercih edilir?

(Çoktan Seçmeli)


Heap Sort


Merge Sort


Insertion Sort


Quick Sort


Radix Sort



Soru 8:
Büyük, kararlılık gerektiren ve harici sıralama için en uygun algoritma hangisidir?

(Çoktan Seçmeli)


Bubble Sort


Merge Sort


Quick Sort


Heap Sort


Selection Sort



Soru 9:
Quick Sort algoritmasında pivot seçiminin önemi nedir?

(Çoktan Seçmeli)


Bellek kullanımını azaltır


Kararlılığı artırır


Kodun okunabilirliğini artırır


Hiçbir etkisi yoktur


Performansı doğrudan etkiler



Soru 10:
Heap Sort algoritmasının bellek karmaşıklığı nedir?

(Çoktan Seçmeli)


O(1)


O(n)


O(log n)


O(n²)


O(n log n)
