# <h1 align="center">Laporan Praktikum Modul 10 TREE</h1>
<p align="center">Muhammad Haidar Az Zacky - 109082530035</p>

## Dasar Teori
# TREE (Pohon) dan Rekursif

## 10.1 Pengertian Rekursif

**Rekursif** adalah cara kerja sebuah fungsi yang **memanggil dirinya sendiri** sampai suatu syarat berhenti terpenuhi. Contoh paling mudah adalah pangkat dua. Rumusnya: `2^0 = 1` dan `2^n = 2 * 2^(n-1)`. Jika dijalankan untuk n = 4, hitungannya turun terus sampai ketemu angka 1, lalu hasilnya dikalikan balik ke atas:

```
pangkat_2(4) = 2 * pangkat_2(3)
             = 2 * 2 * pangkat_2(2)
             = 2 * 2 * 2 * pangkat_2(1)
             = 2 * 2 * 2 * 2 * pangkat_2(0)
             = 2 * 2 * 2 * 2 * 1
             = 16
```

Memakai sub program (fungsi dan prosedur) membuat program lebih mudah dibaca (*readability*), mudah dipecah menjadi bagian kecil (*modularity*), dan bisa dipakai berulang kali (*reusability*) [1].

## 10.2 Kriteria Rekursif

Fungsi rekursif harus punya dua hal:
1. **Kondisi berhenti**, yaitu syarat yang membuat fungsi berhenti memanggil dirinya.
2. **Pemanggilan diri sendiri** dengan nilai yang makin mendekati kondisi berhenti.

Tanpa kondisi berhenti, fungsi akan memanggil dirinya tanpa akhir sampai memori habis. Rekursif cocok untuk masalah yang langkahnya berpola dan berulang, misalnya pencarian dan penelusuran tree [1].

## 10.3 Kekurangan Rekursif

| Kekurangan | Penjelasan |
|---|---|
| Boros memori | Tiap pemanggilan menyimpan *activation record* (catatan sementara berisi variabel dan alamat untuk kembali) |
| Lebih lambat | Waktu tambahan dipakai untuk mengelola catatan tersebut |

Karena itu rekursif dipakai bila cara berulang biasa (iteratif) terlalu rumit, atau bila kejelasan program lebih penting daripada kecepatan [1]. Perbandingan antara binary search versi rekursif dan versi iteratif juga pernah diteliti [3].

## 10.4 Contoh Rekursif

Dua contoh dari modul adalah menghitung pangkat dan faktorial:

```C++
int pangkat(int x, int y) {
    if (y == 1) return x;
    return x * pangkat(x, y - 1);
}

long int faktorial(long int a) {
    if (a == 1 || a == 0) return 1;
    return a * faktorial(a - 1);
}
```

Pada `pangkat`, kondisi berhenti adalah `y == 1`. Pada `faktorial`, kondisi berhenti adalah `a == 0` atau `a == 1`.

## 10.5 Pengertian Tree

Berbeda dengan list, stack, dan queue yang berbentuk garis lurus (*linear*), **tree** adalah struktur data bercabang (*non-linear*) yang bentuknya seperti pohon terbalik. Ciri-cirinya:
1. Tree boleh kosong (*empty tree*).
2. Hanya ada satu node tanpa induk, yaitu **akar (root)**.
3. Semua node lain punya tepat satu induk.

```
        A            <- root
      / | \
     B  C  D
    / \     \
   E   F     G
  /|\         \
 H I J         K
              / \
             L   M
```

| Istilah | Arti | Contoh pada gambar |
|---|---|---|
| Anak (child) dan induk (parent) | Node di bawah dan di atas sebuah node | B, C, D adalah anak A |
| Lintasan (path) | Urutan node dari satu node ke node lain | A, B, E, J (panjang 3) |
| Saudara (sibling) | Node dengan induk yang sama | F adalah saudara E |
| Derajat (degree) | Jumlah anak sebuah node | Derajat A = 3, C = 0 |
| Daun (leaf) | Node tanpa anak | H, I, J, F, C, L, M |
| Simpul dalam (internal node) | Node yang punya anak | B, D, E, G, K |
| Tinggi (height) | Jumlah node terbanyak pada satu cabang | Tinggi pohon = 4 |

## 10.6 Jenis-Jenis Tree

| Jenis | Aturan singkat |
|---|---|
| Ordered tree | Urutan anak-anaknya penting |
| Binary tree | Setiap node punya paling banyak 2 anak. Pada level ke-r (root level 0) ada paling banyak 2^r node |
| Complete binary tree | Semua level terisi penuh, kecuali level terakhir yang terisi dari kiri. Jika sebuah node bernomor K, anak kirinya bernomor 2K, anak kanannya 2K + 1, dan induknya K/2 (dibulatkan ke bawah) |
| Extended binary tree | Setiap node punya tepat 0 atau 2 anak |
| **Binary Search Tree (BST)** | Anak kiri lebih kecil dari induknya, anak kanan lebih besar |
| AVL tree | BST yang selisih tinggi cabang kiri dan kanannya paling banyak 1 |
| Heap tree | Complete binary tree. *Min heap*: induk selalu lebih kecil dari anaknya. *Max heap*: induk selalu lebih besar dari anaknya |

BST adalah struktur dasar yang menggabungkan dua keunggulan: pencarian cepat pada data yang berurutan, serta penambahan dan penghapusan data yang efisien. Pada keadaan terbaik dan rata-rata, ketiga operasi itu tergolong cepat (O(log n)), tetapi jika bentuk tree miring ke satu sisi seperti list, prosesnya bisa menjadi lambat (O(n)) [6]. BST dipakai di berbagai aplikasi pencarian, misalnya pencarian data penduduk yang polanya jadi lebih terstruktur sehingga prosesnya lebih mudah dan cepat [2]. BST juga dipakai untuk menelusuri pohon sandi morse pada aplikasi Android [5], dan pohon biner dipakai untuk menggambarkan jaringan anggota pada aplikasi web multilevel marketing [4]. Untuk menjaga bentuk BST tetap seimbang, dipakai AVL tree yang menyeimbangkan tinggi pohon sendiri lewat proses rotasi [4][5].

## 10.7 Operasi-Operasi dalam Binary Search Tree

BST menyediakan operasi mencari, menambah, dan menghapus data secara efisien berkat aturan anak kiri lebih kecil dan anak kanan lebih besar [7]. Berikut operasi-operasinya:

**A. Insert (menambah node)**
Bandingkan angka baru dengan node yang sedang dilihat. Jika lebih kecil, masuk ke cabang kiri. Jika lebih besar, masuk ke cabang kanan. Ulangi sampai ketemu tempat kosong, lalu letakkan node baru di sana. Contoh: insert 20, 50, 40 menghasilkan 20 sebagai root, 50 anak kanannya, dan 40 anak kiri dari 50.

```
  20
    \
     50
    /
  40
```

Urutan memasukkan angka menentukan bentuk tree. Jika datanya dimasukkan dalam keadaan sudah urut, tree bisa memanjang seperti list dan pencarian jadi lambat [6].

**B. Update (mengubah nilai)**
Jika setelah diubah posisi node tidak lagi sesuai aturan BST, tree harus disusun ulang (regenerasi) supaya aturannya terpenuhi lagi.

**C. Search (mencari node)**
Mulai dari root, lalu bandingkan angka yang dicari dengan node saat ini. Jika sama, selesai. Jika lebih kecil, pindah ke anak kiri. Jika lebih besar, pindah ke anak kanan. Jika sampai di ujung (`NULL`), berarti data tidak ada. Pada tree yang bentuknya seimbang, setiap langkah membuang sekitar separuh kemungkinan, jadi pencarian lebih cepat daripada menelusuri semua data satu per satu [2].

**D. Delete (menghapus node)**

| Kondisi node yang dihapus | Cara menghapus |
|---|---|
| Daun (tanpa anak) | Langsung dihapus |
| Punya 1 anak | Anaknya naik menggantikan posisinya |
| Punya 2 anak | Diganti nilai dari node paling kiri di cabang kanan (nilai terkecil di cabang kanan), atau node paling kanan di cabang kiri (nilai terbesar di cabang kiri) |

Mengganti node yang dihapus dengan node terkecil di cabang kanan adalah cara yang umum dipakai, lalu node lain disusun ulang agar aturan BST tetap terjaga [7].

**E. Most-Left**
Node paling kiri, yaitu node dengan nilai **terkecil**. Caranya: dari root, terus ikuti anak kiri sampai node yang tidak punya anak kiri.

**F. Most-Right**
Node paling kanan, yaitu node dengan nilai **terbesar**. Caranya: dari root, terus ikuti anak kanan sampai node yang tidak punya anak kanan.

## 10.8 Traversal pada Binary Tree

**Traversal** berarti menelusuri dan mengunjungi semua node tree satu per satu. Ada tiga urutan, dengan R adalah root, T1 cabang kiri, dan T2 cabang kanan:

| Nama | Urutan kunjungan | Cara mengingat |
|---|---|---|
| Pre-order | R, T1, T2 | Root dulu |
| In-order | T1, R, T2 | Root di tengah (pada BST hasilnya selalu urut naik) |
| Post-order | T1, T2, R | Root terakhir |

Contoh pada tree dengan root 1 (anak kiri 2 dan 4, dengan 2 punya anak 5 dan 7, 5 punya anak 10, serta 4 punya anak 8 dan 9):

```
          1
        /   \
       2     4
      / \   / \
     5   7 8   9
    /
   10
```

| Traversal | Hasil |
|---|---|
| Pre-order | 1 - 2 - 5 - 10 - 7 - 4 - 8 - 9 |
| In-order | 10 - 5 - 2 - 7 - 1 - 8 - 4 - 9 |
| Post-order | 10 - 5 - 7 - 2 - 8 - 9 - 4 - 1 |

Semua traversal ditulis dengan rekursif, karena setiap cabang adalah tree kecil yang diperlakukan dengan cara yang sama seperti tree besarnya.

## 10.9 ADT Tree (Representasi Linked List)

ADT tree disimpan dalam file `*.h` (deklarasi) dan `*.cpp` (isi fungsi). Tiap node berisi `info` (data) serta pointer `left` dan `right`. Fungsi-fungsi dasarnya mencakup pengecekan tree kosong, pembuatan tree kosong, `alokasi` dan `dealokasi` (membuat dan melepas node), pencarian node, `insert`, `delete`, dan ketiga traversal.



## Guided

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
File `bst.h` adalah *header* yang mendefinisikan bentuk node dan daftar fungsi untuk Binary Search Tree. Struct `BST` adalah node yang menyimpan angka (`angka`) serta dua pointer ke anak kiri dan anak kanan (`left`, `right`). Tipe `node` adalah pointer ke struct tersebut, sedangkan `BinTree` adalah nama lain dari `node` yang dipakai untuk menunjuk seluruh tree (cukup dengan menunjuk root). Makro `Nil` dipakai sebagai pengganti `NULL`. Fungsi yang dideklarasikan terbagi menjadi: dasar (`isEmpty`, `createTree`, `alokasi`, `dealokasi`), operasi data (`insertNode`, `searchByData`, `deleteNode`, `deleteTree`), penelusuran (`preOrder`, `inOrder`, `postOrder`), serta informasi tree (`mostLeft`, `mostRight`, `size`, `height`).

### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
File `bst.cpp` berisi isi dari semua fungsi di `bst.h`. Catatan pada kode menjelaskan bahwa parameter `tree` bisa berarti root maupun node lain, karena setiap node adalah akar dari cabangnya sendiri.

*   **Dasar:** `isEmpty` mengecek apakah tree bernilai `Nil`, `createTree` mengosongkan tree, `alokasi` membuat node baru dengan anak kiri dan kanan `Nil`, dan `dealokasi` melepas node dari memori.
*   **`insertNode`:** Rekursif. Jika tempatnya kosong, node baru dipasang di situ dan muncul pesan berhasil. Jika angka lebih kecil, lanjut ke kiri. Jika lebih besar, lanjut ke kanan. Angka yang sudah ada diabaikan sehingga tidak muncul dua kali.
*   **`searchByData`:** Memakai perulangan `while` dari root sambil mencatat `parent`. Jika ketemu, program menampilkan angka, parent, sibling (saudara), serta anak kiri dan kanan. Tanda `-` ditampilkan jika datanya tidak ada.
*   **`preOrder`, `inOrder`, `postOrder`:** Tiga cara menelusuri tree secara rekursif, yang bedanya hanya pada posisi `cout` terhadap dua pemanggilan rekursif.
*   **`deleteNode`:** Mencari node secara rekursif lalu menangani empat kasus: daun, hanya punya anak kanan, hanya punya anak kiri, dan punya dua anak. Pada kasus dua anak, nilai node diganti dengan nilai `mostLeft` dari cabang kanan (nilai terkecil di sebelah kanan), lalu node pengganti itu dihapus dari cabang kanan. Fungsi mengembalikan `true` jika berhasil dan `false` jika data tidak ditemukan.
*   **`mostLeft` dan `mostRight`:** Berjalan terus ke kiri atau ke kanan sampai ujung.
*   **`deleteTree`:** Menghapus anak kiri, anak kanan, lalu node itu sendiri, sehingga seluruh tree kosong.
*   **`size` dan `height`:** `size` menghitung semua node (1 + isi kiri + isi kanan). `height` menghitung tinggi, dengan nilai `-1` untuk tree kosong dan `0` untuk tree yang hanya berisi root.

### 3. main.cpp

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
File `main.cpp` adalah program utama berbentuk **menu** yang berulang (`do...while`) sampai pengguna memilih `0`. Di awal, tree dibuat kosong dengan `createTree`. Pilihan menu dan fungsi yang dipanggil:

| Pilihan | Menu | Fungsi yang dipanggil |
|---|---|---|
| 1 | Insert Node | `insertNode(tree, alokasi(angka))` |
| 2 | Delete Node | `deleteNode` |
| 3 | Search Data | `searchByData` |
| 4 | Tampilkan PreOrder | `preOrder` |
| 5 | Tampilkan InOrder | `inOrder` |
| 6 | Tampilkan PostOrder | `postOrder` |
| 7 | Size Tree | `size` |
| 8 | Height Tree | `height` |
| 9 | Tampilkan mostright | `mostRight` |
| 10 | Tampilkan mostleft | `mostLeft` |
| 11 | Delete Seluruh Tree | `deleteTree` |
| 0 | Keluar | berhenti |

Hampir semua menu mengecek `isEmpty` lebih dulu, sehingga jika tree masih kosong muncul pesan "Tree kosong!" dan program tidak error. Pilihan di luar daftar akan menampilkan "Pilihan tidak valid!".

## Unguided

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file “bstree.h”:
Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”

```C++
// bstree.h
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

#endif
```
```C++
// bstree.cpp
#include "bstree.h"

address alokasi(infotype x) {
    return new Node{x, Nil, Nil};
}

void insertNode(address &root, infotype x) {
    if (root == Nil) root = alokasi(x);
    else if (x < root->info) insertNode(root->left, x);
    else if (x > root->info) insertNode(root->right, x);
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) return root;
    return findNode(x, x < root->info ? root->left : root->right);
}

void printInorder(address root) {
    if (root == Nil) return;
    printInorder(root->left);
    cout << root->info << " - ";
    printInorder(root->right);
}
```
```C++
// main.cpp
#include "bstree.h"

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << endl;

    for (int x : {4, 9})
        cout << "Cari " << x << " : " << (findNode(x, root) ? "ketemu" : "tidak ada") << endl;
    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Output-10-1.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul10_Haidar_Zacky/blob/ee4ff8f579055e2cb5408f729e743f8685f218a4/Output-10-1.png)

**Penjelasan Singkat:**
Soal 1 meminta ADT Binary Search Tree berbasis linked list dengan empat fungsi: `alokasi`, `insertNode`, `findNode`, dan `printInorder`. Delapan angka (1, 2, 6, 4, 5, 3, 6, 7) dimasukkan satu per satu, lalu tree dicetak secara in-order sehingga hasilnya urut naik.

**Alur Kode:**
*   **`bstree.h`**: Mendefinisikan `infotype`, `address` (pointer ke `Node`), struct `Node` (`info`, `left`, `right`), dan keempat prototipe fungsi.
*   **`bstree.cpp`**:
    *   `alokasi`: Membuat node baru dengan anak kiri dan kanan `Nil`.
    *   `insertNode`: Rekursif. Jika posisi kosong, pasang node baru. Jika lebih kecil ke kiri, jika lebih besar ke kanan. Angka sama diabaikan.
    *   `findNode`: Rekursif. Berhenti jika node kosong atau ketemu, lalu turun ke kiri atau kanan sesuai besar kecilnya angka.
    *   `printInorder`: Cetak kiri, lalu node, lalu kanan.
*   **`main.cpp`**: Memasukkan angka sesuai soal, mencetak in-order, lalu mencoba `findNode` dengan angka 4 (ada) dan 9 (tidak ada).

**Poin Penting:** Angka `6` dimasukkan dua kali, tetapi hanya muncul sekali pada hasil karena `insertNode` mengabaikan angka yang sudah ada. Hasil in-order `1 - 2 - 3 - 4 - 5 - 6 - 7 -` selalu urut karena aturan BST (kiri lebih kecil, kanan lebih besar).


### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut.
*   fungsi **hitungJumlahNode**( root : address ) : integer, mengembalikan banyak node di dalam BST.
*   fungsi **hitungTotalInfo**( root : address, start : integer ) : integer, mengembalikan jumlah (total) info dari semua node di dalam BST.
*   fungsi **hitungKedalaman**( root : address, start : integer ) : integer, mengembalikan kedalaman maksimal binary tree secara rekursif.

```C++
// bstree.h
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif
```
```C++
// bstree.cpp
#include <algorithm>
#include "bstree.h"

address alokasi(infotype x) {
    return new Node{x, Nil, Nil};
}

void insertNode(address &root, infotype x) {
    if (root == Nil) root = alokasi(x);
    else if (x < root->info) insertNode(root->left, x);
    else if (x > root->info) insertNode(root->right, x);
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) return root;
    return findNode(x, x < root->info ? root->left : root->right);
}

void printInorder(address root) {
    if (root == Nil) return;
    printInorder(root->left);
    cout << root->info << " - ";
    printInorder(root->right);
}

int hitungJumlahNode(address root) {
    return root == Nil ? 0 : 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) return start;
    return hitungTotalInfo(root->right, hitungTotalInfo(root->left, start + root->info));
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) return start;
    return max(hitungKedalaman(root->left, start + 1), hitungKedalaman(root->right, start + 1));
}
```
```C++
// main.cpp
#include "bstree.h"

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;
    return 0;
}
```
### Output Unguided 2 :

##### Output 1
![Output-10-2.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul10_Haidar_Zacky/blob/ee4ff8f579055e2cb5408f729e743f8685f218a4/Output-10-2.png)

**Penjelasan Singkat:**
Soal 2 menambahkan tiga fungsi hitung rekursif pada ADT soal 1. Tree yang terbentuk dari urutan input soal adalah:

```
1
 \
  2
   \
    6
   / \
  4   7
 / \
3   5
```

**Alur Kode:**
*   **`hitungJumlahNode`**: Tree kosong dihitung 0. Selain itu, hitung 1 (node ini) ditambah isi cabang kiri dan cabang kanan.
*   **`hitungTotalInfo`**: Parameter `start` berperan sebagai jumlah sementara. Setiap node menambahkan `info`-nya ke `start`, lalu hasilnya diteruskan ke cabang kiri dan cabang kanan. Pada tree kosong, `start` dikembalikan apa adanya.
*   **`hitungKedalaman`**: Parameter `start` adalah level saat ini. Setiap turun satu cabang, `start` ditambah 1. Pada tree kosong, level itu yang dikembalikan, lalu diambil yang terbesar antara cabang kiri dan kanan memakai `max`.
*   **`main.cpp`**: Sama seperti soal 1, lalu mencetak kedalaman, jumlah node, dan total. Nilai awal `start` adalah 0.

**Poin Penting:** Hasilnya `kedalaman : 5` (jalur terpanjang 1, 2, 6, 4, 3), `jumlah node : 7`, dan `total : 28` (1 + 2 + 3 + 4 + 5 + 6 + 7). Perhatikan bahwa kedalaman dihitung dalam jumlah node (lima node pada jalur terpanjang), sehingga berbeda dengan fungsi `height` pada guided yang menghitung dalam jumlah garis (nilainya 4 untuk tree yang sama).


### 3. Print tree secara pre-order dan post-order.

```C++
// bstree.h
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void printPreorder(address root);
void printPostorder(address root);

#endif
```
```C++
// bstree.cpp
#include "bstree.h"

address alokasi(infotype x) {
    return new Node{x, Nil, Nil};
}

void insertNode(address &root, infotype x) {
    if (root == Nil) root = alokasi(x);
    else if (x < root->info) insertNode(root->left, x);
    else if (x > root->info) insertNode(root->right, x);
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) return root;
    return findNode(x, x < root->info ? root->left : root->right);
}

void printInorder(address root) {
    if (root == Nil) return;
    printInorder(root->left);
    cout << root->info << " - ";
    printInorder(root->right);
}

void printPreorder(address root) {
    if (root == Nil) return;
    cout << root->info << " - ";
    printPreorder(root->left);
    printPreorder(root->right);
}

void printPostorder(address root) {
    if (root == Nil) return;
    printPostorder(root->left);
    printPostorder(root->right);
    cout << root->info << " - ";
}
```
```C++
// main.cpp
#include "bstree.h"

int main() {
    address root = Nil;
    for (int x : {6, 4, 7, 2, 5, 1, 3}) insertNode(root, x);

    cout << "Pre-order  : ";
    printPreorder(root);
    cout << endl << "Post-order : ";
    printPostorder(root);
    cout << endl;
    return 0;
}
```
### Output Unguided 3 :

##### Output 1
![Output-10-3.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul10_Haidar_Zacky/blob/ee4ff8f579055e2cb5408f729e743f8685f218a4/Output-10-3.png)

**Penjelasan Singkat:**
Soal 3 meminta tree pada Gambar 10-18 dicetak secara pre-order dan post-order. Agar tree-nya sama persis dengan gambar, angka dimasukkan dengan urutan 6, 4, 7, 2, 5, 1, 3 sehingga terbentuk:

```
        6
      /   \
     4     7
    / \
   2   5
  / \
 1   3
```

**Alur Kode:**
*   **`bstree.h`**: Sama seperti soal 1, ditambah prototipe `printPreorder` dan `printPostorder`.
*   **`bstree.cpp`**:
    *   `printPreorder`: Cetak node dulu, lalu kiri, lalu kanan.
    *   `printPostorder`: Cetak kiri dulu, lalu kanan, lalu node di akhir.
*   **`main.cpp`**: Membangun tree dengan perulangan `for`, lalu mencetak kedua urutan.

**Poin Penting:** Pre-order menghasilkan `6 - 4 - 2 - 1 - 3 - 5 - 7 -`, yaitu root selalu muncul paling awal. Post-order menghasilkan `1 - 3 - 2 - 5 - 4 - 7 - 6 -`, yaitu root selalu muncul paling akhir. Dua urutan ini bisa dicek manual dengan menelusuri gambar tree.

## Kesimpulan

Berdasarkan praktikum Modul 10 tentang Tree dan Rekursif, diperoleh kesimpulan berikut:

1. **Konsep Rekursif:**
    *   Rekursif adalah fungsi yang memanggil dirinya sendiri sampai **kondisi berhenti** terpenuhi.
    *   Kodenya biasanya lebih singkat dan jelas, tetapi memakai lebih banyak memori dan waktu daripada perulangan biasa [1][3].

2. **Konsep Tree dan Binary Search Tree:**
    *   Tree adalah struktur data bercabang dengan satu root, dan setiap node lain punya satu induk.
    *   Pada Binary Search Tree, anak kiri selalu lebih kecil dan anak kanan selalu lebih besar dari induknya. Aturan ini membuat pencarian lebih terarah dan cepat, terutama bila tree seimbang [2][5][6].

3. **Operasi pada BST (Guided):**

    | Operasi | Cara Kerja Singkat |
    |---|---|
    | Insert | Bandingkan, turun ke kiri atau kanan sampai ketemu tempat kosong |
    | Search | Bandingkan dari root sampai ketemu atau sampai ujung (`Nil`) |
    | Delete | Ada 4 kasus: daun, satu anak (kiri atau kanan), dan dua anak (diganti node paling kiri di cabang kanan) |
    | Most-Left / Most-Right | Terus ke kiri (terkecil) atau terus ke kanan (terbesar) |
    | Size / Height | Hitung jumlah node dan tinggi secara rekursif |

4. **Traversal (Unguided):** Tiga urutan penelusuran tree berbeda pada posisi root:

    | Traversal | Urutan | Hasil pada Tree Soal 3 |
    |---|---|---|
    | Pre-order | Root, kiri, kanan | 6 - 4 - 2 - 1 - 3 - 5 - 7 |
    | In-order | Kiri, root, kanan | Urut naik (pada BST) |
    | Post-order | Kiri, kanan, root | 1 - 3 - 2 - 5 - 4 - 7 - 6 |

5. **Hal Teknis yang Perlu Diperhatikan:**
    *   Selalu pastikan ada kondisi berhenti pada fungsi rekursif, biasanya saat node bernilai `Nil`.
    *   Cek tree kosong sebelum mencari, menghapus, atau mencetak.
    *   Pada penghapusan node dengan dua anak, cari node pengganti dulu agar aturan BST tetap terjaga.
    *   Jangan lupa melepas memori dengan `dealokasi` setelah node dihapus.

6. **Kelebihan dan Batasan:**
    *   BST sangat cepat bila bentuknya seimbang. Jika data dimasukkan dalam keadaan sudah urut, tree bisa menjadi memanjang seperti list dan kecepatannya menurun [6].
    *   Karena itu ada pengembangan seperti AVL tree dan splay tree yang menjaga bentuk tree tetap baik [4][5][6].

## Referensi

[1] Modul Praktikum Struktur Data. (n.d.). *Modul 10: TREE (Bagian Pertama)*. Fakultas Informatika, Telkom University (Informatics Lab).

[2] Malau, E., & Sirait, H. P. (2021). Implementasi teknik binary search tree pada pencarian data penduduk. *KAKIFIKOM (Kumpulan Artikel Karya Ilmiah Fakultas Ilmu Komputer), 3*(2), 87–94. https://doi.org/10.54367/kakifikom.v3i2.1794

[3] Putri, S. A. A., Indihafsari, M., Saputra, W., & Dristyan, F. (2025). Optimalisasi pencarian data menggunakan algoritma binary search pada struktur data array terurut. *JOCSTEC, 3*(3), 141–145. https://doi.org/10.59435/jocstec.v3i3.463

[4] Mulyana, I. H., & Rifqi, M. (2020). Implementasi algoritma binary tree dan sequential searching pada aplikasi web multilevel marketing. *Jurnal Informatika: Jurnal Pengembangan IT, 5*(3), 83–87. https://doi.org/10.30591/jpit.v5i3.2087

[5] Chafid, N., & Saputra, A. (2024). Penerapan metode binary search tree untuk deskripsi sandi morse berbasis Android. *Jurnal Ilmiah Universitas Satya Negara Indonesia (JISNI), 2*(2), 48–57.

[6] Štrbac-Savić, S., Tomašević, M., Maček, N., & Minchev, Z. (2022). Comparative performance evaluation of suboptimal binary search trees. *Journal of Computer and Forensic Sciences, 1*(1), 29–45. https://doi.org/10.5937/1-42709

[7] Sarevska, M. (2024). Data structures comparison for element deletion including stack and queue. *WSEAS Transactions on Communications, 23*. https://doi.org/10.37394/23204.2024.23.15
