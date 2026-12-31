# Panduan Sesudu Dessert

## 1. Sediakan Google Sheet
1. Upload `Sesudu Menu.xlsx` ke Google Drive, buka, kemudian **File > Save as Google Sheets**. Guna fail Google Sheets yang baru itu.
2. **File > Share > Publish to web**. Pilih tab **Produk** dan format **Comma-separated values (.csv)**, tekan **Publish**, salin link.
3. Ulang untuk tab **Kedai**.

Sesiapa yang ada link CSV boleh baca isi tab itu. Jangan simpan kos, data customer atau nota peribadi di situ.

## 2. Sambungkan
Buka `index.html` dengan Notepad (Windows) atau TextEdit mode plain text (Mac). Cari `SHEET_PRODUCTS_URL` dan tampal link di antara tanda petik:

    const SHEET_PRODUCTS_URL = 'https://docs.google.com/.../output=csv';
    const SHEET_STORE_URL    = 'https://docs.google.com/.../output=csv';

## 3. Susun folder

    sesudu/
      index.html
      images/
        minichoc.jpeg
        puddingStrawbeeryChoc.jpeg

Nama fail gambar mesti sama tepat dengan kolum `image`, termasuk huruf besar/kecil.
Kecilkan gambar dulu (sekitar 800px) supaya laju dan jimat kredit.

## 4. Deploy
Buka https://app.netlify.com/drop, daftar, dan drag folder `sesudu`.

## Edit harian (dalam Google Sheet)
| Nak buat apa | Caranya |
|---|---|
| Tukar harga atau penerangan | Edit cell berkenaan |
| Tambah produk | Tambah baris baru (nama dan harga wajib, nama jangan sama) |
| Tanda habis | `stock` = `habis` |
| Sorok produk | `show` = `no` |
| Kategori | `bestsellers`, `new`, `bundles`, `featured` |
| Minimum order | Isi kolum `min`, contoh `48` (kosong = 1) |
| Gabung variety dalam 1 kad | Guna `name` yang sama (cth. `Pudding Cup`) dan isi kolum `variant` (cth. `Strawberry Choc`, `Milky Choc`) |

Perubahan biasanya muncul dalam beberapa minit. Refresh website untuk tengok.

**Gambar baru:** letak dalam folder `images` dan deploy semula folder itu (pada projek Netlify yang sama, bahagian Deploys), supaya link kekal. Atau isi kolum `image` dengan link gambar penuh yang bermula dengan `https://`.
