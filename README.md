# Form Data App

Nama : Gilang Happy Dwinugroho 
NIM : H1D023015
Shift : C

## Proses Parsing Data
1. **Input Data**: Pengguna mengisi form di halaman `FormData` dengan Nama, NIM, dan Tahun Lahir.
2. **Validasi**: Data divalidasi menggunakan `Form` dan `TextFormField` validator.
3. **Navigasi**: Saat tombol "Simpan" ditekan, data dikirim ke halaman `TampilData` menggunakan `Navigator.push` dengan `MaterialPageRoute`.
4. **Parsing Parameter**: Data diterima sebagai parameter konstruktor di `TampilData` (nama, nim, tahunLahir).
5. **Tampilan**: Data ditampilkan dalam teks, dengan umur dihitung dari tahun lahir saat ini.
