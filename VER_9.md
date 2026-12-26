VERİ YAPILARI
9. Kuyruk Veri Yapısı
9. Kuyruk Veri Yapısı



Özlü Söz
 
 

“Kuyruklar, veri yapıları dünyasındaki düzen çizgileridir.”

Robert Lafore

 

 


Kazanımlar
1. Kuyruk veri yapısının tanımını ve FIFO (First In, First Out) prensibini açıklayabilir.

2. Kuyrukta temel işlemleri (enqueue, dequeue) tanımlayabilecek ve uygulayabilir.

3. Kuyrukların yaygın kullanım alanlarını örneklerle açıklayabilir.

4. Çift uçlu kuyruk (deque) ve öncelikli kuyruk (priority queue) kavramlarını ayırt edebilir.

5. Kuyruk veri yapısını hem dizi hem de bağlı liste ile C++’ta implemente edebilir.

 


Birlikte Düşünelim
 
 

1. Kuyruklarda FIFO prensibi, hangi gerçek hayat uygulamalarında kritik bir avantaj sağlar?

2. Dizi ile kuyruk ve bağlı liste ile kuyruk implementasyonları arasında hangi durumlarda tercih yapmalısınız?

3. Queue overflow ve underflow hatalarını önlemek için hangi kontrolleri yapmak gerekir?

4. Çift uçlu kuyruk (deque) ve öncelikli kuyruk (priority queue) hangi problemlerin çözümünde klasik kuyruktan daha avantajlıdır?

5. Modern C++’da std::queue, std::deque ve std::priority_queue sınıflarını kullanmanın, manuel kuyruk implementasyonuna göre avantajları nelerdir?

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, veri yapılarında verilerin nasıl sıralandığını ve önceki haftalarda öğrendiğiniz yığın (stack) ve dizi kavramlarını gözden geçirilmeli. Farklı veri yapılarının, veriye erişim ve işlem sırasını nasıl etkilediğini düşünülmeli.

Kuyruk veri yapısı, verilerin bir uçtan eklenip diğer uçtan çıkarıldığı ve ilk girenin ilk çıktığı (FIFO) prensibiyle çalışır. Bu yaklaşım, gerçek hayatta sıra bekleme, işlem yönetimi ve kaynak paylaşımı gibi birçok uygulamada karşımıza çıkar.

Bu bölümde, kuyrukların temel prensiplerini, farklı türlerini ve C++ ile nasıl uygulanacağını öğrenerek, programlamada veri akışını ve işlem sırasını yönetmenin yollarını keşfedilecektir.

 

 

 

9.1. Kuyruk Nedir? FIFO (First In, First Out) Prensibi
9.1.1. Kuyruk Tanımı
Kuyruk (queue), veri ekleme işleminin bir uçtan (arka/tail), çıkarma işleminin ise diğer uçtan (ön/head) yapıldığı, ilk giren ilk çıkar (FIFO) prensibiyle çalışan bir veri yapısıdır (Kızıltaş, 2025). Yani, kuyruğa ilk eklenen eleman ilk çıkarılır.

 

 

Şekil 9.1: Kuyruk Yapısı

9.1.2. FIFO Prensibi
· Enqueue: Kuyruğun sonuna (tail) eleman ekleme

· Dequeue: Kuyruğun başından (head) eleman çıkarma

9.2. Kuyruk İşlemleri: enqueue, dequeue
9.2.1. enqueue (Ekleme)
Kuyruğun sonuna yeni bir eleman ekler.

Algoritma:

1. Kuyruk doluysa (diziyle implementasyonda), taşma (overflow) hatası ver.

2. Aksi halde, tail bir artırılır ve yeni eleman eklenir.

9.2.2. dequeue (Çıkarma)
Kuyruğun başındaki elemanı çıkarır ve döndürür.

Algoritma:

1. Kuyruk boşsa, taşma (underflow) hatası ver.

2. Aksi halde, head’deki eleman döndürülür ve head bir artırılır.

9.3. Kuyrukların Kullanım Alanları
· İşletim Sistemi Süreç Yönetimi: CPU zamanlayıcıda işlemler sırayla işlenir (Macit, 2021).

· Yazıcı Kuyruğu: Yazdırma işlemleri sırayla gerçekleştirilir.

· Ağ Paket Kuyruğu: Gelen veri paketleri sırayla işlenir.

· Müşteri Hizmetleri: Banka, market gibi yerlerde sırada bekleyen müşteriler.

· Genişlik Öncelikli Arama (BFS): Graf ve ağaç algoritmalarında.

Tablo 9.1: Kuyruk Kullanım Alanları

Kullanım Alanı

Açıklama

CPU zamanlayıcı

İşletim sistemi süreç yönetimi

Yazıcı kuyruğu

Yazdırma işlemlerinin sıralanması

Ağ paket kuyruğu

Paketlerin sıralı işlenmesi

Müşteri hizmetleri

Sırada bekleyen müşteriler

BFS algoritması

Genişlik öncelikli arama

 

9.4. Çift Uçlu Kuyruk (Deque) ve Öncelikli Kuyruk (Priority Queue)
9.4.1. Çift Uçlu Kuyruk (Deque)
· Tanım: Eleman ekleme ve çıkarma işlemlerinin hem baştan hem sondan yapılabildiği kuyruk türüdür (Melekhan, 2018).

· Kullanım Alanları: Palindrom kontrolü, öncelikli işlemler, veri tamponları.

 

Şekil 9.2: Deque

9.4.2. Öncelikli Kuyruk (Priority Queue)
· Tanım: Her elemanın bir öncelik değeri vardır; çıkarma işlemi en yüksek öncelikli elemandan yapılır.

· Kullanım Alanları: CPU scheduling, Dijkstra algoritması, acil servis sıralamaları.

9.5. Kuyrukların Dizi ve Bağlı Liste ile İmplementasyonu
9.5.1. Dizi ile Kuyruk (Statik Queue)
· Avantaj: Hızlı, basit, sabit boyutlu.

· Dezavantaj: Boyut sabittir, taşma riski vardır, elemanlar çıkarıldıkça baştaki alan boşa gider (bunu önlemek için dairesel kuyruk kullanılır).

 

 

Şekil 9.3: Dizi ile Kuyruk

Kod Örneği: Enqueue (Ekleme)

void enqueue(int queue[], int& tail, int eleman, int kapasite) { 

 if (tail == kapasite - 1) { 

 cout << "Queue overflow!" << endl; 

 return; 

 } 

 queue[++tail] = eleman; 

} 

Kod Örneği: Dequeue (Çıkarma)

int dequeue(int queue[], int& head, int tail) { 

 if (head > tail) { 

 cout << "Queue underflow!" << endl; 

 return -1; 

 } 

 return queue[head++]; 

} 

9.5.2. Bağlı Liste ile Kuyruk (Dinamik Queue)
· Avantaj: Boyut sınırsız (bellek yettiği sürece), dinamik (Yazılım Tüneli).

· Dezavantaj: Her eleman için ek işaretçi alanı gerekir.

 

Şekil 9.4: Bağlı Liste ile Kuyruk

Kod Örneği: Düğüm Tanımı

struct Node { 

 int data; 

 Node* next; 

}; 

 

Kod Örneği: Enqueue (Ekleme)

void enqueue(Node*& head, Node*& tail, int eleman) { 

 Node* yeni = new Node(); 

 yeni->data = eleman; 

 yeni->next = nullptr; 

 if (tail == nullptr) { 

 head = tail = yeni; 

 } else { 

 tail->next = yeni; 

 tail = yeni; 

 } 

} 

Kod Örneği: Dequeue (Çıkarma)

int dequeue(Node*& head, Node*& tail) { 

 if (head == nullptr) { 

 cout << "Queue underflow!" << endl; 

 return -1; 

 } 

 int veri = head->data; 

 Node* sil = head; 

 head = head->next; 

 if (head == nullptr) 

 tail = nullptr; 

 delete sil; 

 return veri; 

} 

 

9.6. Uygulama: C++ ile Kuyruk Veri Yapısı Oluşturma
9.6.1. Dizi ile Kuyruk Uygulaması
Kod Örneği:

#include <iostream> 

using namespace std; 

#define KAPASITE 100 

int main() { 

 int queue[KAPASITE]; 

 int head = 0, tail = -1; 

 int secim, eleman; 

 do { 

 cout << "1. Enqueue\n2. Dequeue\n3. Yazdir\n0. Cikis\nSecim: "; 

 cin >> secim; 

 switch (secim) { 

 case 1: 

 cout << "Eklenecek eleman: "; 

 cin >> eleman; 

 enqueue(queue, tail, eleman, KAPASITE); 

 break; 

 case 2: 

 cout << "Cikarilan: " << dequeue(queue, head, tail) << endl; 

 break; 

 case 3: 

 cout << "Queue: "; 

 for (int i = head; i <= tail; i++) 

 cout << queue[i] << " "; 

 cout << endl; 

 break; 

 } 

 } while (secim != 0); 

 return 0; 

} 

9.6.2. Bağlı Liste ile Kuyruk Uygulaması
Kod Örneği:

#include <iostream> 

using namespace std; 

 

struct Node { 

 int data; 

 Node* next; 

}; 

void enqueue(Node*& head, Node*& tail, int eleman) { 

 Node* yeni = new Node(); 

 yeni->data = eleman; 

 yeni->next = nullptr; 

 if (tail == nullptr) { 

 head = tail = yeni; 

 } else { 

 tail->next = yeni; 

 tail = yeni; 

 } 

} 

int dequeue(Node*& head, Node*& tail) { 

 if (head == nullptr) { 

 cout << "Queue underflow!" << endl; 

 return -1; 

 } 

 int veri = head->data; 

 Node* sil = head; 

 head = head->next; 

 if (head == nullptr) 

 tail = nullptr; 

 delete sil; 

 return veri; 

} 

void yazdir(Node* head) { 

 cout << "Queue: "; 

 Node* temp = head; 

 while (temp != nullptr) { 

 cout << temp->data << " "; 

 temp = temp->next; 

 } 

 cout << endl; 

} 

void bellekTemizle(Node*& head) { 

 while (head != nullptr) { 

 Node* sil = head; 

 head = head->next; 

 delete sil; 

 } 

} 

int main() { 

 Node* head = nullptr; 

 Node* tail = nullptr; 

 int secim, eleman; 

 do { 

 cout << "1. Enqueue\n2. Dequeue\n3. Yazdir\n0. Cikis\nSecim: "; 

 cin >> secim; 

 switch (secim) { 

 case 1: 

 cout << "Eklenecek eleman: "; 

 cin >> eleman; 

 enqueue(head, tail, eleman); 

 break; 

 case 2: 

 cout << "Cikarilan: " << dequeue(head, tail) << endl; 

 break; 

 case 3: 

 yazdir(head); 

 break; 

 } 

 } while (secim != 0); 

 

 bellekTemizle(head); 

 return 0; 

} 

 

9.7. Hatalar, İpuçları ve İleri Düzey Notlar
· Queue Overflow/Underflow: Diziyle implementasyonda kapasite aşılırsa overflow, boş kuyruktan dequeue yapılırsa underflow hatası alınır.

· Bellek Sızıntısı: Bağlı listeyle implementasyonda, her new için delete unutulmamalı.

· Dairesel Kuyruk: Diziyle implementasyonda, baştaki boş alanı değerlendirmek için dairesel kuyruk (circular queue) kullanılabilir.

· Modern C++: std::queue, std::deque, std::priority_queue sınıfları ile kuyruk işlemleri daha güvenli ve kolay yapılabilir.

 


Bölüm Özeti
Bu bölümde, kuyruk (queue) veri yapısının temel kavramlarını, FIFO (First In, First Out) prensibini, kuyruk işlemlerini, kullanım alanlarını ve farklı implementasyon yöntemlerini ayrıntılı olarak incelenmiştir. Kuyruğun, veri ekleme işleminin bir uçtan (arka/tail), çıkarma işleminin ise diğer uçtan (ön/head) yapıldığı, ilk giren ilk çıkar prensibiyle çalışan bir veri yapısı olduğu vurgulandı. Bu özelliği sayesinde kuyruklar, belirli algoritmaların ve uygulamaların tasarımında önemli bir rol oynar.

Kuyruk veri yapısının temel işlemlerini (enqueue, dequeue) detaylı olarak ele alınmıştır. Enqueue işleminin kuyruğun sonuna yeni bir eleman eklediği, dequeue işleminin ise kuyruğun başındaki elemanı çıkardığı ve döndürdüğü belirtildi. Her bir işlemin algoritması adım adım açıklanarak, kuyruğun nasıl çalıştığı daha iyi anlaşılması sağlandı.

Kuyrukların yaygın kullanım alanlarını örneklerle açıklanmıştır. İşletim sistemi süreç yönetimi, yazıcı kuyruğu, ağ paket kuyruğu, müşteri hizmetleri, genişlik öncelikli arama (BFS) gibi alanlarda kuyrukların nasıl kullanıldığı ve hangi avantajları sağladığı detaylı olarak anlatıldı. Bu uygulamalar, kuyrukların gerçek hayattaki problemlerin çözümünde ne kadar önemli olduğunu gösterdi.

Çift uçlu kuyruk (deque) ve öncelikli kuyruk (priority queue) kavramlarını incelenmiştir. Çift uçlu kuyruğun, eleman ekleme ve çıkarma işlemlerinin hem baştan hem sondan yapılabildiği bir kuyruk türü olduğu, öncelikli kuyruğun ise her elemanın bir öncelik değeri taşıdığı ve çıkarma işleminin en yüksek öncelikli elemandan yapıldığı belirtildi. Bu kuyruk türlerinin kullanım alanları ve avantajları detaylı olarak açıklandı.

Kuyruk veri yapısının dizi ve bağlı liste ile implementasyon yöntemlerini karşılaştırılmıştır. Dizi ile kuyruk implementasyonunun hızlı, basit ve sabit boyutlu olduğu, ancak taşma (overflow) riski taşıdığı ve elemanlar çıkarıldıkça baştaki alanın boşa gittiği belirtildi. Bağlı liste ile kuyruk implementasyonunun ise boyut sınırlaması olmadığı (bellek yettiği sürece), dinamik ve esnek olduğu, ancak her eleman için ek işaretçi alanı gerektiği vurgulandı. Her iki implementasyonun C++ kod örnekleri ile nasıl yapıldığı adım adım gösterildi.

Uygulama kısmında, C++ ile kuyruk veri yapısı oluşturma, eleman ekleme ve çıkarma işlemlerini gerçekleştiren örnek programlar sunulmuştur. Dizi ve bağlı liste ile kuyruk implementasyonlarının nasıl yapıldığı, enqueue ve dequeue fonksiyonlarının nasıl tanımlandığı ve kullanıldığı detaylı olarak açıklandı. Ayrıca, kuyruk veri yapısının temel işlemlerini test etmek için basit bir menü sistemi oluşturuldu.

 


Kaynakça
Çepel, T. (2019). Doğrusal veri yapıları 4 - Kuyruk (Queue). https://medium.com/@tolgahan.cepel/do%C4%9Frusal-veri-yap%C4%B1lar%C4%B1-4-kuyruk-queue-dcbd07e8ba77

Kızıltaş, M. Ç. (2025). 3. Queue (Kuyruk). http://cagataykiziltan.net/veri-yapilari-data-structures/3-queue-kuyruk/

Macit, H. B. (2021). C++ ile kuyruk (queue) veri yapısı. https://www.hbmacit.com/2021/01/08/c-ile-kuyruk-queue-veri-yapisi/

Melekhan, D. (2018). Ağaç veri yapısı. Nerd Book. https://nerdbook.wordpress.com/2018/03/26/kuyruk-veri-yapisi-queue/

Yazılım Tüneli. (2019). C programlama yığın ve kuyruk. https://www.yazilimtuneli.com/2019/11/c-programlama-ygn-ve-kuyruk-ornek.html

Es, F. (2021). Veri yapıları: Kuyruklar (Queues). https://www.kerokod.com/veri-yapilari-kuyruklar-queues/

Kutucu, H. (2016). Veri yapıları (Data structures) (S. M. Öztürk, Düzenleyen). Karabük Üniversitesi Mühendislik Fakültesi. https://www.ahmetcevahircinar.com.tr/wp-content/uploads/2016/07/veri-yapilari-hakan-kutucu.pdf
VERİ YAPILARI
9. Kuyruk Veri Yapısı
Soru 1:
Kuyruk (queue) veri yapısının temel prensibi nedir?

(Çoktan Seçmeli)


FIFO


LIFO


FILO


LILO


Random



Soru 2:
Kuyruğa eleman ekleme işlemine ne ad verilir?

(Çoktan Seçmeli)


pop


push


enqueue


insert


add



Soru 3:
Kuyruktan eleman çıkarma işlemi hangisidir?

(Çoktan Seçmeli)


Pop


delete


peek


remove


dequeue



Soru 4:
Kuyruk veri yapısında elemanlar hangi uçlardan eklenir ve çıkarılır?

(Çoktan Seçmeli)


Ekleme baştan, çıkarma sondan


Her iki uçtan


Rastgele


Ekleme sondan, çıkarma baştan


Sadece ortadan



Soru 5:
Kuyruk veri yapısının yaygın kullanım alanlarından biri değildir?

(Çoktan Seçmeli)


Yazıcı kuyruğu


CPU zamanlayıcı


Undo işlemleri


Ağ paket kuyruğu


Müşteri hizmetleri



Soru 6:
Dizi ile kuyruk implementasyonunda kapasite aşılırsa hangi hata oluşur?

(Çoktan Seçmeli)


Overflow


Underflow


Segmentation fault


Memory leak


Null pointer



Soru 7:
Bağlı liste ile kuyruk implementasyonunda hangi avantaj vardır?

(Çoktan Seçmeli)


Sabit boyut


Dinamik boyut


Daha az bellek kullanımı


Sadece tamsayı veri saklama


Rastgele erişim



Soru 8:
Kuyruk veri yapısında ilk eklenen eleman ne zaman çıkar?

(Çoktan Seçmeli)


En son


Hemen


Rastgele


İlk çıkar


İkinci sırada



Soru 9:
Kuyruk veri yapısında dequeue işlemi yapılırken hangi kontrol gereklidir?

(Çoktan Seçmeli)


Kuyruk dolu mu


Kuyruk boş mu


Kapasite yeterli mi


Eleman sırası


Veri türü



Soru 10:
Kuyruk veri yapısında enqueue işlemi yapılırken dizi implementasyonunda hangi kontrol gereklidir?

(Çoktan Seçmeli)


Kuyruk boş mu


Eleman sırası


Veri türü


Bellek sızıntısı


Kuyruk dolu mu
