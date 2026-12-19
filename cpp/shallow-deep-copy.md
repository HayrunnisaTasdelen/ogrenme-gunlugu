# Shallow ve Deep Copy Farkı
## Nerede karşılaştım?
Programlamaya giriş dersinin ödevini yaparken karşılaştım.

## Ne öğrendim?
- Shallow Copy : Değişken değerleri kopyalanır ancak dinamik bellekteki adresler paylaşılır.
İki nesne aynı bellek alanını gösterdiği için birinde yapılan değişiklik diğerini de etkiler
ve çift silme (double deletion) veya geçersiz işaretçi (dangling pointer) gibi hatalara yol açabilir.

- Deep Copy : Kopyalanan nesne için dinamik bellekte yeni ve ayrı bir alan ayrılır
daha sonra veriler buraya kopyalanır.
Özel bir kopya kurucu (copy constructor) yazıldığında nesneler birbirinden bağımsız çalışır
ve birindeki değişiklik diğerini etkilemez.
## Örnek
```cpp
#include <iostream>
using namespace std;

class Sample {
public:
    int* x;

    Sample(int val) {
        x = new int;
        *x = val;
    }

    // Deep copy constructor: yeni bellek ayırıp değeri kopyalar
    Sample(const Sample& other) {
        x = new int;
        *x = *(other.x);
    }

    ~Sample() {
        delete x;
    }
};

int main() {
    Sample obj1(10);
    Sample obj2 = obj1;

    *obj2.x = 50;

    cout << "obj1.x = " << *obj1.x << endl; // 10
    cout << "obj2.x = " << *obj2.x << endl; // 50
    return 0;
}
```
## Kaynak
[geeksforgeeks](https://www.geeksforgeeks.org/cpp/shallow-copy-and-deep-copy-in-c/)
