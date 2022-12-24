## Apakah bisa menggunakan AmikomOne dan AmikomTwo bersamaan?
**TIDAK!!** apabila kamu sudah login di AmikomTWO dan kemudian mencoba login lagi di AmikomONE semua file signature tidak akan bisa digunakan lagi dan harus di export kembali

## Apakah login di AmikomTwo dengan device yang berbeda membuat device lain tidak bisa digunakan?
Tidak, selama kalian login di amikomtwo ketika kalian login di device apapun selama itu juga amikomtwo.Akun kalian tidak akan keluar seperti halnya yang terjadi pada AmikomONE

## Apakah data yang kami inputkan Aman?
Tentu saja aman, web ini bersifat open sources sehingga siapa saja bisa memvalidasi secara langsung aman tidaknya. Dengan catatan hanya menggunakan web yang saya info kan tidak dari web lain selain [amikomtwo.vercel.app](amikomtwo.vercel.app)

## Apakah bisa presensi dari luar amikom?
Bisa, dimanapun kamu presensi, ketika kamu presensi melalui amikom two.status presensimu akan terbaca sebagai **Amikom**

## Apa itu file signature?
singkatnya file tersebut merupkan sebuah tanda tangan digital untuk masing masing akun sehingga bisa digunakan untuk melakukan aksi tertentu tanpa perlu repot repot login lagi(contoh saat ini bisa presensi tanpa login)

## Kenapa membuat AmikomTWO secara terang terangan?
saya Binsar selaku developer amikom two membuat ini untuk menjadi sebuah solusi.

terkadang dari amikom one sendiri mengalami bug lokasi terbaca luar amikom padahal kita sendiri ada dikampus.

Leletnya aplikasi amikom one yang disesbabkan request secara terus menerus.

Dan yang paling penting saya tidak takut akan tuntutan apapun terhadap amikom two.Untuk apa saya takut ketika semua source saya buka dan bisa dicek baik baik apakah saya melakukan tindak kejahatan.

Web AmikomTWO muncul untuk sebagai bukti bahwa tingkat keamanan amikom one masih kurang, terdapat bug yang bisa mengakses data mahasiswa lain


## Kenapa tidak kerja sama dengan IC Amikom?
Saya males saja kontak dengan instansi.Karena biasanya prosesnya ribet. Apabila web ini di notice oleh mereka dan ingin kerja sama.boleh boleh saja

## Bagaimana metode untuk mendapatkan endpoint api dan enkripsi amikom one?
Ada dua cara yaitu menggunakan tehnik MiTM dan Reverse Engineering. mendapatkan endpoint cukup dengan menggunakan MiTM semuanya bisa ke expose lalu untuk enkripsi.kalian perlu membongkar aplikasi amikom one dan lakukan RE untuk mencari file enkripsinya lalu buatlah skematis dari hal tersebut. Saya melakukan RE nya kurang lebih 7 hari pada waktu itu karena perlu mempelajari cara kerja kotlin dan enkripsi pada kotlin terlebih dahulu


## AmikomONE Error setelah login di AmikomTWO
Memang pada dasarnya amiokm one tidak bisa digunakan pada dua device yang berbeda dan tentu saja ketika login di amikom two, amikom one kamu pastilah error.

Hal tersebut bisa ditangani dengan menghapus data aplikasi amikom one pada menu setting masing masing smartphone.