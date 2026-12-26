VERİ YAPILARI
11. Ağaç Veri Yapısı
11. Ağaç Veri Yapısı



Özlü Söz
 
 

“Ağaçlar, bilgisayar bilimlerindeki en esnek ve güçlü veri yapıları arasındadır.”

Robert Lafore

 

 


Kazanımlar
1. Ağaç veri yapısının temel kavramlarını (kök, düğüm, yaprak, alt ağaç vb.) tanımlayabilir.

2. İkili arama ağacının (BST) özelliklerini ve avantajlarını açıklayabilir.

3. İkili arama ağacına eleman ekleme ve arama işlemlerini gerçekleştirebilir.

4. Ağaç veri yapısının yaygın kullanım alanlarını örneklerle açıklayabilir.

5. C++ ile basit bir ikili arama ağacı oluşturabilecek ve temel işlemlerini uygulayabilir.

 


Birlikte Düşünelim
 
 

1. Ağaç veri yapısının, doğrusal veri yapılarından (dizi, bağlı liste) farkları ve avantajları nelerdir?

2. İkili arama ağacında (BST) dengesizleşme (unbalanced) neden olur ve bu durumun performansa etkisi nedir?

3. Hangi uygulamalarda ağaç veri yapısı kullanmak, diğer veri yapılarına göre daha verimli sonuçlar sağlar?

4. BST’de aynı değerin birden fazla eklenmesine izin verilirse, arama ve ekleme işlemlerinde ne gibi sorunlar ortaya çıkabilir?

5. Modern programlama dillerinde STL gibi hazır ağaç tabanlı veri yapılarının kullanılması, manuel ağaç implementasyonuna göre ne gibi avantajlar sağlar?

 

 


Başlamadan Önce
 
 

Bu bölüme başlamadan önce, daha önce öğrendiğiniz doğrusal veri yapılarının (dizi, bağlı liste, yığın, kuyruk) verileri nasıl sakladığını ve erişim işlemlerini nasıl gerçekleştirdiğini gözden geçirilmeli. Doğrusal veri yapılarında verilerin sıralı ve tek boyutlu olarak tutulduğunu, ancak bazı problemlerde hiyerarşik ve dallanabilen yapılara ihtiyaç duyulabileceğini düşünülmeli.

Ağaç veri yapısı, verileri hiyerarşik olarak organize etmenin ve karmaşık ilişkileri modellemenin güçlü bir yoludur. Özellikle arama, sıralama, indeksleme ve karar verme gibi işlemlerde ağaç yapıları büyük avantaj sağlar. Bu bölümde, ağaçların temel kavramlarını, ikili arama ağacını ve uygulama alanlarını öğrenerek, programlamada daha esnek ve güçlü veri yapılarıyla tanışacaksınız.

 

 

 

11.1. Ağaç Nedir? Temel Kavramlar
11.1.1. Ağaç Tanımı
Ağaç (tree), düğümlerden (nodes) oluşan, hiyerarşik bir veri yapısıdır (Çınar, 2020). Her ağaç, bir kök (root) düğümle başlar ve her düğüm, sıfır veya daha fazla alt düğüme (child) sahip olabilir. Döngü içermez ve her düğüm yalnızca bir ebeveyne (parent) sahiptir (kök hariç).

 

Şekil 11.1: Basit Bir Ağaç

Tablo 11.1: Ağaç Temel Kavramları

Kavram

Açıklama

Kök (Root)

Ağacın en üstündeki düğüm. Ebeveyni yoktur.

Düğüm (Node)

Veri ve işaretçiler (çocuklara) içerir.

Yaprak (Leaf)

Alt düğümü olmayan düğüm.

Alt Ağaç (Subtree)

Bir düğüm ve onun tüm altındaki düğümler.

Ebeveyn (Parent)

Bir düğümün doğrudan üstündeki düğüm.

Çocuk (Child)

Bir düğümün doğrudan altındaki düğüm(ler).

Derinlik (Depth)

Kökten ilgili düğüme kadar olan kenar sayısı.

Yükseklik (Height)

Düğümden en derin yaprağa kadar olan kenar sayısı.

Seviye (Level)

Kök 0. Seviye, kökten olan uzaklıktır.

Derece (Degree)

Bir düğümün sahip olduğu çocuk sayısı.

 

11.2. İkili Arama Ağacı (Binary Search Tree - BST)
11.2.1. İkili Ağaç Tanımı
İkili arama ağacı (BST), her düğümün en fazla iki çocuğu olduğu ve sol alt ağaçtaki tüm değerlerin düğümden küçük, sağ alt ağaçtaki tüm değerlerin düğümden büyük olduğu özel bir ağaç türüdür (Temur, 2024).

 

 

Şekil 11.2: BST Örneği

11.2.2. BST Özellikleri
· Her düğümde en fazla iki çocuk bulunur (sol ve sağ).

· Sol alt ağaç: Düğümden küçük değerler.

· Sağ alt ağaç: Düğümden büyük değerler.

· Arama, ekleme ve silme işlemleri ortalama O(log n) karmaşıklığa sahiptir (dengeli ağaçta).

Tablo 11.2: BST Özellikleri

Özellik

Açıklama

Sol alt ağaç

Düğümden küçük değerler

Sağ alt ağaç

Düğümden büyük değerler

Maksimum çocuk

2

Ortalama karmaşıklık

O(log n) (dengeli ağaçta)

 

11.3. Ağaca Eleman Ekleme ve Arama
11.3.1. Eleman Ekleme (Insert)
Algoritma:

1. Kökten başlanır.

2. Eklenecek değer, mevcut düğümden küçükse sola, büyükse sağa ilerlenir.

3. Uygun boş yere yeni düğüm eklenir.

 

Şekil 11.3: BST’ye 5 Ekleme

11.3.2. Eleman Arama (Search)
Algoritma:

1. Kökten başlanır.

2. Aranan değer, mevcut düğümden küçükse sola, büyükse sağa ilerlenir.

3. Değer bulunursa düğüm döndürülür, yoksa NULL döner.

11.4. Ağaçların Kullanım Alanları
· Veritabanı İndeksleme: B+ ağaçları, AVL, Red-Black Tree (Sancar, 2021).

· Dosya Sistemleri: Klasör ve dosya yapısı.

· Sıralama ve Arama: BST, Heap, Trie.

· Yapay Zekâ ve Oyunlar: Hamle ağaçları, karar ağaçları (Melekhan, 2018).

· Sözlükler ve Otomatik Tamamlama: Trie ağaçları.

· Ağ Yönlendirme: Routing tabloları.

Tablo 11.3: Ağaç Kullanım Alanları

Alan

Açıklama

Veritabanı

Hızlı arama ve sıralama

Dosya sistemi

Hiyerarşik yapı

Yapay zeka

Karar ve hamle ağaçları

Sözlükler

Trie ile hızlı kelime arama

Ağ yönlendirme

Routing tablosu

 

11.5. Uygulama: C++ ile Basit Bir İkili Arama Ağacı Oluşturma
Kod Örneği: Düğüm Tanımı

struct Node { 

 int data; 

 Node* left; 

 Node* right; 

}; 

 

Kod Örneği: Eleman Ekleme (Insert)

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

 // Aynı değer eklenmez (isteğe bağlı) 

 return kok; 

} 

 

Kod Örneği: Eleman Arama (Search)

Node* ara(Node* kok, int anahtar) { 

 if (kok == nullptr || kok->data == anahtar) 

 return kok; 

 if (anahtar < kok->data) 

 return ara(kok->left, anahtar); 

 else 

 return ara(kok->right, anahtar); 

} 

 

Kod Örneği: Inorder (Küçükten büyüğe sıralı)

void inorder(Node* kok) { 

 if (kok != nullptr) { 

 inorder(kok->left); 

 cout << kok->data << " "; 

 inorder(kok->right); 

 } 

} 

 

Kod Örneği: Preorder

void preorder(Node* kok) { 

 if (kok != nullptr) { 

 cout << kok->data << " "; 

 preorder(kok->left); 

 preorder(kok->right); 

 } 

} 

Kod Örneği: Postorder

void postorder(Node* kok) { 

 if (kok != nullptr) { 

 postorder(kok->left); 

 postorder(kok->right); 

 cout << kok->data << " "; 

 } 

} 

 

Kod Örneği: Belleği Temizleme

void bellekTemizle(Node* kok) { 

 if (kok != nullptr) { 

 bellekTemizle(kok->left); 

 bellekTemizle(kok->right); 

 delete kok; 

 } 

} 

 

Kod Örneği: Ana Program

#include <iostream> 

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

Node* ara(Node* kok, int anahtar) { 

 if (kok == nullptr || kok->data == anahtar) 

 return kok; 

 if (anahtar < kok->data) 

 return ara(kok->left, anahtar); 

 else 

 return ara(kok->right, anahtar); 

} 

void inorder(Node* kok) { 

 if (kok != nullptr) { 

 inorder(kok->left); 

 cout << kok->data << " "; 

 inorder(kok->right); 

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

 cout << "Inorder (küçükten büyüğe): "; 

 inorder(kok); 

 cout << endl; 

 cout << "Aranacak değeri girin: "; 

 cin >> veri; 

 Node* bulunan = ara(kok, veri); 

 if (bulunan) 

 cout << "Değer bulundu: " << bulunan->data << endl; 

 else 

 cout << "Değer bulunamadı." << endl; 

 bellekTemizle(kok); 

 return 0; 

} 

 

11.6. Hatalar, İpuçları ve İleri Düzey Notlar
· Dengeli Olmayan BST: Eğer eklenen veriler sıralıysa, BST dengesizleşir ve arama/ekleme O(n) olur. AVL, Red-Black Tree gibi dengeli ağaçlar tercih edilebilir.

· Bellek Sızıntısı: Her new için delete unutulmamalı.

· Aynı Değerler: BST’de aynı değerin eklenip eklenmeyeceği tasarıma bağlıdır.

· Modern C++: std::set, std::map gibi STL konteynerleri, arka planda genellikle ağaç yapısı kullanır.

 


Bölüm Özeti
Bu bölümde, ağaç (tree) veri yapısının temel kavramları, ikili arama ağacı (BST) yapısı, temel işlemleri ve kullanım alanları ayrıntılı olarak ele alındı. Ağaçların, düğümlerden oluşan ve verileri hiyerarşik olarak organize eden, döngü içermeyen özel bir veri yapısı olduğu vurgulandı. Kök (root), düğüm (node), yaprak (leaf), alt ağaç (subtree), ebeveyn (parent), çocuk (child), derinlik (depth), yükseklik (height), seviye (level) ve derece (degree) gibi temel kavramlar tanımlandı ve örneklerle açıklandı.

İkili arama ağacı (Binary Search Tree - BST) kavramı detaylandırıldı. BST’nin, her düğümde en fazla iki çocuk bulunduğu ve sol alt ağaçtaki tüm değerlerin düğümden küçük, sağ alt ağaçtaki tüm değerlerin ise düğümden büyük olduğu bir yapı olduğu belirtildi. BST’de arama, ekleme ve silme işlemlerinin ortalama O(log n) karmaşıklığa sahip olduğu, ancak ağacın dengesizleşmesi durumunda bu karmaşıklığın O(n)’e kadar çıkabileceği vurgulandı.

Ağaca eleman ekleme ve arama algoritmaları adım adım açıklandı. Kökten başlanarak, eklenecek veya aranacak değerin mevcut düğümden küçük ya da büyük olmasına göre sola veya sağa ilerlenerek uygun yere ulaşılır. Ayrıca, ağaçta dolaşma (traversal) yöntemleri olan inorder, preorder ve postorder gezme teknikleri örnek kodlarla gösterildi.

Ağaç veri yapısının kullanım alanları geniş bir yelpazede sunulmuştur: veritabanı indeksleme (B+ ağaçları, AVL, Red-Black Tree), dosya sistemleri, sıralama ve arama işlemleri, yapay zekâ ve oyunlarda hamle ağaçları, sözlükler ve otomatik tamamlama (Trie), ağ yönlendirme gibi birçok alanda ağaçların sağladığı avantajlar vurgulandı.

Uygulama kısmında, C++ ile basit bir ikili arama ağacı oluşturma, eleman ekleme, arama ve inorder dolaşma işlemleri örnek programlarla desteklendi. Ayrıca, belleğin doğru yönetilmesi için ağaçtaki tüm düğümlerin silinmesi gerektiği ve her new işlemi için delete kullanılmasının önemi belirtildi.

Bölümün sonunda, dengesiz BST’lerin performans sorunları, bellek sızıntısı riskleri, aynı değerlerin eklenip eklenmemesiyle ilgili tasarım kararları ve modern C++’ta STL konteynerlerinin (std::set, std::map) arka planda ağaç yapısı kullandığı gibi ileri düzey notlara değinildi.

 


Kaynakça
Çınar, İ. T. (2020). Ağaç veri yapısı. Yazılım Karavanı. https://yazilimkaravani.net/agac-veri-yapisi/

Temur, G. (2024). Veri yapıları tree – binary tree ağaç veri yapısı modeli (PDF). https://gunaytemur.com/d_2024/vy_tree.pdf

Sançar, Y. (2023). Ağaç (Tree) yapısı ve C# uygulaması. Programlama Bloğu. https://www.ysancar.com/veri-yapilari/agac-yapisi-ve-c-uygulamasi/

Melekhan, D. (2018). Ağaç veri yapısı. Nerd Book. https://nerdbook.wordpress.com/2018/03/28/agac-veri-yapisi/

Eryiğit, G. (2009). BLG221 Veri Yapıları: Ders 09 (Ağaç). İstanbul Teknik Üniversitesi. https://web.itu.edu.tr/yorgancia/DERSLER/BLG/BLG_221E_Data_Structures/PDF_Slaytlar/Ders_09%20(A%C4%9Fa%C3%A7).pdf

Bozkurt, A. T. (2024). Tree veri yapısı, avantajları dezavantajları, kullanım alanları Java implementesyonu. Türk Ninja. https://www.turkninja.com/2024/04/tree-veri-yaps-avantajlar-dezavantajlar.html

Akdoğan, V. (2014). Python ile ağaç veri yapısının kodlanması. Blogger. https://vehbiakdogan.blogspot.com/2014/01/python-ile-agac-veri-yapsnn-kodlanmas.html
VERİ YAPILARI
11. Ağaç Veri Yapısı
Soru 1:
Ağaç (tree) veri yapısında kök (root) nedir?

(Çoktan Seçmeli)


En alt düğüm


En üstteki düğüm


En çok çocuğu olan düğüm


Yaprak düğüm


Alt ağaç



Soru 2:
Bir düğümün alt düğümü yoksa bu düğüme ne ad verilir?

(Çoktan Seçmeli)


Yaprak


Kök


Ebeveyn


Alt ağaç


Derece



Soru 3:
Ağaçta bir düğümün sahip olduğu çocuk sayısına ne denir?

(Çoktan Seçmeli)


Seviye


Yükseklik


Derinlik


Derece


Kök



Soru 4:
İkili arama ağacında (BST) her düğümün en fazla kaç çocuğu olabilir?

(Çoktan Seçmeli)


1


2


3


Sınırsız


0



Soru 5:
BST’de sol alt ağaçtaki tüm değerler hangi özelliğe sahiptir?

(Çoktan Seçmeli)


Düğümden büyük


Düğümle aynı


Rastgele


Sıralı değil


Düğümden küçük



Soru 6:
BST’de arama işleminin ortalama karmaşıklığı nedir?

(Çoktan Seçmeli)


O(1)


O(n)


O(log n)


O(n^2)


O(n!)



Soru 7:
Ağaçta kökten bir düğüme kadar olan kenar sayısına ne denir?

(Çoktan Seçmeli)


Yükseklik


Seviye


Derece


Alt ağaç


Derinlik



Soru 8:
Ağaçta bir düğümden en derin yaprağa kadar olan kenar sayısı nedir?

(Çoktan Seçmeli)


Seviye


Derinlik


Yükseklik


Derece


Kök



Soru 9:
Ağaçta dolaşma (traversal) yöntemlerinden biri değildir?

(Çoktan Seçmeli)


Inorder


Preorder


Postorder


Outorder


Level order



Soru 10:
BST’de bir değeri ararken, aranan değer mevcut düğümden küçükse hangi alt ağaçta arama devam eder?

(Çoktan Seçmeli)


Sağ


Sol


Kök


Yaprak


Her ikisi
