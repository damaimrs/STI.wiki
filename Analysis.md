Analysis

Apa yang terjadi?
	Ada orang yang memasang backdoor lmx.msg pada mesin gripper02 milik perusahaan Gibbon

Siapa korbannya?
	Mesin gripper02 milik perusahaan Gibbon

Kapan masalah tersebut terjadi?
	Masalah tersebut diketahui mulai dari hari Rabu, 2 Mei 2001 jam 13:00 saat Laura mengecek log  pada jaringan di Gibbon. Namun melalui log yang di cek oleh Laura, terlihat bahwa hal tersebut telah dimulai pada 28 April 2001.

Dimana kejadiannya?
-	Perusahaan Gibbon
-	Jaringan logis dalam dua bangunan berdekatan yang terletak di daerah pusat kota yang sibuk yang diselenggarakan banyak perusahaan teknologi tinggi.

Mengapa bisa terjadi?
	Masalah tersebut bisa terjadi karena mudahnya akses ke jaringan internal melalui melalui 802.11b yang terbuka.

Bagaimana urutan kejadiannya?
-	Pelaku mendapat akses ke jaringan yang tidak dilindungi dan mulai memindai host internal.
-	Pelaku menemukan Solaris mesin gripper02 yang terbuka lebar.
-	Pelaku memasang proses backdoor, mulai memindai host di internet, dan mencari host tambahan untuk menyerang.
-	Perusahaan Gibbon mengklaim bahwa  mereka melihat aktivitas mencurigakan dari alamat IP di jaringan mereka.
-	Laura mengecek log yang ada pada gripper02
-	Ditemukan program lmx.msg yang tampaknya menjadi backdoor yang berjalan pada sistem
	
