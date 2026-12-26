VERİ YAPILARI
12. Ağaçlarda Gezinti Yöntemleri
12. Ağaçlarda Gezinti Yöntemleri



Özlü Söz
 
 

“Gezinme, her düğümü ziyaret etme sanatıdır, ancak seçtiğiniz sıra, yapının gerçek doğasını ortaya çıkarır.”

Mark Allen Weiss

 

 


Kazanımlar
1. Ağaçlarda gezinti (traversal) kavramını ve temel gezinti türlerini (preorder, inorder, postorder) açıklayabilir.

2. Her gezinti türünün sırasını ve hangi uygulama alanlarında kullanıldığını ayırt edebilir.

3. Ağaç gezinti algoritmalarının zaman ve alan karmaşıklığını analiz edebilir.

4. C++ ile özyinelemeli ve iteratif ağaç gezinti algoritmalarını uygulayabilir.

5. Farklı gezinti yöntemlerinin sonuçlarını karşılaştırarak uygun yöntemi seçebilir.

 


Birlikte Düşünelim
 
 

1. Preorder, inorder ve postorder gezinti yöntemleri arasında hangi uygulamalarda hangisi tercih edilmelidir ve neden?

2. Bir ikili arama ağacında (BST) inorder gezinti neden verileri küçükten büyüğe sıralar?

3. Çok derin veya dengesiz ağaçlarda özyinelemeli gezinti yerine iteratif gezinti kullanmanın avantajları nelerdir?

4. Postorder gezintinin, ağaçtaki tüm düğümleri silmek için en uygun yöntem olmasının sebebi nedir?

5. Farklı gezinti yöntemlerinin sonuçları, ağacın yapısı ve uygulama amacına göre nasıl değişir?

 

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, ağaç veri yapısının temel kavramlarını (kök, düğüm, yaprak, alt ağaç) ve ikili arama ağacının (BST) nasıl çalıştığını gözden geçirilmeli. Daha önce öğrendiğiniz doğrusal veri yapılarında (dizi, bağlı liste) veriye erişim sırasının sabit olduğunu, ancak ağaçlarda farklı gezinti yöntemleriyle aynı verilerin farklı sıralarda elde edilebileceğini düşünülmeli.

Ağaçlarda gezinti, verilerin işlenme sırasını ve uygulama amacını doğrudan etkiler. Farklı gezinti türlerinin, sıralama, kopyalama, silme gibi işlemlerde nasıl farklı sonuçlar ürettiğini gözlemlemeye hazır olun.

Bu bölümde, ağaçlarda gezinti yöntemlerini, algoritmalarını ve uygulama alanlarını öğrenerek, karmaşık veri yapılarında veriye erişim ve işlem sırası yönetimi konusunda önemli bir adım atılacaktır.

 

 

 

12.1. Ağaçlarda Gezinti Türleri
Ağaçlarda gezinti (traversal), tüm düğümlerin belirli bir sırayla ziyaret edilmesidir (Çınar, 2016). Özellikle ikili ağaçlarda üç temel gezinti yöntemi vardır: Preorder, Inorder, Postorder. Her biri farklı uygulama alanlarına ve sıralama sonuçlarına sahiptir.

12.1.1. Preorder (Kök, Sol, Sağ)
· Sıra: Kök → Sol Alt Ağaç → Sağ Alt Ağaç

· Kullanım Alanları:

o Ağacın kopyalanması

o İfade ağaçlarından prefix (ön ek) gösterimi üretme

o Dosya/dizin yapısının öncelikli gezilmesi

 

 

Şekil 12.1: Preorder Traversal

12.1.2. Inorder (Sol, Kök, Sağ)
· Sıra: Sol Alt Ağaç → Kök → Sağ Alt Ağaç

· Kullanım Alanları:

o İkili arama ağaçlarında (BST) küçükten büyüğe sıralama

o İfade ağaçlarından infix (ara ek) gösterimi üretme

 

Şekil 12.2: Inorder Traversal

12.1.3. Postorder (Sol, Sağ, Kök)
· Sıra: Sol Alt Ağaç → Sağ Alt Ağaç → Kök

· Kullanım Alanları:

o Düğüm silme (ağacı/belleği temizleme)

o İfade ağaçlarından postfix (son ek) gösterimi üretme

o Dosya/dizin yapısında alt klasörleri önce silme

 

 

Şekil 12.3: Postorder Traversal

Tablo 12.1: Gezinti Türlerinin Karşılaştırması

Gezinti Türü

Sıra

Uygulama Alanı

Sonuç (BST)

Preorder

Kök, Sol, Sağ

Kopyalama, prefix

Kökten başlar

Inorder

Sol, Kök, Sağ

Sıralama, infix

Küçükten büyüğe

Postorder

Sol, Sağ, Kök

Silme, postfix

Kök en son

 

12.2. Ağaçlarda Zaman Karmaşıklığı Analizi
12.2.1. Temel Analiz
Bir ağaçta n düğüm varsa, her gezinti algoritması her düğümü bir kez ziyaret eder (Dayıbaşı, 2021). Bu nedenle:

Zaman Karmaşıklığı=O(n) \ (Zaman Karmaşıklığı) = O(n) Zaman Karmaşıklığı=O(n)

· Preorder, Inorder, Postorder için zaman karmaşıklığı aynıdır.

· Her düğümde sabit sayıda işlem yapılır (ziyaret, fonksiyon çağrısı).

12.2.2. Alan (Bellek) Karmaşıklığı
· Özyinelemeli (recursive) gezinti:

o Maksimum çağrı yığını derinliği, ağacın yüksekliği kadardır (Çetin, 2023).

o Dengeli ağaçta: O(logn)

o Dengesiz (çubuk gibi) ağaçta: O(n)

· İteratif gezinti (yığın ile):

o Ekstra yığın (stack) kullanılır, yine maksimum derinlik kadar alan gerekir.

Tablo 12.2: Gezinti Yöntemlerinin Karmaşıklığı

Gezinti Türü

Zaman Karmaşıklığı

Alan Karmaşıklığı (Dengeli)

Alan Karmaşıklığı (Dengesiz)

Preorder

O(n)

O(log n)

O(n)

Inorder

O(n)

O(log n)

O(n)

Postorder

O(n)

O(log n)

O(n)

 

12.3. Uygulama: C++ ile Ağaç Gezinti Algoritmalarını Uygulama
Kod Örneği: Düğüm Tanımı

struct Node { 

 int data; 

 Node* left; 

 Node* right; 

}; 

 

Kod Örneği: Preorder Traversal (Özyinelemeli)

void preorder(Node* root) { 

 if (root != nullptr) { 

 cout << root->data << " "; 

 preorder(root->left); 

 preorder(root->right); 

 } 

} 

 

Kod Örneği: Inorder Traversal (Özyinelemeli)

void inorder(Node* root) { 

 if (root != nullptr) { 

 inorder(root->left); 

 cout << root->data << " "; 

 inorder(root->right); 

 } 

} 

 

Kod Örneği: Postorder Traversal (Özyinelemeli)

void postorder(Node* root) { 

 if (root != nullptr) { 

 postorder(root->left); 

 postorder(root->right); 

 cout << root->data << " "; 

 } 

} 

 

Kod Örneği: İteratif Inorder Traversal (Stack ile)

#include <stack> 

void inorderIterative(Node* root) { 

 stack<Node*> s; 

 Node* curr = root; 

 while (curr != nullptr || !s.empty()) { 

 while (curr != nullptr) { 

 s.push(curr); 

 curr = curr->left; 

 } 

 curr = s.top(); 

 s.pop(); 

 cout << curr->data << " "; 

 curr = curr->right; 

 } 

} 

Kod Örneği: Tam Program

#include <iostream> 

#include <stack> 

using namespace std; 

 

struct Node { 

 int data; 

 Node* left; 

 Node* right; 

}; 

Node* yeniDugum(int veri) { 

 Node* dugum = new Node(); 

 dugum->data = veri; 

 dugum->left = dugum->right = nullptr; 

 return dugum; 

} 

Node* ekle(Node* kok, int veri) { 

 if (kok == nullptr) 

 return yeniDugum(veri); 

 if (veri < kok->data) 

 kok->left = ekle(kok->left, veri); 

 else if (veri > kok->data) 

 kok->right = ekle(kok->right, veri); 

 return kok; 

} 

void preorder(Node* root) { 

 if (root != nullptr) { 

 cout << root->data << " "; 

 preorder(root->left); 

 preorder(root->right); 

 } 

} 

void inorder(Node* root) { 

 if (root != nullptr) { 

 inorder(root->left); 

 cout << root->data << " "; 

 inorder(root->right); 

 } 

} 

void postorder(Node* root) { 

 if (root != nullptr) { 

 postorder(root->left); 

 postorder(root->right); 

 cout << root->data << " "; 

 } 

} 

void inorderIterative(Node* root) { 

 stack<Node*> s; 

 Node* curr = root; 

 while (curr != nullptr || !s.empty()) { 

 while (curr != nullptr) { 

 s.push(curr); 

 curr = curr->left; 

 } 

 curr = s.top(); 

 s.pop(); 

 cout << curr->data << " "; 

 curr = curr->right; 

 } 

} 

void bellekTemizle(Node* kok) { 

 if (kok != nullptr) { 

 bellekTemizle(kok->left); 

 bellekTemizle(kok->right); 

 delete kok; 

 } 

} 

int main() { 

 Node* kok = nullptr; 

 int n, veri; 

 cout << "Kaç eleman eklemek istersiniz? "; 

 cin >> n; 

 for (int i = 0; i < n; i++) { 

 cout << i+1 << ". elemanı girin: "; 

 cin >> veri; 

 kok = ekle(kok, veri); 

 } 

 cout << "Preorder: "; 

 preorder(kok); 

 cout << endl; 

 cout << "Inorder: "; 

 inorder(kok); 

 cout << endl; 

 cout << "Postorder: "; 

 postorder(kok); 

 cout << endl; 

 cout << "İteratif Inorder: "; 

 inorderIterative(kok); 

 cout << endl; 

 bellekTemizle(kok); 

 return 0; 

} 

 

12.4. Hatalar, İpuçları ve İleri Düzey Notlar
· Dallanma Sırası: Preorder, Inorder ve Postorder sıraları karıştırılmamalı; her biri farklı sonuç üretir.

· Dengesiz Ağaçlarda Derinlik: Dengesiz ağaçlarda özyineleme derinliği çok artabilir, stack overflow riski vardır.

· İteratif Yöntemler: Özellikle çok derin ağaçlarda, iteratif gezinti (yığın ile) tercih edilebilir.

· Ağaç Tipine Göre Gezinti: BST’de inorder sıralama, genel ağaçlarda ise preorder veya postorder daha anlamlı olabilir.

· Bellek Temizliği: Postorder gezinti, düğümleri silmek için en uygun yöntemdir.

 


Bölüm Özeti
Bu bölümde, ağaç veri yapılarında gezinti (traversal) türleri ele alınmıştır. İkili ağaçlarda en çok kullanılan üç temel gezinti yöntemi olan preorder, inorder ve postorder sıralamaları detaylandırılmıştır. Her bir gezinti türünün sırası, uygulama alanları ve özellikle ikili arama ağaçlarında (BST) elde edilen sonuçlar açıklanmıştır. Ayrıca, bu gezinti türlerinin karşılaştırılması tablo halinde sunulmuştur.

Gezinti algoritmalarının zaman ve alan (bellek) karmaşıklıkları analiz edilmiştir. Her gezinti algoritmasında, ağaçtaki tüm düğümlerin bir kez ziyaret edildiği ve bu nedenle zaman karmaşıklığının O(n) olduğu belirtilmiştir. Alan karmaşıklığı ise, özyinelemeli yöntemlerde ağacın yüksekliğine bağlı olarak dengeli ağaçlarda O(log n), dengesiz ağaçlarda ise O(n) olarak ifade edilmiştir. İteratif gezinti yöntemlerinde de benzer şekilde, maksimum derinlik kadar ek yığın alanı gerektiği vurgulanmıştır.

Ağaç gezinti algoritmalarının C++ programlama dili ile nasıl uygulanacağı örnek kodlarla gösterilmiştir. Düğüm tanımı, temel gezinti fonksiyonları (preorder, inorder, postorder) ve iteratif inorder gezinti fonksiyonu örneklerle sunulmuştur. Ayrıca, kullanıcıdan veri alarak ağaç oluşturma, gezinti sonuçlarını ekrana yazdırma ve bellek temizleme işlemleri de örnek programda yer almıştır.

Bölümde, uygulama sırasında karşılaşılabilecek hatalara ve dikkat edilmesi gereken ipuçlarına da değinilmiştir. Gezinti sıralarının karıştırılmaması gerektiği, dengesiz ağaçlarda özyineleme derinliğinin artabileceği ve bu nedenle iteratif yöntemlerin tercih edilebileceği belirtilmiştir. Ayrıca, BST’lerde inorder gezintinin sıralama için, genel ağaçlarda ise preorder veya postorder gezintinin daha anlamlı olabileceği ifade edilmiştir. Bellek temizliği için postorder gezintinin en uygun yöntem olduğu vurgulanmıştır.

Sonuç olarak, ağaçlarda gezinti algoritmalarının hem teorik hem de pratik yönleriyle ele alındığı bu bölümde, temel kavramlar, karmaşıklık analizleri, kod örnekleri ve uygulama ipuçları bir arada sunulmuştur. Böylece, ağaç veri yapılarında gezinti işlemlerinin nasıl gerçekleştirileceği ve hangi durumlarda hangi yöntemin tercih edilmesi gerektiği açıklanmıştır.

 


Kaynakça
Çınar, A. C. (2016). İkili ağaçlar üzerinde dolaşma nasıl yapılır? https://www.ahmetcevahircinar.com.tr/2016/07/24/ikili-agaclar-uzerinde-dolasma-nasil-yapilir/

Dayıbaşı, O. (2021). Ağaç üzerinde gezinti yöntemleri (Traversal Methods). Medium. https://medium.com/algorithms-data-structures/ağaç-üzerinde-gezinti-yöntemleri-traversal-methods-7e46791ad8f3

Chen, S. (2024, 26 Eylül). Örneklerle ağaç geçişleri (inorder, preorder ve postorder). Guru99. https://www.guru99.com/tr/tree-traversals-inorder-preorder-and-postorder.html

Melekhan, D. (2018). Ağaç veri yapısı. Nerd Book. https://nerdbook.wordpress.com/2018/03/28/agac-veri-yapisi/

Çetin, S. (2023). İkili arama ağaçları oluşturma örneği. https://sercancetin.com/ikili-arama-agaclari-olusturma-ornegi/

Bozkurt, A. T. (2023, Aralık). İkili ağaçlar: Bir aptala ve bir uzmana anlat. Türk Ninja. https://www.turkninja.com/2023/12/ikili-agaclar-bir-aptala-ve-bir-uzmana.html
VERİ YAPILARI
12. Ağaçlarda Gezinti Yöntemleri
Soru 1:
Ağaçlarda gezinti (traversal) nedir?

(Çoktan Seçmeli)


Sadece kök düğümü ziyaret etmek


Sadece yaprak düğümleri silmek


Sadece sağ alt ağacı gezmek


Sadece veri eklemek


Tüm düğümleri belirli bir sırayla ziyaret etmek



Soru 2:
Preorder gezinti sırası nasıldır?

(Çoktan Seçmeli)


Kök, Sol, Sağ


Sol, Kök, Sağ


Sol, Sağ, Kök


Sağ, Sol, Kök


Kök, Sağ, Sol



Soru 3:
Inorder gezinti sırası nasıldır?

(Çoktan Seçmeli)


Kök, Sol, Sağ


Sol, Sağ, Kök


Sağ, Sol, Kök


Sol, Kök, Sağ


Kök, Sağ, Sol



Soru 4:
Postorder gezinti sırası nasıldır?

(Çoktan Seçmeli)


Kök, Sol, Sağ


Sol, Kök, Sağ


Sağ, Sol, Kök


Kök, Sağ, Sol


Sol, Sağ, Kök



Soru 5:
Preorder gezinti hangi uygulama alanında yaygın olarak kullanılır?

(Çoktan Seçmeli)


Küçükten büyüğe sıralama


Ağacın kopyalanması


Bellek temizleme


Postfix gösterimi


Alt klasörleri silme



Soru 6:
Inorder gezinti, BST’de hangi sonucu verir?

(Çoktan Seçmeli)


Kökten başlar


Küçükten büyüğe sıralama


En büyükten en küçüğe sıralama


Rastgele sıralama


Sadece yaprakları gösterir



Soru 7:
Postorder gezinti hangi işlem için en uygundur?

(Çoktan Seçmeli)


Ağacın kopyalanması


Prefix gösterimi


Bellek temizleme (düğüm silme)


Küçükten büyüğe sıralama


Sadece kökü ziyaret etme



Soru 8:
Preorder, inorder ve postorder gezintilerin zaman karmaşıklığı nedir?

(Çoktan Seçmeli)


O(1)


O(log n)


O(n)


O(n^2)


O(n!)



Soru 9:
Özyinelemeli gezintide maksimum çağrı yığını derinliği neye bağlıdır?

(Çoktan Seçmeli)


Düğüm sayısına


Kökün değerine


Yaprak sayısına


Ağacın yüksekliğine


Çocuk sayısına



Soru 10:
Dengesiz (çubuk gibi) bir ağaçta özyinelemeli gezintinin alan karmaşıklığı nedir?

(Çoktan Seçmeli)


O(n)


O(1)


O(log n)


O(n^2)


O(n!)
