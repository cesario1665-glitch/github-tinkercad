# github-tinkercad
Tugas Kelompok Praktikum Sistem Digital Shift D
Simulasi Gerbang Logika berbasis web menggunakan Tinkercad

Anggota kelompok 3:
1. Aluis Vigo Alfani             (H1H025030)
2. Septia Fitri Ramadhani        (H1H025019)
3. Cesario Agassi Chandra Wibawa (H1H025051)
   
Komponen Utama dan Jalur Distribusi Daya

Setiap blok rangkaian menggunakan framework interkoneksi yang identik untuk mengaktifkan IC digital seri 74HC (High-speed CMOS):

 Penyaluran Daya (VCC & GND): 
   Kabel merah muda menyalurkan tegangan positif dari power supply langsung ke pin VCC IC (biasanya pin 14) dan pin atas sakelar. Kabel hitam menghubungkan kutub negatif ke pin Ground IC (biasanya pin 7) serta kaki katoda LED melalui resistor pembatas arus.
 Mekanisme Input (DIP Switch): 
   Sakelar berfungsi sebagai pembentuk logika. Ketika sakelar digeser ke posisi ON, jalur dari VCC akan terhubung langsung ke pin input IC, menghasilkan logika 1 (HIGH).
 Indikator Output: Output dari IC (kabel hitam dekat LED) dihubungkan ke kaki anoda LED. Resistor dipasang seri pada kaki katoda menuju GND untuk mencegah arus berlebih yang bisa merusak LED.
 
Analisis Teknis Tiap Gerbang Logika
1. Gerbang AND (IC 74HC08)
   Konfigurasi Pin: Input 1 dihubungkan ke pin 1, Input 2 ke pin 2, dan Output diambil dari pin 3.Prinsip Kerja: Secara matematis mengimplementasikan perkalian Boolean (Y = A . B). Arus hanya akan mengalir menuju LED jika kedua gerbang input menerima tegangan HIGH secara bersamaan.

2. Gerbang OR (IC 74HC32)
   Konfigurasi Pin: Menggunakan interkoneksi pin yang mirip dengan 74HC08 (Pin 1 & 2 sebagai input, pin 3 sebagai output).Prinsip Kerja: Mengimplementasikan penjumlahan Boolean (Y = A + B). Gerbang internal IC menggunakan konfigurasi paralel, sehingga jika salah satu saja sakelar mengalirkan arus (HIGH), jalur output pin 3 akan langsung aktif dan menyalakan LED.

3. Gerbang NOT / Inverter (IC 74HC04)
   Konfigurasi Pin: Input masuk melalui pin 1, dan output langsung dikeluarkan melalui pin 2. Rangkaian ini hanya membutuhkan satu jalur input dari sakelar tunggal.
   Prinsip Kerja: Berfungsi sebagai pembalik fasa (Y = A̅). Ketika sakelar OFF (logika 0), sirkuit internal IC justru mengonversinya menjadi tegangan keluran (HIGH) sehingga LED menyala, dan sebaliknya.

4. Gerbang NAND (IC 74HC00)
   Konfigurasi Pin: Pin 1 dan pin 2 sebagai input, pin 3 sebagai output.Prinsip Kerja: Merupakan kombinasi gerbang AND yang langsung di-invert (Y = A̅  . B̅). Output akan selalu bernilai HIGH (LED menyala) dalam kondisi default atau saat salah satu sakelar mati. LED baru akan padam total jika kondisi input terpenuhi semuanya (keduanya ON).

5. Gerbang NOR (IC 74HC02)
   Konfigurasi Pin: Perlu diperhatikan, IC 74HC02 memiliki susunan pin yang berbeda dari gerbang dasar lainnya (karena susunan layout internalnya). Pin 1 justru bertindak sebagai Output, sedangkan Pin 2 dan Pin 3 bertindak sebagai Input.
   Prinsip Kerja: Mengimplementasikan fungsi (Y = A̅ + B̅). LED hanya bisa menyala jika tidak ada arus sama sekali yang masuk ke pin input (kedua sakelar posisi OFF).

6. Gerbang XOR / Exclusive-OR (IC 74HC86)
   Konfigurasi Pin: Input 1 pada pin 1, Input 2 pada pin 2, dan Output pada pin 3.
   Prinsip Kerja: Menggunakan fungsi logika (Y = AB̅ + A̅B). Gerbang ini mendeteksi perbedaan potensial antar input. LED hanya akan menyala jika kondisi kedua sakelar saling berlawanan (ganjil). Jika kedua input bernilai sama (0 dan 0, atau 1 dan 1), output otomatis terkunci di logika LOW.

7. Rangkaian Kombinasi XNOR
   Konfigurasi Pin: Rangkaian ini memanfaatkan dua buah IC sekaligus. Input dari sakelar pertama-tama masuk ke input IC 74HC86 (XOR) pada pin 1 dan 2. Output dari pin 3 IC XOR kemudian dijumper menggunakan kabel hitam menuju pin input IC 74HC04 (NOT). Output akhir diambil dari IC NOT untuk menyalakan LED.
   Prinsip Kerja: Karena tidak menggunakan IC XNOR tunggal (seperti 74HC266), rangkaian ini membalik (invert) hasil dari gerbang XOR secara manual (Y= A̅  oplus B̅). Hasil akhirnya adalah pendeteksi kesamaan: LED hanya menyala jika kedua sakelar berada di posisi yang sama (sama-sama ON atau sama-sama OFF).


RANGKAIAN GERBANG

1. rangkaian AND
   <img width="252" height="291" alt="image" src="https://github.com/user-attachments/assets/74481861-f413-4f70-8ee8-223f1ae94a9c" />
2. rangkaian OR
   <img width="260" height="251" alt="image" src="https://github.com/user-attachments/assets/f9ce6a42-ea8f-43cc-ba3d-9d37b922173b" />
3. rangkaian NOT
   <img width="292" height="271" alt="image" src="https://github.com/user-attachments/assets/acde139b-d327-4aa2-a7be-3c4895eab1cc" />
4. rangkaian NAND
   <img width="285" height="227" alt="image" src="https://github.com/user-attachments/assets/2da8abb7-dd94-4671-8b10-337cac304c72" />
5. rangkaian NOR
   <img width="332" height="244" alt="image" src="https://github.com/user-attachments/assets/514f62ae-2f81-4489-bdb7-15d074a1a5fe" />
6. rangkaian XOR
   <img width="361" height="239" alt="image" src="https://github.com/user-attachments/assets/23650e6c-1269-4ef7-9472-e4369d3c5ead" />
7. rangkaian XNOR
   <img width="311" height="329" alt="image" src="https://github.com/user-attachments/assets/fb842ae7-4642-4ebd-8a48-2979d4dcb82a" />

LINK TINKERCAD
https://www.tinkercad.com/things/adxa3MeOZtq-tinkercad-gerbang-logika-pertemuan-8/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=yBPER21x_pIDgTSUKhGz_pGuxm9Myhqy2EYLy34Y3Eg
https://www.tinkercad.com/things/adxa3MeOZtq-tinkercad-gerbang-logika-pertemuan-8/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard&sharecode=yBPER21x_pIDgTSUKhGz_pGuxm9Myhqy2EYLy34Y3Eg
