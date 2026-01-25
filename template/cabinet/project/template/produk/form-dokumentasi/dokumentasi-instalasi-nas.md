# 

| RINGKASAN EKSEKUTIF  |                |              |           |
| :------------------- | :------------- | :----------- | :-------- |
| **Marketing**        | **-**          | **Customer** | **-**     |
|                      | -              |              | -         |
|                      | -              |              | -         |
| **Identifier**       | BTL/DKM/II/001 | **Account**  | -         |
| **Expiration**       | **\-**         | **SKU**      |           |
| **Published**        | Limited        | **Currency** | IDR       |
| **Package**          | Dokumentasi    | **Access**   | -         |
| **Release Approval** |                | **Date**     | mm, dd/yy |
|                      |                | **By**       |           |

### **SYNOLOGY DS223J**

[image]

#### BASE KNOWLEDGE

| No   | Nama                      | Keterangan                                                                                                                                                                                                                                                                                                   |
| :--- | :------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1\.  | Indikator STATUS          | Menampilkan status sistem. Untuk informasi lebih lanjut, lihat “Mode sistem dan indikator LED”.                                                                                                                                                                                                              |
| 2\.  | Indikator LAN             | Menampilkan status koneksi jaringan. Untuk informasi lebih lanjut, lihat “Indikator LED lainnya”.                                                                                                                                                                                                            |
| 3\.  | Indikator Status Drive    | Menampilkan status drive. Untuk informasi lebih lanjut, lihat “Indikator LED lainnya”.                                                                                                                                                                                                                       |
| 4\.  | Tombol dan Indikator DAYA | Tekan untuk menghidupkan NAS Synology Anda. Untuk mematikan NAS Synology Anda, tekan dan tahan hingga Anda mendengar bunyi bip dan LED Daya mulai berkedip.                                                                                                                                                  |
| 5\.  | Fan                       | Membuang kelebihan panas dan mendinginkan sistem. Jika kipas tidak berfungsi, NAS Synology akan mengeluarkan suara bip.                                                                                                                                                                                      |
| 6\.  | Port LAN                  | Hubungkan kabel jaringan lokal.                                                                                                                                                                                                                                                                              |
| 7\.  | Port USB 3.2 Gen 1        | Hubungkan drive eksternal atau perangkat USB lainnya ke NAS Synology di sini.                                                                                                                                                                                                                                |
| 8\.  | Tombol RESET              | Mode 1 Tekan dan tahan hingga terdengar bunyi bip untuk mengembalikan alamat IP, server DNS, dan kata sandi akun admin ke default. Mode 2 Tekan dan tahan hingga terdengar bunyi bip, segera lepaskan tombol, lalu tekan dan tahan lagi dalam waktu 10 detik untuk menginstal ulang DiskStation Manager DSM. |
| 9\.  | Port Daya                 | Hubungkan kabel listrik di sini.                                                                                                                                                                                                                                                                             |
| 10\. | Slot Keamanan Kensington  | Pasang kunci pengaman Kensington di sini.                                                                                                                                                                                                                                                                    |

##### **Identifikasi Mode Sistem**

| Mode sistem | LED DAYA	 | LED STATUS |  |
| ----- | :---- | ----- | :---- |
|  | **Biru**	 | **Hijau** | **Mati** |
| Menyalakan | Berkedip	 | Mati | Mati |
| Mematikan | Berkedip	 | Statis | Mati/Statis1 |
| DSM belum siap | Statis | Berkedip | Mati/Berkedip1 |
| DSM siap digunakan | Statis | Statis | Mati/Statis1 |
| Hibernasi | Statis | Mati | Mati/Statis1 |
| Aplikasi | Statis | Beralih |  |
| dimatikan | Mati | Mati | Mati |

**Note:** **(1)** Jika LED STATUS tetap berwarna oranye statis atau berkedip oranye terus menerus, ini menunjukkan adanya kesalahan sistem seperti kegagalan kipas, sistem terlalu panas, atau penurunan volume. Silakan masuk ke DSM untuk informasi detail

#### **ACCOUNT INFORMATION**

| No | User Name | Password | Access |
| :---- | :---- | :---- | :---- |
| 1\. | sysadmin | DataCenter1511 | Administrator |
| 2\.  | dafanyauser | Dafanya2025 | User |
| 3\. | dafanyaprint | Dafanya2025 | User |

**Note : (1)** Jangan berikan password superadmin kepada orang yang tidak berwenang.

#### **USER MANAGEMENT**

##### **Create User**

1. Untuk melakukan user management anda perlu ke **menu aplikasi \> control panel**.  
   
2. Didalam menu control panel silahkan anda pilih **User & Group.**  
   di dalam menu ini akan ditampilkan users yang dimiliki oleh anda.  
 
3. Anda dapat membuat user baru dengan mengklik **Create \> Create User**.  
 
4. lalu akan muncul jendela **User Creation Wizzard.**  
   disini anda akan diminta untuk mengisi Nama, Deskripsi (Optional), Email (Optional) dan memberikan Password untuk user yang akan anda buat.  

5. Selanjutnya **tentukan Grup** dimana User akan bergabung.  
   jika anda ingin membuat admin maka centang di Group administrators.  
   jika anda ingin membuat User biasa ana hanya perlu mencentang Group users.  
 
6. Selanjutnya anda akan mengatur **akses Folders** kepada user yang akan dibuat.  
   anda dapat memberikan akses user tersebut read/write, read only, atau tidak memberikan akses sama sekali.  

7. Lalu anda akan mengatur **limit kapasitas** pada user yang akan anda buat.   
   jika tidak ingin membatasi kapasitas pada user tetap pilih unlimited dan klik next.  

8. Kemudian anda akan diberikan pilihan untuk aplikasi mana saja yang diperbolehkan untuk user ini.  
   anda dapat memberikan full access atau jika ingin mengaktifkan file sharing di Windows atau Mac anda harus memberikan akses pada aplikasi **SMB.**  

9. Tahap selanjutnya anda dapat mengatur **limit kecepatan** dari transfer file setiap data.   
   jika tidak ingin membatasi kecepatan maka langsung klik next.  
 
10. Terakhir anda akan diminta untuk **mengkonfirmasi** seluruh informasi dan akses yang telah dibuat tadi. Jika sudah benar klik next.  

###### **Edit User**

1. Untuk mengedit user yang telah anda buat, klik user yang akan anda edit lalu klik **Edit.**  
   
2. Anda dapat mengedit **Info** di kolom ini.  
   
3. Anda dapat mengubah **Group** yang diberikan kepada user  
 
4. Anda dapat mengubah **Permissions** pada user ini.  

5. Anda dapat mengubah **Quota** atau limit kapasitas pada user.  
 
6. Anda dapat mengubah **izin aplikasi** yang diberikan kepada user.  
 
7. Anda juga dapat mengatur **limit kecepatan** kembali yang diberikan kepada user.  

#### **FOLDER MANAGEMENT**

###### **Shared Folder**

1. Untuk melakukan user management anda perlu ke **menu aplikasi \> control panel**.  

2. Di Dalam menu control panel silahkan anda pilih **Shared Folders.**  
   di dalam menu ini akan ditampilkan folder sharing untuk mengatur folder yang dapat diakses.  
   

3. Untuk membuat folder klik tombol **Create \> Create.**  
 
4. Lalu akan muncul jendela **Shared Folder Creation Wizzard.**  
   Pada jendela ini pertama kali anda akan diminta untuk mengisi informasi Nama, Deskripsi (Optional) dan lokasi folder yang akan dibuat.  

5. Kemudian akan muncul menu **Enable Additional Security Measure**  
   ada dapat menskip proses ini jika tidak ingin folder yang anda buat di enkripsi.  
 
6. Lalu anda akan diberikan pilihan untuk **Configure Advanced Settings.**  
- Anda dapat menyalakan data checksum untuk mendeteksi data rusak dan otomatis memulihkannya.  
- Anda dapat menyalakan shared folder quota untuk memberikan limit kapasitas kepada folder yang akan dibuat.  
- Jika anda tidak ingin menyalakan kedua setting tersebut klik next.  

5. Lalu anda akan diminta mengkonfirmasi seluruh informasi dan permission yang telah anda masukan.   
 
6. Kemudian anda akan melakukan **Configure User Permissions.**  
   Anda dapat mengatur user mana saja yang dapat mengakses folder, memberikan akses read/write, read only, atau tidak diberikan akses apapun.  

7. klik Apply untuk menerapkan pengaturan dan folder anda akan terbuat.  

#### **CONNECT NAS KE WINDOWS**

Untuk membuat koneksi windows ke NAS anda perlu melakukan langkah awal setting pada **Network Sharing Center.**

1. Buka setting dengan menekan tombol windows.
2. Pilih Network & Internet dan klik **Advanced Network Setting.**       
3. Pilih **Advanced Sharing Setting.**  
4. klik Private Networks pada menu ini lakukan:  
	- klik On pada Network discovery  
	- Centang set up network connected devices automatically  
	- klik On pada file and printer setting  
5. klik Public Networks pada menu ini lakukan:  
	- klik On pada Network discovery  
	- klik On pada file and printer setting  
6. Klik All Networks  
	- klik On pada public folder sharing  
	- file sharing connection gunakan 128-bit encryption  
	- klik Off pada Password protected sharing  

7. Untuk mengkoneksikan NAS ke Komputer terlebih dahulu buka **File Manager**  
 
8. Pergi ke bagian **Network** Akan muncul list Network yang tersedia melalui jaringan LAN.  
 
9. klik nama koneksi NAS anda contoh “datacenter.”  

10. Maka akan muncul jendela **Windows Security.**  

11. Isikan **User name** dan **Password** yang telah dibuat pada NAS sebelumnya, centang pada bagian Remember my credential agar tidak selalu diminta password.  
  
12. klik OK dan anda akan masuk kedalam sharing folder yang telah disediakan.  

**CONNECT NAS KE MAC**

1. buka aplikasi Finder.  
 
2. Pilih **Go** pada menu bar di atas.  
 
3. Pilih **Connect to server.**  
 
4. Ketik alamat server ke dalam kolom “Alamat Server”.  
   contoh: smb://192.168.18.21  
 
5. Klik **Connect.**  
 
6. Pilih **Guest** atau **Registered User**, jika menggunakan user yang telah dibuat di NAS pilih **Registered User.**  
 
7. Ketikan **User name** dan **Password** yang dimiliki User.  
 
8. klik **Connect**.  
 
9. Maka di Finder akan otomatis muncul shared folder pada NAS.  

#### **LOGIN MENGGUNAKAN AKUN LAIN DI WINDOWS**

1. Buka **control panel**  
 
2. Masuk ke menu **User Accounts**  
 
3. Masuk ke menu **Credential Manager**  
 
4. Pilih **Windows Credential**  
 
5. Didalam menu Windows Credential pastikan ada alamat IP atau nama NAS seperti (**192.168.100.101** atau **datacenter**) lalu klik segitiga kebawah  

6. Klik **Remove** dan klik **Yes**  
 
7. Ulangi kembali cara masuk ke NAS menggunakan **File Manager**  
   

**Hormat Kami**

Direktur   
**Muhammad Haydar Ilham K.** 
