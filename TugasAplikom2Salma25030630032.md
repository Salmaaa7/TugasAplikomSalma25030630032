# PENGENALAN PENGGUNAAN SOFTWARE EULER MATH TOOLBOX (EMT)
Nama  : Salma Fitri Bakhitoh 


NIM   : 25030630032 


## PENDAHULUAN 



Perkembangan teknologi komputer memberikan pengaruh besar terhadap
cara manusia mempelajari, mengembangkan, dan menerapkan ilmu
pengetahuan. Dalam bidang matematika, komputer tidak hanya digunakan
untuk melakukan perhitungan aritmatika, tetapi juga membantu
menyelesaikan persoalan yang melibatkan aljabar, kalkulus, matriks,
persamaan, statistika, serta visualisasi objek matematika. Perhitungan
matematika secara manual tetap penting karena melatih pemahaman
konsep, ketelitian, dan kemampuan menyusun penalaran. Namun, pada
persoalan yang memiliki banyak data atau langkah perhitungan yang
panjang, bantuan perangkat lunak dapat membuat proses kerja menjadi
lebih efisien. Hasil komputasi juga dapat digunakan untuk memeriksa
kembali perhitungan manual, selama pengguna memahami metode dan
menafsirkan hasilnya dengan benar. Salah satu perangkat lunak yang
dapat digunakan untuk keperluan tersebut adalah Euler Math Toolbox,
yang sering disingkat EMT. EMT merupakan lingkungan komputasi
matematika yang menggabungkan perhitungan numerik, komputasi simbolik,
pemrograman, dan visualisasi grafik dalam satu aplikasi. Melalui EMT,
pengguna dapat memasukkan perintah, memperoleh hasil perhitungan,
menuliskan penjelasan, serta menyimpan semuanya dalam sebuah Notebook.
Rangkuman ini membahas pengenalan EMT dari dasar, mulai dari
pengertian, fungsi, tampilan, cara menggunakan Notebook, penulisan
perintah, operasi aritmatika, fungsi matematika, variabel, vektor,
matriks, grafik, hingga contoh penerapannya dalam pembelajaran
matematika. Pembahasan disertai contoh perintah agar pengguna tidak
hanya memahami teori, tetapi juga dapat mencoba langsung fitur-fitur
dasar EMT. 


## 1. PENGERTIAN EULER MATH TOOLBOX 



Euler Math Toolbox adalah perangkat lunak komputasi matematika yang
dirancang untuk membantu pengguna melakukan perhitungan numerik dan
simbolik. EMT menyediakan lingkungan kerja yang menggabungkan bahasa
perintah matematika, kemampuan pengolahan matriks, sistem aljabar
komputer, serta fasilitas untuk membuat grafik. Komputasi numerik
adalah proses memperoleh hasil perhitungan dalam bentuk nilai
bilangan, biasanya berupa pendekatan desimal. Contohnya adalah
menghitung nilai akar kuadrat, nilai sinus suatu sudut, atau hasil
operasi bilangan yang rumit. Komputasi simbolik adalah proses mengolah
bentuk matematika secara simbolis. Misalnya, suatu ekspresi dapat
disederhanakan atau suatu fungsi dapat diturunkan tanpa terlebih
dahulu mengganti variabelnya dengan bilangan tertentu. EMT
mengintegrasikan sistem aljabar simbolik Maxima untuk mendukung
pekerjaan semacam ini. EMT juga memiliki bahasa matriks dan fasilitas
pemrograman. Oleh sebab itu, aplikasi ini dapat digunakan untuk
menyelesaikan persoalan yang tidak cukup ditangani dengan kalkulator
biasa. Pengguna dapat membuat perintah berulang, mengolah kumpulan
data, dan menampilkan hubungan matematika dalam bentuk visual. 


## 2. TUJUAN DAN MANFAAT PENGGUNAAN EMT 



Penggunaan EMT dalam pembelajaran matematika memiliki beberapa tujuan.
Pertama, EMT membantu mempercepat perhitungan sehingga waktu dapat
digunakan untuk memahami konsep dan menganalisis hasil. Kedua, EMT
membantu memeriksa kebenaran hasil perhitungan manual. Ketiga, EMT
menyediakan visualisasi yang dapat membantu menjelaskan hubungan
antara persamaan dan bentuk grafiknya. Manfaat lainnya adalah pengguna
dapat mempelajari komputasi secara bertahap. Perintah sederhana dapat
dikembangkan menjadi rangkaian perintah yang lebih kompleks. Dengan
demikian, mahasiswa dapat mengembangkan keterampilan berpikir logis,
menyusun algoritma, memecahkan masalah, dan menggunakan teknologi
secara bertanggung jawab. Meskipun demikian, hasil yang diberikan
perangkat lunak tidak boleh diterima begitu saja. Pengguna perlu
memeriksa apakah perintah yang dimasukkan sudah sesuai, apakah asumsi
matematikanya benar, dan apakah hasilnya masuk akal. Kesalahan
memasukkan tanda kurung, operator, satuan, atau variabel dapat
menghasilkan jawaban yang berbeda. 


## 3. MENGENAL LINGKUNGAN KERJA EMT 



Ketika EMT dijalankan, pengguna akan melihat jendela utama yang
berfungsi sebagai tempat memasukkan perintah dan membaca hasilnya.
Lingkungan kerja EMT berpusat pada Notebook. Selain jendela Notebook,
terdapat jendela grafik yang digunakan untuk menampilkan gambar
matematika dan jendela bantuan yang berisi dokumentasi perintah. Pada
Notebook, perintah yang dimasukkan pengguna biasanya ditampilkan
dengan warna merah dan diawali tanda prompt &gt;. Hasil perhitungan
ditampilkan setelah perintah, sedangkan komentar atau penjelasan
ditampilkan sebagai bagian tersendiri. Tampilan warna membantu
membedakan instruksi yang dijalankan komputer dari penjelasan yang
ditulis oleh pengguna. Jendela grafik digunakan ketika pengguna
menjalankan perintah yang menghasilkan visualisasi. Grafik dapat
ditampilkan pada jendela tersendiri atau dimasukkan ke dalam Notebook.
Jendela bantuan dapat dibuka untuk mempelajari fungsi, operator, dan
topik tertentu. Beberapa tombol penting pada EMT antara lain F1 untuk
membuka bantuan, F5 untuk mengedit komentar pada baris perintah yang
dipilih, F9 untuk membuka editor internal, F10 untuk editor eksternal,
dan F12 untuk pemeriksaan ejaan komentar. Ctrl+S digunakan untuk
menyimpan Notebook, sedangkan Ctrl+O digunakan untuk membuka Notebook.


## 4. MEMAHAMI NOTEBOOK EMT 



Notebook adalah dokumen kerja utama dalam EMT. Notebook dapat memuat
perintah, hasil perhitungan, komentar, fungsi, dan gambar. Dengan
Notebook, proses penyelesaian masalah matematika dapat disusun secara
runtut sehingga langkah kerja lebih mudah dibaca dan diperiksa. Sebuah
baris perintah dimulai dengan tanda &gt;. Pengguna menuliskan ekspresi
atau perintah setelah tanda tersebut, kemudian menekan Enter untuk
menjalankannya. Hasil yang diperoleh akan muncul di bawah perintah.
Perintah dan hasilnya menjadi bagian dari riwayat kerja. Komentar
digunakan untuk memberikan judul, latar belakang, definisi, penjelasan
rumus, interpretasi hasil, dan kesimpulan. Komentar dapat diedit
menggunakan Comment Editor melalui tombol F5 pada baris perintah yang
sesuai atau melalui klik kanan pada komentar. Komentar merupakan
bagian dari Notebook dan terhubung dengan baris perintah. Dalam
komentar EMT, tanda * pada awal baris dapat digunakan sebagai judul,
sedangkan ** digunakan sebagai subjudul. Baris --- dapat digunakan
sebagai pemisah. Baris kosong membantu memisahkan paragraf agar
tulisan lebih mudah dibaca. Komentar dapat memuat rumus LaTeX dengan
awalan latex: jika fitur tersebut tersedia dan dikonfigurasi. 


## 5. MENULISKAN DAN MENJALANKAN PERINTAH 



Perintah merupakan instruksi yang diberikan kepada EMT untuk melakukan
suatu pekerjaan. Perintah dapat berupa operasi aritmatika, pemanggilan
fungsi, pemberian nilai pada variabel, atau perintah pengolahan data.
Penulisan perintah perlu memperhatikan nama fungsi, operator, tanda
kurung, dan urutan operasi. Untuk menjalankan perintah, letakkan
kursor pada baris perintah lalu tekan Enter. EMT akan menghitung
ekspresi dan menampilkan hasilnya. Pengguna dapat mengubah perintah
dan menjalankannya kembali. Perintah yang telah digunakan juga dapat
dipanggil kembali melalui riwayat. Contoh perintah sederhana:


\>2+3


    5

\>10-4


    6

\>6\*7


    42

\>20/5


    4

\>2^5


    32

Hasil dari perintah tersebut secara berurutan adalah 5, 6, 42, 4, dan
32. Simbol + digunakan untuk penjumlahan, - untuk pengurangan, * untuk
perkalian, / untuk pembagian, dan ^ untuk perpangkatan.


## 6. OPERATOR DAN URUTAN OPERASI

Operator adalah simbol yang menyatakan suatu operasi matematika. Dalam
EMT, operator dasar mengikuti aturan matematika yang umum. Perkalian
dan pembagian dikerjakan sebelum penjumlahan dan pengurangan,
sedangkan tanda kurung dapat digunakan untuk mengatur urutan
perhitungan.
Sebagai contoh, ekspresi 2+3*4 menghasilkan 14 karena perkalian
dilakukan terlebih dahulu. Jika yang diinginkan adalah menjumlahkan 2
dan 3 terlebih dahulu, ekspresi harus ditulis (2+3)*4 sehingga
hasilnya menjadi 20.


\>2+3\*4


    14

\>(2+3)\*4


    20

\>18/3+2


    8

\>18/(3+2)


    3.6

Tanda kurung sangat penting untuk menghindari salah penafsiran
terhadap ekspresi yang panjang. Dalam penulisan matematika dengan
komputer, pengguna sebaiknya menambahkan tanda kurung apabila urutan
operasi berpotensi menimbulkan keraguan.


## 7. FUNGSI MATEMATIKA BAWAAN

EMT menyediakan banyak fungsi matematika yang dapat dipanggil langsung
melalui nama fungsinya. Fungsi-fungsi tersebut mencakup akar kuadrat,
logaritma, eksponensial, trigonometri, nilai mutlak, pembulatan, dan
fungsi lainnya.
Fungsi sqrt(x) digunakan untuk menghitung akar kuadrat dari x. Fungsi
log(x) menghitung logaritma natural, sedangkan log10(x) menghitung
logaritma basis 10. Fungsi exp(x) menyatakan fungsi eksponensial
dengan basis bilangan Euler e.


\>sqrt(625)


    25

\>log(E^2)


    2

\>log10(1000)


    3

\>exp(1)


    2.71828182846

\>abs(-15)


    15

\>round(3.746)


    4

\>floor(3.746)


    3

\>ceil(3.146)


    4

Fungsi-fungsi tersebut berguna dalam berbagai topik matematika. Akar
kuadrat digunakan dalam penyelesaian persamaan kuadrat dan geometri.
Logaritma dan eksponensial digunakan dalam pertumbuhan, peluruhan,
serta model matematika. Fungsi nilai mutlak dan pembulatan digunakan
untuk mengolah nilai bilangan.


## 8. FUNGSI TRIGONOMETRI

Trigonometri mempelajari hubungan antara sudut dan panjang sisi
segitiga, serta fungsi yang berkaitan dengan sudut. Fungsi dasar
trigonometri meliputi sinus, cosinus, dan tangen. Dalam EMT, fungsi
tersebut ditulis sebagai sin(x), cos(x), dan tan(x).
Secara umum, masukan fungsi trigonometri EMT menggunakan satuan
radian. Satu putaran penuh sama dengan 2*pi radian, sedangkan setengah
putaran sama dengan pi radian. Untuk mengubah derajat menjadi radian,
digunakan hubungan radian = derajat*pi/180.


\>sin(pi/2)


    1

\>cos(pi)


    -1

\>tan(pi/4)


    1

\>sin(rad(30))


    0.5

\>cos(rad(60))


    0.5

\>tan(rad(45))


    1

Hasil perhitungan trigonometri perlu dikaitkan dengan satuan sudut
yang digunakan. Kesalahan membedakan derajat dan radian merupakan
salah satu kesalahan yang sering terjadi ketika menggunakan perangkat
lunak matematika.


## 9. VARIABEL DAN PEMBERIAN NILAI

Variabel adalah simbol atau nama yang digunakan untuk menyimpan suatu
nilai. Variabel memudahkan pengguna menuliskan perhitungan yang
berulang dan membuat ekspresi menjadi lebih ringkas. Dalam EMT,
pemberian nilai pada variabel dapat dilakukan dengan operator :=.
Setelah suatu nilai diberikan kepada variabel, variabel tersebut dapat
digunakan kembali dalam perhitungan berikutnya. Nama variabel
sebaiknya dibuat sederhana dan menggambarkan nilai yang disimpan.


\>a:=12


    12

\>b:=8


    8

\>a+b


    20

\>a\*b


    96

\>a^2+b^2


    208

Pada contoh tersebut, variabel a diberi nilai 12 dan variabel b
diberi nilai 8. Selanjutnya EMT menggunakan nilai tersebut untuk
melakukan operasi penjumlahan, perkalian, dan perpangkatan.
Variabel juga dapat digunakan dalam model matematika. Misalnya,
luas persegi panjang ditentukan oleh panjang dikalikan lebar.


\>panjang:=10


    10

\>lebar:=6


    6

\>luas:=panjang\*lebar


    60

Dengan menggunakan variabel, perhitungan dapat diperbarui dengan
mengganti nilai panjang atau lebar tanpa menulis ulang seluruh
ekspresi. Hal ini berguna ketika membandingkan beberapa kondisi.


## 10. EKSPRESI MATEMATIKA DAN PENULISANNYA

Ekspresi matematika merupakan gabungan bilangan, variabel, operator,
dan fungsi yang menyatakan suatu hubungan atau proses perhitungan.
Contohnya adalah 3*x+2, x^2-4*x+4, dan sin(x)+cos(x). EMT dapat
mengevaluasi ekspresi numerik ketika variabel telah diberi nilai.
Pengguna perlu memperhatikan perbedaan antara tanda perkalian dan
penulisan variabel. Untuk menghindari kesalahan, perkalian sebaiknya
ditulis secara eksplisit dengan tanda *. Tanda kurung juga digunakan
untuk menunjukkan bagian ekspresi yang harus dihitung terlebih dahulu.


\>x:=3


    3

\>3\*x+2


    11

\>x^2-4\*x+4


    1

\>(x+2)\*(x-2)


    5

Ekspresi yang sama dapat menghasilkan nilai berbeda jika nilai
variabel berubah. Oleh karena itu, pemilihan nama variabel dan
pemberian nilai perlu dilakukan secara teratur.


## 11. VEKTOR

Vektor adalah susunan bilangan yang memiliki arah dan besar dalam
konteks geometri, atau dapat dipandang sebagai daftar elemen dalam
komputasi. Vektor banyak digunakan dalam aljabar linear, geometri,
fisika, statistika, dan pengolahan data.
EMT memiliki bahasa matriks yang mendukung pengolahan vektor dan
matriks. Bentuk penulisan dan operasi dapat dipelajari melalui
dokumentasi Matrix Language pada menu bantuan EMT.
Contoh berikut memperlihatkan operasi vektor dalam bentuk baris.


\>v:=[1,2,3]


    [1,  2,  3]

\>w:=[4,5,6]


    [4,  5,  6]

\>v+w


    [5,  7,  9]

\>v-w


    [-3,  -3,  -3]

\>2\*v


    [2,  4,  6]

Penjumlahan dua vektor dilakukan dengan menjumlahkan elemen yang
bersesuaian. Perkalian vektor dengan skalar dilakukan dengan
mengalikan setiap elemen vektor dengan bilangan tersebut.


## 12. MATRIKS

Matriks adalah susunan bilangan yang disajikan dalam baris dan kolom.
Matriks berukuran m x n memiliki m baris dan n kolom. Matriks
merupakan salah satu konsep penting dalam matematika karena dapat
digunakan untuk menyatakan sistem persamaan linear, transformasi
geometri, data, dan berbagai model komputasi.
Operasi matriks meliputi penjumlahan, pengurangan, perkalian,
transpose, dan pencarian determinan atau invers untuk matriks persegi
yang memenuhi syarat. Operasi tertentu hanya dapat dilakukan jika
ukuran matriks sesuai.


\>A:=[1,2;3,4]


                1             2 
                3             4 

\>B:=[5,6;7,8]


                5             6 
                7             8 

\>A+B


                6             8 
               10            12 

\>A-B


               -4            -4 
               -4            -4 

\>A.B


               19            22 
               43            50 

Pada contoh tersebut, A dan B merupakan matriks berukuran 2 x 2.
Penjumlahan dan pengurangan dilakukan terhadap elemen yang
bersesuaian. Perkalian matriks memiliki aturan tersendiri, yaitu
jumlah kolom matriks pertama harus sama dengan jumlah baris matriks
kedua. Dalam EMT, operator titik dapat digunakan untuk perkalian
matriks.


## 13. PENGENALAN KOMPUTASI SIMBOLIK

Komputasi simbolik adalah pengolahan bentuk matematika secara aljabar,
bukan hanya menghitung nilai desimal. Misalnya, turunan dari x^2 dapat
dinyatakan sebagai 2*x. Hasil ini menunjukkan hubungan umum yang
berlaku untuk variabel x.
EMT terintegrasi dengan Maxima sebagai sistem aljabar komputer.
Perintah simbolik dapat dipanggil melalui antarmuka Maxima EMT. Salah
satu penanda yang digunakan untuk mengirim ekspresi ke Maxima adalah
::. Sintaks perintah Maxima dapat berbeda dari sintaks numerik Euler,
sehingga pengguna perlu memperhatikan dokumentasi.
Contoh berikut merupakan ilustrasi pemanggilan Maxima untuk
menyederhanakan ekspresi dan menghitung turunan.


\>:: ratsimp((x^2-1)/(x-1));

\>:: diff(x^3+2\*x^2-5\*x+1,x);

\>:: integrate(x^2,x);


Hasil simbolik membantu pengguna memahami struktur aljabar. Namun,
penyederhanaan pecahan aljabar perlu memperhatikan domain. Sebagai
contoh, penyederhanaan (x^2-1)/(x-1) menjadi x+1 berlaku untuk x tidak
sama dengan 1, karena bentuk awal tidak terdefinisi pada x=1.


## 14. PENGENALAN GRAFIK DAN VISUALISASI

Grafik merupakan representasi visual dari hubungan antarvariabel.
Dalam matematika, grafik dapat membantu pengguna memahami bentuk
fungsi, titik potong, interval kenaikan dan penurunan, serta perilaku
suatu model. EMT menyediakan fasilitas grafik dua dimensi dan tiga
dimensi.
Grafik dua dimensi biasanya digunakan untuk menggambarkan fungsi
dengan satu variabel bebas, misalnya y=x^2. Grafik tiga dimensi dapat
digunakan untuk memvisualisasikan fungsi dua variabel, misalnya
z=x^2+y^2. Fitur grafik membuat konsep yang abstrak menjadi lebih
mudah diamati.
Untuk mempelajari perintah grafik yang sesuai dengan versi EMT yang
digunakan, pengguna dapat membuka tutorial 2D Graphics dan 3D Graphics
melalui menu Help. Dokumentasi tersebut menyediakan contoh perintah,
pengaturan sumbu, label, warna, dan tampilan.


## 15. PENERAPAN EMT DALAM PEMBELAJARAN MATEMATIKA

EMT dapat digunakan untuk mendukung pembelajaran berbagai cabang
matematika. Dalam kalkulus, EMT membantu mengevaluasi fungsi dan
mendukung perhitungan turunan maupun integral secara simbolik. Dalam
aljabar linear, EMT dapat digunakan untuk mengolah vektor dan matriks.
Dalam trigonometri, EMT membantu menghitung nilai fungsi sudut dan
mempelajari hubungan sudut.
Pada materi fungsi, grafik dapat digunakan untuk mengamati perubahan
nilai keluaran ketika nilai masukan berubah. Pada materi sistem
persamaan linear, matriks dapat digunakan untuk menyusun koefisien dan
mempelajari operasi yang berkaitan. Pada statistika, perangkat
komputasi dapat membantu mengolah data dan menyajikan ringkasan
numerik maupun grafik.
Contoh penerapan sederhana adalah menghitung luas persegi panjang,
mengevaluasi fungsi kuadrat pada suatu nilai, dan menghitung
perbandingan trigonometri. Contoh-contoh sederhana ini dapat
dikembangkan menjadi persoalan yang lebih kompleks setelah pengguna
memahami cara memasukkan perintah dan membaca hasil.


## 16. KEUNGGULAN EMT

Salah satu keunggulan EMT adalah menggabungkan beberapa kemampuan
matematika dalam satu lingkungan kerja. Pengguna dapat melakukan
perhitungan numerik, mengolah matriks, menggunakan komputasi simbolik,
menulis program, dan membuat grafik.
Keunggulan lainnya adalah penggunaan Notebook. Perintah, hasil,
komentar, dan grafik dapat disimpan dalam satu dokumen sehingga proses
penyelesaian masalah dapat didokumentasikan. Notebook juga dapat
diekspor ke format HTML dan digunakan sebagai bahan belajar atau
laporan.
EMT menyediakan dokumentasi, tutorial, dan contoh yang dapat
dipelajari pengguna. Bantuan dapat dibuka langsung dari aplikasi
melalui tombol F1. Hal tersebut memudahkan pengguna mencari informasi
tentang fungsi atau perintah yang belum dipahami.


## 17. KETERBATASAN DAN HAL YANG PERLU DIPERHATIKAN

Meskipun memiliki banyak kemampuan, EMT tetap memerlukan pemahaman
dasar mengenai matematika dan cara menggunakan komputer. Pengguna
pemula mungkin membutuhkan waktu untuk mengenali sintaks, menu, serta
perbedaan antara perintah numerik dan simbolik.
Hasil komputasi juga bergantung pada ketepatan masukan. Kesalahan
tanda operasi, nama variabel, tanda kurung, atau satuan dapat
menyebabkan hasil yang tidak sesuai. Selain itu, hasil numerik dapat
berupa pendekatan desimal sehingga tidak selalu sama dengan bentuk
eksak.
Oleh karena itu, EMT sebaiknya digunakan sebagai alat bantu
pembelajaran dan bukan sebagai pengganti penalaran matematika.
Pengguna tetap harus memahami konsep, memeriksa hasil, dan mampu
menjelaskan alasan matematis di balik setiap langkah penyelesaian.


## 18. LANGKAH KERJA YANG BAIK SAAT MENGGUNAKAN EMT

Agar pekerjaan menggunakan EMT tersusun dengan baik, pengguna
sebaiknya memulai dengan memahami tujuan perhitungan. Setelah itu,
tuliskan variabel dan data yang diketahui, tentukan operasi atau
fungsi yang diperlukan, kemudian masukkan perintah secara bertahap.
Setiap perintah perlu diperiksa sebelum dijalankan. Jika hasil tidak
sesuai, periksa kembali tanda operasi, penulisan fungsi, tanda kurung,
dan nilai variabel. Pengguna juga sebaiknya memberikan komentar yang
menjelaskan tujuan setiap bagian agar Notebook mudah dipahami ketika
dibuka kembali.
Simpan Notebook secara berkala menggunakan Ctrl+S. Gunakan nama file
yang jelas dan simpan pada folder yang mudah ditemukan. Sebelum
mengumpulkan tugas, periksa kembali kelengkapan identitas, judul,
penjelasan, perintah, hasil, serta kesimpulan.


## 19. CONTOH LATIHAN DAN PEMBAHASAN

Latihan 1. Operasi aritmatika
Hitunglah hasil dari 125+375, 1500-485, 24*15, 144/12, dan 2^10.
Perintah berikut dapat digunakan untuk memperoleh hasilnya.


\>125+375


    500

\>1500-485


    1015

\>24\*15


    360

\>144/12


    12

\>2^10


    1024

Latihan 2. Fungsi matematika
Hitung akar kuadrat dari 625, logaritma basis 10 dari 1000,
serta nilai sinus 30 derajat.


\>sqrt(625)


    25

\>log10(1000)


    3

\>sin(rad(30))


    0.5

Latihan 3. Penggunaan variabel
Diketahui sebuah persegi panjang memiliki panjang 15 satuan dan
lebar 8 satuan. Tentukan luas dan kelilingnya.


\>p:=15


    15

\>l:=8


    8

\>luas:=p\*l


    120

\>keliling:=2\*(p+l)


    46

Luas persegi panjang diperoleh dari hasil perkalian panjang dan
lebar, sedangkan keliling diperoleh dari dua kali jumlah panjang
dan lebar. Dengan menggunakan variabel, perhitungan menjadi
lebih mudah diubah apabila ukuran bangun berubah.
Latihan 4. Ekspresi aljabar
Misalkan f(x)=x^2+3x-4. Hitung nilai fungsi untuk x=2.


\>x:=2


    2

\>f:=x^2+3\*x-4


    6

Latihan 5. Operasi matriks
Diberikan dua matriks A dan B. Tentukan jumlah kedua matriks.


\>A:=[1,2;3,4]


                1             2 
                3             4 

\>B:=[2,1;0,3]


                2             1 
                0             3 

\>A+B


                3             3 
                3             7 

Latihan tersebut menunjukkan bahwa EMT dapat membantu melakukan
operasi berulang secara cepat. Pengguna tetap perlu memahami alasan
matematis dan aturan operasi yang digunakan.


## 20. KESIMPULAN

Euler Math Toolbox merupakan perangkat lunak komputasi matematika yang
dapat digunakan untuk membantu proses perhitungan, pengolahan
simbolik, pemrograman, dan visualisasi. EMT menyediakan lingkungan
Notebook yang memungkinkan pengguna menggabungkan perintah, keluaran,
komentar, dan grafik dalam satu dokumen.
Melalui pengenalan EMT, pengguna dapat mempelajari cara memasukkan
perintah, menggunakan operator aritmatika, memanggil fungsi
matematika, menyimpan nilai dalam variabel, serta melakukan operasi
vektor dan matriks. EMT juga menyediakan fasilitas komputasi simbolik
melalui Maxima dan fitur grafik untuk memvisualisasikan hubungan
matematika.
Penggunaan EMT dapat meningkatkan efisiensi dan membantu pemahaman
konsep matematika apabila dilakukan dengan benar. Namun, pengguna
tetap harus memiliki dasar teori, teliti dalam memasukkan perintah,
dan kritis dalam memeriksa hasil. Dengan demikian, EMT dapat menjadi
salah satu sarana pendukung yang bermanfaat dalam kegiatan perkuliahan
dan penyelesaian masalah matematika.


## 21. PERBEDAAN KOMPUTASI NUMERIK DAN SIMBOLIK

Dalam penggunaan perangkat lunak matematika, komputasi numerik dan
komputasi simbolik merupakan dua pendekatan yang saling melengkapi.
Komputasi numerik berfokus pada nilai bilangan. Jika suatu ekspresi
memiliki variabel yang sudah diberi nilai, EMT dapat menghitung
hasilnya dalam bentuk bilangan. Pendekatan ini sesuai untuk memperoleh
nilai pendekatan, membuat simulasi, dan mengolah data.
Sebaliknya, komputasi simbolik berfokus pada bentuk aljabar. Variabel
tetap dipertahankan sebagai simbol sehingga hasilnya dapat menyatakan
hubungan yang berlaku secara umum. Misalnya, turunan suatu polinomial
dapat dinyatakan sebagai polinomial baru. Hasil simbolik sering lebih
informatif ketika tujuan pekerjaan adalah memahami struktur atau sifat
suatu fungsi.
Kedua pendekatan tersebut memiliki kegunaan masing-masing. Perhitungan
numerik dapat digunakan untuk mengevaluasi hasil pada titik tertentu,
sedangkan perhitungan simbolik dapat digunakan untuk memperoleh bentuk
umum. Dalam pembelajaran, membandingkan kedua hasil dapat membantu
mahasiswa memahami hubungan antara rumus dan nilai yang dihasilkan.


## 22. BILANGAN REAL, KOMPLEKS, DAN KETELITIAN

Dalam komputasi, bilangan dapat direpresentasikan dengan berbagai
cara. Bilangan real yang dimasukkan ke komputer umumnya disimpan
menggunakan representasi floating-point. Representasi ini memiliki
batas ketelitian sehingga beberapa bilangan desimal tidak dapat
disimpan secara tepat dalam bentuk biner.
Akibatnya, hasil perhitungan tertentu dapat menampilkan banyak angka
di belakang koma atau selisih yang sangat kecil dari nilai matematis
yang diharapkan. Hal ini bukan selalu berarti rumusnya salah,
melainkan dapat berkaitan dengan keterbatasan representasi numerik.
Pengguna perlu memahami perbedaan antara nilai eksak dan nilai
pendekatan.
EMT juga mendukung bilangan kompleks. Bilangan kompleks memiliki
bentuk a+bi, dengan a sebagai bagian real, b sebagai bagian imajiner,
dan i sebagai satuan imajiner yang memenuhi i^2=-1. Bilangan kompleks
digunakan dalam aljabar, analisis, persamaan diferensial, dan bidang
teknik.


## 23. PENGGUNAAN FUNGSI DALAM PERHITUNGAN

Fungsi matematika merupakan aturan yang memasangkan setiap masukan
pada domain dengan suatu keluaran. Dalam komputasi, fungsi membantu
menyatakan proses yang dapat digunakan berulang kali. Fungsi bawaan
EMT dapat dipanggil dengan menuliskan nama fungsi dan argumennya di
dalam tanda kurung.
Sebagai contoh, sqrt(49) menghitung akar kuadrat dari 49. Fungsi
abs(-8) menghasilkan nilai mutlak dari -8. Fungsi sin, cos, dan tan
digunakan untuk perhitungan trigonometri. Fungsi log dan exp digunakan
dalam persoalan logaritma dan eksponensial.
Pengguna harus mengetahui domain setiap fungsi. Akar kuadrat bilangan
real tidak menghasilkan nilai real untuk masukan negatif. Logaritma
real hanya terdefinisi untuk masukan positif. Fungsi trigonometri juga
memiliki titik-titik tertentu ketika nilainya tidak terdefinisi,
misalnya tangen pada sudut pi/2 ditambah kelipatan pi.


\>sqrt(49)


    7

\>abs(-8)


    8

\>log(E)


    1

\>exp(0)


    1

\>sin(pi/6)


    0.5

\>cos(pi/3)


    0.5

Contoh tersebut memperlihatkan bahwa fungsi bawaan dapat digunakan
secara langsung. Untuk memperoleh hasil yang benar, pengguna perlu
memasukkan argumen yang berada pada domain fungsi dan memperhatikan
satuan sudut yang digunakan.


## 24. PENGENALAN PERSAMAAN DAN SISTEM PERSAMAAN

Persamaan adalah pernyataan matematika yang menyatakan bahwa dua
bentuk memiliki nilai yang sama. Menyelesaikan persamaan berarti
menentukan nilai variabel yang membuat persamaan tersebut benar.
Persamaan linear satu variabel, persamaan kuadrat, dan sistem
persamaan linear merupakan contoh materi yang sering dipelajari.
EMT dapat membantu mengevaluasi ekspresi dan, melalui integrasi dengan
Maxima, melakukan penyelesaian simbolik. Untuk penggunaan perintah
penyelesaian yang lebih lengkap, pengguna perlu melihat dokumentasi
Maxima yang terhubung pada EMT. Perintah simbolik menggunakan sintaks
Maxima sehingga tidak selalu sama dengan perintah numerik Euler.
Dalam menyelesaikan persamaan secara manual, langkah yang dilakukan
biasanya meliputi menyederhanakan kedua ruas, mengumpulkan suku
sejenis, memindahkan konstanta, dan menentukan nilai variabel.
Perangkat lunak dapat membantu memeriksa kandidat solusi, tetapi
pemeriksaan kembali ke persamaan awal tetap diperlukan.


## 25. PENGENALAN KALKULUS DENGAN EMT

Kalkulus merupakan cabang matematika yang mempelajari perubahan dan
akumulasi. Dua konsep utama kalkulus adalah turunan dan integral.
Turunan berkaitan dengan laju perubahan sesaat atau kemiringan garis
singgung, sedangkan integral berkaitan dengan akumulasi dan luas
daerah dalam kondisi tertentu.
Komputasi simbolik dapat membantu memperoleh turunan dan integral
suatu fungsi. Sebagai ilustrasi, turunan fungsi f(x)=x^3 adalah 3x^2.
Integral tak tentu dari x^2 adalah x^3/3 ditambah konstanta. Hasil ini
dapat diperiksa menggunakan aturan dasar kalkulus.
Dalam EMT, komputasi simbolik dapat dilakukan melalui Maxima. Contoh
perintah diff digunakan untuk turunan dan integrate untuk integral.
Perhatikan bahwa argumen perintah perlu ditulis sesuai aturan Maxima.


\>:: diff(x^4+3\*x^2-2\*x,x);

\>:: integrate(3\*x^2+2,x);


Turunan dan integral yang dihasilkan perangkat lunak perlu ditafsirkan
kembali. Turunan bukan sekadar hasil manipulasi simbol, melainkan
menyatakan laju perubahan fungsi. Integral tak tentu harus memuat
konstanta integrasi, sedangkan integral tentu menghasilkan nilai
setelah batas integrasi diberikan.


## 26. GRAFIK FUNGSI DAN INTERPRETASINYA

Grafik fungsi merupakan alat untuk melihat perilaku suatu hubungan
matematika. Melalui grafik, pengguna dapat memperkirakan titik potong
dengan sumbu, nilai maksimum dan minimum lokal, interval kenaikan dan
penurunan, serta bentuk umum kurva.
Sebagai contoh, fungsi linear memiliki grafik berupa garis lurus.
Gradien garis menunjukkan perubahan nilai y ketika x bertambah satu
satuan. Fungsi kuadrat umumnya memiliki grafik berbentuk parabola.
Koefisien x^2 menentukan arah buka parabola, sedangkan titik puncak
menunjukkan nilai ekstrem.
Untuk membuat grafik di EMT, pengguna dapat mempelajari perintah pada
tutorial 2D Graphics dan 3D Graphics melalui menu Help. Tutorial
tersebut memperkenalkan cara menentukan fungsi, rentang sumbu, label,
dan tampilan. Perintah grafik yang tepat sebaiknya diambil dari contoh
bawaan versi EMT yang digunakan agar sesuai dengan sintaks dan paket
yang terpasang.
Grafik harus dibaca dengan memperhatikan skala sumbu. Grafik yang
tampak curam dapat dipengaruhi oleh perbandingan skala horizontal dan
vertikal. Oleh karena itu, interpretasi grafik perlu didasarkan pada
nilai dan konteks matematika, bukan hanya penampilan visual.


## 27. GRAFIK TIGA DIMENSI

Grafik tiga dimensi digunakan untuk menggambarkan fungsi yang
melibatkan dua variabel bebas, misalnya z=f(x,y). Grafik tersebut
dapat membentuk permukaan yang memiliki ketinggian berbeda pada setiap
pasangan nilai x dan y.
Salah satu contoh fungsi dua variabel adalah z=x^2+y^2. Permukaan
fungsi tersebut berbentuk seperti mangkuk yang terbuka ke atas. Contoh
lain adalah z=x*y, yang membentuk permukaan pelana. Bentuk visual
membantu pengguna membayangkan hubungan antarvariabel yang sulit
digambarkan hanya dengan persamaan.
EMT memiliki fasilitas grafik tiga dimensi, termasuk permukaan, garis
kontur, dan visualisasi objek. Pengguna dapat mempelajari pengaturan
sudut pandang, rentang variabel, serta tampilan melalui tutorial 3D
Graphics. Pemilihan rentang yang sesuai penting agar bentuk permukaan
dapat diamati dengan jelas.


## 28. DOKUMENTASI DAN FASILITAS BANTUAN

Dokumentasi merupakan sumber penting ketika mempelajari perangkat
lunak. EMT menyediakan jendela bantuan yang dapat dibuka dengan
menekan F1. Bantuan dapat digunakan untuk mencari topik, operator,
fungsi, maupun perintah yang belum dipahami.
Jika suatu fungsi sedang digunakan, bantuan kontekstual dapat
menampilkan penjelasan yang berkaitan dengan fungsi tersebut. Pengguna
juga dapat membuka tutorial dan contoh yang disertakan dalam instalasi
EMT. Tutorial memberikan urutan pembelajaran, sedangkan referensi
memberikan keterangan lebih rinci tentang fungsi dan sintaks.
Kebiasaan membaca dokumentasi membantu pengguna menghindari
ketergantungan pada tebakan. Ketika suatu perintah tidak berjalan,
periksa nama perintah, jumlah argumen, tipe data, dan contoh
penggunaan yang disediakan. Dokumentasi resmi juga dapat menjadi
rujukan ketika menulis laporan atau rangkuman.


## 29. MENYIMPAN, MEMBUKA, DAN MENGELOLA NOTEBOOK

Notebook perlu disimpan agar pekerjaan tidak hilang ketika aplikasi
ditutup. Perintah penyimpanan dapat dilakukan melalui menu File atau
tombol Ctrl+S. Untuk menyimpan dengan nama atau lokasi baru, gunakan
pilihan Save As yang tersedia pada menu.
Notebook EMT menggunakan format berkas dengan ekstensi .en. Berkas
tersebut menyimpan susunan perintah dan komentar. Ketika Notebook
dibuka kembali, pengguna dapat melanjutkan pekerjaan atau menjalankan
ulang perintah yang ada.
EMT juga menyediakan fasilitas ekspor Notebook ke HTML. Format HTML
dapat digunakan untuk melihat dokumen melalui peramban dan memudahkan
pembagian hasil kerja. Pada proses ekspor, pengguna perlu memeriksa
kembali tampilan komentar, rumus, dan gambar agar dokumen terbaca
dengan baik.
Pengelolaan file yang baik dapat dilakukan dengan membuat folder
khusus untuk setiap mata kuliah atau pertemuan. Nama file sebaiknya
memuat nomor tugas dan topik, misalnya Tugas_2_Pengenalan_EMT.en.
Salinan cadangan juga disarankan agar pekerjaan tetap aman.


## 30. KESALAHAN UMUM DAN CARA MENGATASINYA

Kesalahan pertama yang sering terjadi adalah salah menulis nama
fungsi. Nama fungsi harus sesuai dengan yang dikenal oleh EMT.
Kesalahan kedua adalah kurang atau lebih menuliskan tanda kurung.
Kesalahan ketiga adalah menggunakan operator yang tidak sesuai dengan
tujuan perhitungan.
Kesalahan lain berkaitan dengan nilai variabel. Jika variabel belum
diberi nilai atau nilainya tertimpa oleh perintah lain, hasil
perhitungan dapat berbeda dari yang diharapkan. Untuk menghindarinya,
gunakan nama variabel yang jelas dan periksa kembali urutan perintah.
Ketika terjadi kesalahan, baca pesan yang diberikan EMT. Pesan
kesalahan dapat memberikan petunjuk tentang bagian perintah yang
bermasalah. Periksa sintaks secara bertahap, mulai dari tanda kurung,
operator, nama fungsi, hingga nilai masukan. Hindari mengubah banyak
bagian sekaligus karena akan menyulitkan pencarian sumber kesalahan.


## 31. ETIKA DAN TANGGUNG JAWAB DALAM KOMPUTASI

Penggunaan perangkat lunak dalam kegiatan akademik perlu disertai
tanggung jawab. Mahasiswa sebaiknya memahami proses yang dilakukan,
bukan hanya menyalin hasil akhir. Setiap perintah yang digunakan perlu
dapat dijelaskan secara matematis.
Jika mengambil penjelasan, gambar, atau contoh dari dokumentasi,
cantumkan sumber yang digunakan. Jangan menyatakan hasil komputasi
sebagai hasil analisis pribadi apabila prosesnya tidak dipahami.
Periksa kembali hasil sebelum digunakan dalam laporan atau tugas.
Sikap kritis juga diperlukan ketika hasil perangkat lunak berbeda dari
perhitungan manual. Perbedaan tersebut perlu ditelusuri, misalnya
karena kesalahan input, pembulatan numerik, domain fungsi, atau
perbedaan asumsi. Dengan demikian, teknologi digunakan untuk
memperkuat pembelajaran, bukan menggantikan proses berpikir.


## 32. RANGKUMAN POKOK MATERI

Berdasarkan pembahasan sebelumnya, EMT merupakan lingkungan komputasi
matematika yang menyediakan kemampuan numerik, simbolik, matriks,
pemrograman, dan visualisasi. Antarmuka utamanya adalah Notebook yang
memuat perintah, hasil, komentar, dan gambar.
Perintah EMT dimasukkan pada baris yang diawali prompt &gt;. Komentar
digunakan untuk menuliskan judul dan penjelasan, serta dapat diedit
melalui Comment Editor. Operator aritmatika dan fungsi bawaan membantu
melakukan perhitungan. Variabel digunakan untuk menyimpan nilai,
sedangkan vektor dan matriks digunakan untuk mengolah data berbentuk
susunan.
Fasilitas simbolik melalui Maxima mendukung manipulasi aljabar,
turunan, dan integral. Fasilitas grafik membantu menampilkan hubungan
matematika dalam dua maupun tiga dimensi. Dokumentasi dan tutorial
menjadi sumber belajar ketika pengguna ingin memperdalam fitur
tertentu.


## DAFTAR PUSTAKA DAN SUMBER BELAJAR

Euler Math Toolbox. Documentation.
  <a href="https://eumat.sourceforge.net/documentation.html">https://eumat.sourceforge.net/documentation.html</a>
Euler Math Toolbox. Reference: Overview.
  <a href="https://eumat.sourceforge.net/reference/overview.html">https://eumat.sourceforge.net/reference/overview.html</a>
Euler Math Toolbox. Introduction: The Interface.
  <a href="https://eumat.sourceforge.net/documentation/introduction.html">https://eumat.sourceforge.net/documentation/introduction.html</a>
Euler Math Toolbox. Tutorial: The Syntax of Euler.
  <a href="https://eumat.sourceforge.net/Programs/00%20-%20The%20Syntax%20of%20Euler.html">https://eumat.sourceforge.net/Programs/00%20-%20The%20Syntax%20of%20Euler.html</a>


