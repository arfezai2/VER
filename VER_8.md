VERİ YAPILARI
8. Yığın Veri Yapısı
8. Yığın Veri Yapısı



Özlü Söz
 
 

“Bir yığın, yaylı bir tepsi dağıtıcısına benzer: koyduğunuz son tepsiyi ilk çıkartırsınız.”

Robert Lafore

 

 


Kazanımlar
1. Yığın veri yapısının tanımını ve LIFO (Last In, First Out) prensibini açıklayabilir.

2. Yığın veri yapısında temel işlemleri (push, pop, peek) tanımlayabilir.

3. Yığınların yaygın kullanım alanlarını örneklerle açıklayabilir.

4. Yığın veri yapısını hem dizi hem de bağlı liste ile implemente edebilir.

5. C++ ile yığın veri yapısı oluşturma, eleman ekleme ve çıkarma işlemlerini uygulayabilir.

 


Birlikte Düşünelim
 
 

1. Yığınlarda LIFO prensibi, hangi gerçek hayat uygulamalarında kritik bir avantaj sağlar?

2. Dizi ile yığın ve bağlı liste ile yığın implementasyonları arasında hangi durumlarda tercih yapmalısınız?

3. Stack overflow ve underflow hatalarını önlemek için hangi kontrolleri yapmak gerekir?

4. Yığın veri yapısı, fonksiyon çağrılarında nasıl bir rol oynar ve program akışını nasıl etkiler?

5. Modern C++’da std::stack sınıfı kullanmanın, manuel yığın implementasyonuna göre avantajları nelerdir?

 

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, veri yapılarında verilerin nasıl saklandığını ve sıralandığını gözden geçirilmeli. Daha önce öğrendiğiniz dizi ve bağlı liste kavramlarının, veriye erişim ve ekleme/çıkarma işlemlerinde ne gibi avantajlar ve sınırlamalar sunduğunu hatırlanmalı.

Yığın veri yapısı, verilerin yalnızca bir uçtan eklenip çıkarıldığı ve son girenin ilk çıktığı (LIFO) özel bir mantıkla çalışır. Bu yaklaşım, birçok algoritma ve uygulamada kritik rol oynar.

Bu bölümde, yığınların temel prensiplerini, kullanım alanlarını ve C++ ile nasıl uygulanacağını öğrenerek, programlamada daha karmaşık veri yönetimi tekniklerine sağlam bir temel atılacaktır.

 

 

 

8.1. Yığın Nedir? LIFO (Last In, First Out) Prensibi
8.1.1. Yığın Tanımı
Yığın (stack), veri ekleme ve çıkarma işlemlerinin yalnızca bir uçtan (tepe/top) yapıldığı, son giren ilk çıkar (LIFO) prensibiyle çalışan bir veri yapısıdır (Kaya, 2024). Yani, en son eklenen eleman ilk çıkarılır.

 

Şekil 8.1: Yığın Yapısı

8.1.2. LIFO Prensibi
· Push: Yığına eleman ekleme (en üste koyma)

· Pop: Yığından eleman çıkarma (en üstten alma)

· Peek/Top: Yığının en üstündeki elemanı görüntüleme (çıkarmadan)

8.2. Yığın İşlemleri: push, pop, peek
8.2.1. push (Ekleme)
Yığının en üstüne yeni bir eleman ekler.

Algoritma:

1. Eğer yığın doluysa (diziyle implementasyonda), taşma (overflow) hatası ver.

2. Aksi halde, top indeksini bir artır ve yeni elemanı ekle.

8.2.2. pop (Çıkarma)
Yığının en üstündeki elemanı çıkarır ve döndürür.

Algoritma:

1. Eğer yığın boşsa, taşma (underflow) hatası ver.

2. Aksi halde, top indeksindeki elemanı döndür ve top’u bir azalt.

8.2.3. peek/top (Görüntüleme)
Yığının en üstündeki elemanı döndürür, yığından çıkarmaz.

8.3. Yığınların Kullanım Alanları
· Fonksiyon Çağrı Yığınları: Programda fonksiyonlar çağrıldıkça yığına eklenir, fonksiyon bitince çıkarılır (call stack).

· Geri Alma (Undo) İşlemleri: Metin editörlerinde yapılan işlemler yığına eklenir, geri alındıkça çıkarılır (Sancar, 2021).

· Parantez Dengeleme: Derleyicilerde, matematiksel ifadelerde parantezlerin doğru kapanıp kapanmadığını kontrol etmek için.

· İfade Dönüşümleri: Infix → Postfix/Prefix dönüşümleri.

· Derleyici ve Yorumlayıcılar: Bellek yönetimi, geri izleme (backtracking) işlemleri.

· Web Tarayıcıları: Ziyaret edilen sayfalar yığına eklenir, geri tuşuna basınca çıkarılır.

Tablo 8.1: Yığın Kullanım Alanları

Kullanım Alanı

Açıklama

Fonksiyon çağrıları

Call stack

Undo işlemleri

Son yapılan işlemi geri alma

Parantez dengeleme

İfade doğrulama

İfade dönüşümleri

Infix → Postfix/Prefix

Web tarayıcı geçmişi

Geri/ileri gezinme

 

8.4. Yığınların Dizi ve Bağlı Liste ile İmplementasyonu
8.4.1. Dizi ile Yığın (Statik Stack)
· Avantaj: Hızlı, basit, sabit boyutlu (Yılmaz, 2025).

· Dezavantaj: Boyut sabittir, taşma riski vardır.

 

 

Şekil 8.2: Dizi ile Yığın

Kod Örneği: push (Ekleme)

void push(int stack[], int& top, int eleman, int kapasite) { 

 if (top == kapasite - 1) { 

 cout << "Stack overflow!" << endl; 

 return; 

 } 

 stack[++top] = eleman; 

} 

 

Kod Örneği: pop (Çıkarma)

int pop(int stack[], int& top) { 

 if (top == -1) { 

 cout << "Stack underflow!" << endl; 

 return -1; 

 } 

 return stack[top--]; 

} 

 

Kod Örneği: peek (Görüntüleme)

int peek(int stack[], int top) { 

 if (top == -1) { 

 cout << "Stack is empty!" << endl; 

 return -1; 

 } 

 return stack[top]; 

} 

 

8.4.2. Bağlı Liste ile Yığın (Dinamik Stack)
· Avantaj: Boyut sınırsız (bellek yettiği sürece), dinamik.

· Dezavantaj: Her eleman için ek işaretçi alanı gerekir.

 

Şekil 8.3: Bağlı Liste ile Yığın

Kod Örneği: Düğüm Tanımı

struct Node { 

 int data; 

 Node* next; 

}; 

 

Kod Örneği: push (Ekleme)

void push(Node*& top, int eleman) { 

 Node* yeni = new Node(); 

 yeni->data = eleman; 

 yeni->next = top; 

 top = yeni; 

} 

 

Kod Örneği: pop (Çıkarma)

int pop(Node*& top) { 

 if (top == nullptr) { 

 cout << "Stack underflow!" << endl; 

 return -1; 

 } 

 int veri = top->data; 

 Node* sil = top; 

 top = top->next; 

 delete sil; 

 return veri; 

} 

Kod Örneği: peek (Görüntüleme)

int peek(Node* top) {  

 if (top == nullptr) {  

 cout << "Stack is empty!" << endl;  

 return -1;  

 }  

 return top->data;  

}  

 

8.5. Uygulama: C++ ile Yığın Veri Yapısı Oluşturma
8.5.1. Dizi ile Yığın Uygulaması
Kod Örneği: 

#include <iostream> 

using namespace std; 

#define KAPASITE 100 

int main() { 

 int stack[KAPASITE]; 

 int top = -1; 

 int secim, eleman; 

 do { 

 cout << "1. Push\n2. Pop\n3. Peek\n4. Yazdir\n0. Cikis\nSecim: "; 

 cin >> secim; 

 switch (secim) { 

 case 1: 

 cout << "Eklenecek eleman: "; 

 cin >> eleman; 

 push(stack, top, eleman, KAPASITE); 

 break; 

 case 2: 

 cout << "Cikarilan: " << pop(stack, top) << endl; 

 break; 

 case 3: 

 cout << "En ustteki: " << peek(stack, top) << endl; 

 break; 

 case 4: 

 cout << "Stack: "; 

 for (int i = top; i >= 0; i--) 

 cout << stack[i] << " "; 

 cout << endl; 

 break; 

 } 

 } while (secim != 0); 

 return 0; 

} 

8.5.2. Bağlı Liste ile Yığın Uygulaması
Kod Örneği: 

#include <iostream> 

using namespace std; 

struct Node { 

 int data; 

 Node* next; 

}; 

void push(Node*& top, int eleman) { 

 Node* yeni = new Node(); 

 yeni->data = eleman; 

 yeni->next = top; 

 top = yeni; 

} 

int pop(Node*& top) { 

 if (top == nullptr) { 

 cout << "Stack underflow!" << endl; 

 return -1; 

 } 

 int veri = top->data; 

 Node* sil = top; 

 top = top->next; 

 delete sil; 

 return veri; 

} 

int peek(Node* top) { 

 if (top == nullptr) { 

 cout << "Stack is empty!" << endl; 

 return -1; 

 } 

 return top->data; 

} 

void yazdir(Node* top) { 

 cout << "Stack: "; 

 Node* temp = top; 

 while (temp != nullptr) { 

 cout << temp->data << " "; 

 temp = temp->next; 

 } 

 cout << endl; 

} 

void bellekTemizle(Node*& top) { 

 while (top != nullptr) { 

 Node* sil = top; 

 top = top->next; 

 delete sil; 

 } 

} 

int main() { 

 Node* top = nullptr; 

 int secim, eleman; 

 do { 

 cout << "1. Push\n2. Pop\n3. Peek\n4. Yazdir\n0. Cikis\nSecim: "; 

 cin >> secim; 

 switch (secim) { 

 case 1: 

 cout << "Eklenecek eleman: "; 

 cin >> eleman; 

 push(top, eleman); 

 break; 

 case 2: 

 cout << "Cikarilan: " << pop(top) << endl; 

 break; 

 case 3: 

 cout << "En ustteki: " << peek(top) << endl; 

 break; 

 case 4: 

 yazdir(top); 

 break; 

 } 

 } while (secim != 0); 

 bellekTemizle(top); 

 return 0; 

} 

 

8.6. Hatalar, İpuçları ve İleri Düzey Notlar
· Stack Overflow/Underflow: Diziyle implementasyonda kapasite aşılırsa overflow, boş yığından pop yapılırsa underflow hatası alınır.

· Bellek Sızıntısı: Bağlı listeyle implementasyonda, her new için delete unutulmamalı.

· Modern C++: std::stack sınıfı ile yığın işlemleri daha güvenli ve kolay yapılabilir.

· Kullanım Alanı Seçimi: Sabit boyutlu ve hızlı yığınlar için dizi, dinamik ve esnek yığınlar için bağlı liste uygundur.

 


Bölüm Özeti
Bu bölümde, yığın (stack) veri yapısının temel kavramlarını, LIFO (Last In, First Out) prensibini, yığın işlemlerini, kullanım alanlarını ve farklı implementasyon yöntemlerini ayrıntılı olarak incelenmiştir. Yığının, veri ekleme ve çıkarma işlemlerinin yalnızca bir uçtan (tepe/top) yapıldığı, son giren ilk çıkar prensibiyle çalışan bir veri yapısı olduğu vurgulandı. Bu özelliği sayesinde yığınlar, belirli algoritmaların ve uygulamaların tasarımında önemli bir rol oynar.

Yığın veri yapısının temel işlemlerini (push, pop, peek) detaylı olarak ele alınmıştır. Push işleminin yığının en üstüne yeni bir eleman eklediği, pop işleminin yığının en üstündeki elemanı çıkardığı ve döndürdüğü, peek işleminin ise yığının en üstündeki elemanı çıkarmadan görüntülediği belirtildi. Her bir işlemin algoritması adım adım açıklanarak, yığının nasıl çalıştığı daha iyi anlaşılması sağlandı.

Yığınların yaygın kullanım alanlarını örneklerle açıklanmıştır. Fonksiyon çağrı yığınları (call stack), geri alma (undo) işlemleri, parantez dengeleme, ifade dönüşümleri (infix → postfix/prefix), derleyici ve yorumlayıcılar, web tarayıcı geçmişi gibi alanlarda yığınların nasıl kullanıldığı ve hangi avantajları sağladığı detaylı olarak anlatıldı. Bu uygulamalar, yığınların gerçek hayattaki problemlerin çözümünde ne kadar önemli olduğunu gösterdi.

Yığın veri yapısının dizi ve bağlı liste ile implementasyon yöntemlerini karşılaştırılmıştır. Dizi ile yığın implementasyonunun hızlı, basit ve sabit boyutlu olduğu, ancak taşma (overflow) riski taşıdığı belirtildi. Bağlı liste ile yığın implementasyonunun ise boyut sınırlaması olmadığı (bellek yettiği sürece), dinamik ve esnek olduğu, ancak her eleman için ek işaretçi alanı gerektiği vurgulandı. Her iki implementasyonun C++ kod örnekleri ile nasıl yapıldığı adım adım gösterildi.

Uygulama kısmında, C++ ile yığın veri yapısı oluşturma, eleman ekleme ve çıkarma işlemlerini gerçekleştiren örnek programlar sunulmuştur. Dizi ve bağlı liste ile yığın implementasyonlarının nasıl yapıldığı, push, pop ve peek fonksiyonlarının nasıl tanımlandığı ve kullanıldığı detaylı olarak açıklandı. Ayrıca, yığın veri yapısının temel işlemlerini test etmek için basit bir menü sistemi oluşturuldu.

Bölümün sonunda, stack overflow/underflow hataları, bellek sızıntısı, modern C++’da std::stack sınıfının kullanımı, kullanım alanı seçimi gibi hata ve ipuçlarına değinildi. Dizi ile implementasyonda kapasite aşılırsa overflow, boş yığından pop yapılırsa underflow hatası alınacağı, bağlı liste ile implementasyonda ise her new için delete unutulmaması gerektiği vurgulandı.

 


Kaynakça
Kızıltaş, M. Ç. (2025). 2. Stack (Yığın). http://cagataykiziltan.net/veri-yapilari-data-structures/2-stack-yigin/

Yılmaz, E. C. (2025). Veri yapıları ve programlama. https://emrecan.dev/dersler/veri-yapilari-ve-programlama/sunum/hafta-9

Es, F. (2021). Veri yapıları: Yığınlar (Stacks). KEROKOD. https://www.kerokod.com/veri-yapilari-yiginlar-stacks/

Kaya, Y. (2024). Yığın (Stack) veri yapısı ve uygulama örnekleri. https://www.yusuffyk.com/yigin-stack-veri-yapisi-ve-uygulama-ornekleri/

Mucahit. (2024). Veri yapıları yığın (Stack). https://mucahitx.medium.com/awdawd-2e6a90e53271

Sancar, Y. (2021). Stack (Yığın) nedir, nasıl kullanılır. https://www.ysancar.com/veri-yapilari/stack-yigin-nedir/

Şeker, Ş. E. (2007). Stack (Yığın). Bilgisayar Kavramları. https://bilgisayarkavramlari.com/2007/05/04/stack-yigin/

Sefer, K. (2022, 12 Eylül). Algoritma ve yığın veri yapılarına kısa bir giriş. Technopat Sosyal. https://www.technopat.net/sosyal/konu/algoritma-ve-yigin-veri-yapilarina-kisa-bir-giris.2157491/

Çepel, T. (2019). Doğrusal veri yapıları 3 - Yığın (Stack). https://medium.com/@tolgahan.cepel/do%C4%9Frusal-veri-yap%C4%B1lar%C4%B1-3-y%C4%B1%C4%9F%C4%B1t-stack-6c5db18ee934

VERİ YAPILARI
8. Yığın Veri Yapısı
Soru 1:
Yığın (stack) veri yapısının temel prensibi nedir?

(Çoktan Seçmeli)


FIFO


LIFO


FILO


LILO


Random



Soru 2:
Yığına eleman ekleme işlemine ne ad verilir?

(Çoktan Seçmeli)


pop


insert


push


add


top



Soru 3:
Yığından eleman çıkarma işlemi hangisidir?

(Çoktan Seçmeli)


push


pop


peek


remove


delete



Soru 4:
Yığının en üstündeki elemanı çıkarmadan görüntüleme işlemi hangisidir?

(Çoktan Seçmeli)


pop


push


peek/top


print


show



Soru 5:
Yığın veri yapısında hangi uçtan işlem yapılır?

(Çoktan Seçmeli)


Sadece baştan


Sadece ortadan


Her iki uçtan


Rastgele


Sadece sondan



Soru 6:
Yığın veri yapısının yaygın kullanım alanlarından biri değildir?

(Çoktan Seçmeli)


Fonksiyon çağrı yığını


Undo işlemleri


Parantez dengeleme


Sıralama algoritmaları


Web tarayıcı geçmişi



Soru 7:
Dizi ile yığın implementasyonunda kapasite aşılırsa hangi hata oluşur?

(Çoktan Seçmeli)


Overflow


Underflow


Segmentation fault


Memory leak


Null pointer



Soru 8:
Bağlı liste ile yığın implementasyonunda hangi avantaj vardır?

(Çoktan Seçmeli)


Sabit boyut


Sadece tamsayı veri saklama


Daha az bellek kullanımı


Dinamik boyut


Rastgele erişim



Soru 9:
Yığın veri yapısında ilk eklenen eleman ne zaman çıkar?

(Çoktan Seçmeli)


En son


Hemen


Rastgele


Hiçbir zaman


İkinci sırada



Soru 10:
Yığın veri yapısında pop işlemi yapılırken hangi kontrol gereklidir?

(Çoktan Seçmeli)


Yığın dolu mu


Veri türü


Kapasite yeterli mi


Eleman sırası


Yığın boş mu
