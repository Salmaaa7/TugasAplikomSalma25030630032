# EMT4Statistika_Terjemahan.en
Nama: Salma Fitri Bakhitoh


NIM: 25030630032


# EMT untuk Statistika

Dalam notebook ini, kami mendemonstrasikan grafik statistika utama,
uji hipotesis, dan distribusi di dalam Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukan
pengantar ilmu statistika, sehingga Anda mungkin memerlukan latar
belakang dasar untuk memahami detailnya.


Misalkan terdapat hasil pengukuran berikut. Kita ingin menghitung
nilai rata-rata (mean) dan simpangan baku (standard deviation)
terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat memplot diagram kotak-garis (box-and-whiskers plot) untuk
data tersebut. Pada kasus kita ini tidak terdapat pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/EMT4Statistika_Terjemahan.en-001.png](images/EMT4Statistika_Terjemahan.en-001.png)

Kita menghitung peluang bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan nilai pengukuran berasal dari distribusi normal.


Semua fungsi distribusi di dalam Euler diakhiri dengan ...dis dan
menghitung fungsi distribusi probabilitas kumulatif (CDF).


\text{normaldis}(x,m,d) = \int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}
e^{-\frac{1}{2}\left(\frac{t-m}{d}\right)^2}\,dt


Kita mencetak hasilnya dalam persen (%) dengan ketelitian 2 angka di
belakang koma menggunakan fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria dalam rentang
ukuran tinggi badan tertentu sebagai berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/EMT4Statistika_Terjemahan.en-002.png](images/EMT4Statistika_Terjemahan.en-002.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel. 


Tabel adalah metode untuk menyimpan data statistika. Tabel kita harus
berisi tiga kolom: Batas Bawah rentang, Batas Atas rentang, dan jumlah
pria dalam rentang tersebut. 


Tabel dapat dicetak dengan tajuk (header). Kita menggunakan vektor
string untuk mengatur tajuknya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari ukuran
tersebut, kita perlu menghitung titik tengah rentang. Kita dapat
menggunakan dua kolom pertama tabel kita untuk ini.


\>(T[,1]+T[,2])/2 // titik tengah setiap selang


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun, lebih mudah melipat rentang tersebut menggunakan fungsi fold
dengan vektor [1/2, 1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel
dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan kurva distribusi normal ke dalam diagram batang di
atas. Rumus distribusi normal dengan rata-rata m dan simpangan baku d
adalah


 $y = \frac{1}{d\sqrt{2\pi}} e^{\frac{-(x-m)^2}{2d^2}}$.   

Karena nilainya berada di antara 0 dan 1, untuk memplotnya di atas
diagram batang, nilainya harus dikalikan dengan lebar kelas ($4$)
dikali jumlah total data (sum(v)).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/EMT4Statistika_Terjemahan.en-003.png](images/EMT4Statistika_Terjemahan.en-003.png)

# Tabel

Di dalam direktori notebook ini Anda akan menemukan file berisi tabel
(table.dat). Data tersebut merepresentasikan hasil sebuah survei
(diambil dari buku daring Jerman "EinfÃ¼hrung in die Statistik mit R"
karya A. Handl). 


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel berisi 7 kolom angka atau token (string). Pertama, kita
menggunakan terjemahan token kita sendiri dengan fungsi strtokens()
yang memecah string menjadi vektor token.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Argumen tok2, tok4, dst. adalah terjemahan untuk masing-masing kolom
tabel dan harus diberikan dengan tanda :=. Tanda titik "."
merepresentasikan nilai yang tidak tersedia (Not Available / NAN).


Jika kita tidak ingin menentukan token secara manual sebelumnya, kita
cukup menentukan kolom mana saja yang berisi token menggunakan
ctok=[2,4,5,7].


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak tabel, kita perlu menentukan himpunan token yang sama.
Kita cetak sepuluh baris pertama saja.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Tanda titik "." merepresentasikan nilai yang tidak tersedia (Not Available).


Jika kita tidak ingin menentukan token untuk terjemahan terlebih
dahulu, kita cukup menentukan kolom mana saja yang berisi token dan bukan
angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan himpunan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel berisi entri dari file dengan token yang telah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (tidak tersedia), dan diubah menjadi NAN (not a number) di
dalam tabel. Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Untuk kemudahan, Anda dapat menyimpan keluaran readtable() ke dalam sebuah daftar (list).


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama dan token yang dibaca dari file, kita dapat mencetak tabel tersebut. Kita bisa
menentukan ctok, tok, dsb. secara manual atau langsung menggunakan list Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai kolom-kolom tabel sambil melewati baris mana pun yang mengandung nilai NAN
(tanda "." pada file), beserta indeks baris yang memuat nilai valid tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakannya untuk mengekstrak kolom dari tabel menjadi tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, pada kasus ini kita perlu mengambil matriks tabel itu sendiri dari dalam list Table.


\>MT=Table[1];


Kita juga dapat menggunakannya untuk menentukan nilai rata-rata suatu kolom atau nilai statistika
lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen unik dalam sebuah vektor beserta jumlah kemunculannya. Kita menerapkannya
pada nilai "m" dan "f" di kolom kedua tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya dalam bentuk tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selectrows() mengembalikan tabel baru dengan nilai pada satu kolom yang dipilih dari
vektor indeks. Pertama kita mencari indeks dua nilai yang diinginkan di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris tabel yang memiliki salah satu nilai dalam v pada kolom ke-5.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita mencetak tabel dengan nilai kolom ke-5 yang sudah diekstrak dan diurutkan.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom pada tabel. Jadi kita mengekstrak kolom ke-2 dan
ke-4 lalu mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat membuat tabulasi silang antara jumlah kemunculan dua kolom pada tabel.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca kembali tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan menghapus file tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, tersedia metode yang sangat mudah untuk memplot distribusi dari data eksperimen.


\>p=normal(1,1000); // 1000 sampel acak berdistribusi normal

\>plot2d(p,distribution=20,style="\\/"); // plot sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // tambahkan kurva distribusi normal baku


![images/EMT4Statistika_Terjemahan.en-004.png](images/EMT4Statistika_Terjemahan.en-004.png)

Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal (distribusi
sebenarnya). Jalankan ulang ketiga perintah di atas untuk melihat hasil pengambilan sampel lainnya.


Berikut adalah perbandingan 10 simulasi dari 1000 nilai berdistribusi normal menggunakan diagram kotak-garis
(boxplot). Plot ini menampilkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan (outlier).


\>p=normal(10,1000); boxplot(p):


![images/EMT4Statistika_Terjemahan.en-005.png](images/EMT4Statistika_Terjemahan.en-005.png)

Untuk membangkitkan bilangan bulat acak, Euler menyediakan fungsi intrandom. Mari kita simulasikan pelemparan dadu dan memplot
distribusinya.


Kita menggunakan fungsi getmultiplicities(v,x) yang menghitung seberapa sering elemen-elemen v muncul di dalam
x. Kemudian hasilnya diplot menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/EMT4Statistika_Terjemahan.en-006.png](images/EMT4Statistika_Terjemahan.en-006.png)

Sementara intrandom(n,m,k) menghasilkan bilangan bulat berdistribusi seragam dari 1 sampai k, kita juga dapat
menggunakan distribusi bilangan bulat lainnya dengan fungsi randpint().


Pada contoh berikut, peluang kemunculan angka 1, 2, dan 3 berturut-turut adalah 0.4, 0.1, dan 0.5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat membangkitkan nilai acak dari berbagai distribusi lainnya. Silakan lihat dokumentasi referensi.


Sebagai contoh, kita mencoba distribusi eksponensial. Variabel acak kontinu X dikatakan memiliki
distribusi eksponensial jika fungsi kepadatan peluangnya (PDF) diberikan oleh




dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/EMT4Statistika_Terjemahan.en-007.png](images/EMT4Statistika_Terjemahan.en-007.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi kumulatif dan fungsi inversnya.


\>plot2d("normaldis",-4,4): 


![images/EMT4Statistika_Terjemahan.en-008.png](images/EMT4Statistika_Terjemahan.en-008.png)

Berikut adalah salah satu cara untuk memplot sebuah kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/EMT4Statistika_Terjemahan.en-009.png](images/EMT4Statistika_Terjemahan.en-009.png)



Peluang suatu nilai berada di dalam area hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini juga dapat dihitung secara numerik menggunakan integral berikut.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang memiliki rata-rata dan simpangan baku
yang sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah fungsi kepadatan peluang dari distribusi chi-kuadrat. Seperti biasa, Euler memetakan
vektor ke fungsi ini secara otomatis. Dengan demikian kita mendapatkan plot semua distribusi chi-kuadrat dengan derajat kebebasan 5
hingga 50 secara mudah melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/EMT4Statistika_Terjemahan.en-010.png](images/EMT4Statistika_Terjemahan.en-010.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis() dengan sebuah
integral.


Penamaannya diupayakan konsisten. Contohnya,


* 
distribusi chi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
fungsi kepadatan peluangnya adalah qchidis().


Komplemen dari distribusi kumulatif (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat menggunakan metode berikut.


Pertama kita tetapkan fungsi distribusi kumulatifnya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah dengan peluang wd[i+1]-wd[i], kita membangkitkan nilai acak i.


Ini hampir menyerupai distribusi seragam. Mari kita definisikan generator bilangan acak untuk distribusi ini. Fungsi
find(v,x) mencari nilai x di dalam vektor v dan juga bekerja untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan pada distribusi ini sangat halus sehingga baru terlihat jelas dengan iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/EMT4Statistika_Terjemahan.en-011.png](images/EMT4Statistika_Terjemahan.en-011.png)

Berikut adalah fungsi sederhana untuk memeriksa keseragaman distribusi nilai 1...K pada v. Kita
menerima hasilnya jika untuk semua frekuensi berlaku


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Terbukti fungsi tersebut menolak hipotesis distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan menerima generator bilangan acak bawaan Euler.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada bindis() (atau binomialsum()), yang mengembalikan
peluang terjadinya i atau kurang keberhasilan dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers digunakan untuk menghitung selang kepercayaan Clopper-Pearson bagi
parameter p. Tingkat kepercayaan default-nya adalah alpha.


Makna dari selang ini adalah jika p berada di luar selang tersebut, maka hasil pengamatan 410
dalam 1000 percobaan tergolong kejadian langka.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung untuk mendapatkan hasil di atas. Namun untuk n yang besar, penjumlahan
langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Sebagai tambahan, invbindis() menghitung invers dari fungsi distribusi kumulatif binomial.


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan kartu Bridge, kita mengasumsikan terdapat 5 kartu tersisa (dari 52 kartu) di dua tangan pemain (26 kartu). Mari kita hitung
peluang distribusi kartu yang lebih buruk daripada 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Tersedia juga simulasi untuk distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Visualisasi Data (Plotting Data)

Untuk memplot data, kita mencoba data hasil pemilu Jerman sejak 1990 yang diukur berdasarkan jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama-nama partai, kita menggunakan vektor string.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya secara rapi.


Pertama kita ekstrak kolom yang diperlukan. Kolom 3 hingga 7 adalah kursi masing-masing partai, dan kolom
2 adalah jumlah total kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistiknya dalam bentuk tabel. Kita menggunakan nama partai sebagai tajuk kolom, dan tahun
sebagai tajuk baris. Lebar default kolom adalah wc=10, namun kita memilih tampilan yang lebih rapat.
Kolom akan diperlebar menyesuaikan label kolom jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dua partai besar,
yang menunjukkan bahwa partai-partai kecil memperoleh peningkatan kursi di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Tersedia juga plot statistika sederhana statplot(). Kita menggunakannya untuk menampilkan garis dan titik secara bersamaan.
Alternatifnya adalah memanggil plot2d dua kali dengan opsi &gt;add.


\>statplot(YT,BT1,"b"):


![images/EMT4Statistika_Terjemahan.en-012.png](images/EMT4Statistika_Terjemahan.en-012.png)

Mendefinisikan warna khusus untuk masing-masing partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu 2009 dan perubahannya ke dalam satu gambar menggunakan fungsi figure.
Kita dapat menambahkan vektor kolom pada masing-masing plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-013.png](images/EMT4Statistika_Terjemahan.en-013.png)

Plot data (dataplot) menggabungkan beberapa baris data statistika dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/EMT4Statistika_Terjemahan.en-014.png](images/EMT4Statistika_Terjemahan.en-014.png)

Diagram batang 3D (columnsplot3d) menampilkan baris data statistika dalam bentuk balok. Kita memberikan label untuk
baris dan kolomnya. Parameter angle adalah sudut pandang grafik.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30Â°,ccols=CP):


    Variable Â not found!
    Error in degree
    Error in:
    columnsplot3d(BT,scols=P,srows=YT,   angle=30Â°,ccols=CP): ...
                                                   ^

Representasi lainnya adalah diagram mosaik (mosaicplot). Perhatikan bahwa kolom-kolom plot merepresentasikan
kolom matriks pada kasus ini. Karena panjangnya label CDU/CSU, kita menggunakan ukuran jendela
yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/EMT4Statistika_Terjemahan.en-015.png](images/EMT4Statistika_Terjemahan.en-015.png)

Kita juga dapat membuat diagram lingkaran (pie chart). Karena partai hitam dan kuning membentuk koalisi, kita urutkan ulang elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/EMT4Statistika_Terjemahan.en-016.png](images/EMT4Statistika_Terjemahan.en-016.png)

Berikut adalah jenis grafik lainnya (diagram bintang/radar).


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/EMT4Statistika_Terjemahan.en-017.png](images/EMT4Statistika_Terjemahan.en-017.png)

Beberapa variasi grafik dalam plot2d sangat baik untuk statistika. Berikut adalah diagram impuls dari data acak yang berdistribusi
seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/EMT4Statistika_Terjemahan.en-018.png](images/EMT4Statistika_Terjemahan.en-018.png)

Namun untuk data yang berdistribusi eksponensial, kita memerlukan plot impuls logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/EMT4Statistika_Terjemahan.en-019.png](images/EMT4Statistika_Terjemahan.en-019.png)

Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan vektor nilai. Selain itu,
labelnya dapat diatur sesuai keinginan seperti yang telah didemonstrasikan sebelumnya.


Berikut adalah penerapan lain untuk menghitung frekuensi huruf dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/EMT4Statistika_Terjemahan.en-020.png](images/EMT4Statistika_Terjemahan.en-020.png)

Sumbu koordinat juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Distribusi Binomial","dengan p=0.4"]):


![images/EMT4Statistika_Terjemahan.en-021.png](images/EMT4Statistika_Terjemahan.en-021.png)

Berikut adalah cara untuk memplot frekuensi kemunculan angka dalam sebuah vektor.


Kita membuat vektor bilangan bulat acak dari 1 sampai 10.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka-angka unik di dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensinya dalam diagram batang (columnsplot).


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/EMT4Statistika_Terjemahan.en-022.png](images/EMT4Statistika_Terjemahan.en-022.png)

Kita ingin mendemonstrasikan fungsi untuk distribusi empiris dari sekumpulan nilai.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang sudah terurut, sehingga kita harus mengurutkan x terlebih dahulu sebelum
menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan batang kerapatan ke dalam satu gambar. Alih-alih diagram batang biasa,
kali ini kita menggunakan plot bergerigi (sawtooth) untuk histogramnya.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-023.png](images/EMT4Statistika_Terjemahan.en-023.png)

Diagram pencar (scatter plot) mudah dibuat di Euler menggunakan plot titik biasa. Grafik
berikut menunjukkan bahwa X dan X+Y berkorelasi positif secara
jelas.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/EMT4Statistika_Terjemahan.en-024.png](images/EMT4Statistika_Terjemahan.en-024.png)

Sering kali kita ingin membandingkan dua sampel dari distribusi yang berbeda. Hal ini dapat dilakukan dengan
plot kuantil-kuantil (quantile-quantile plot / Q-Q plot).


Sebagai pengujian, kita mencoba distribusi Student-t dan distribusi normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika_Terjemahan.en-025.png](images/EMT4Statistika_Terjemahan.en-025.png)

Plot tersebut menunjukkan secara jelas bahwa nilai yang berdistribusi normal cenderung lebih kecil di kedua ujung
ekstremnya.


Jika kita memiliki dua distribusi dengan ukuran berbeda, kita dapat memperluas yang lebih kecil atau menyusutkan yang
lebih besar. Fungsi berikut cocok untuk keduanya dengan mengambil nilai median pada
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua sampel dari distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika_Terjemahan.en-026.png](images/EMT4Statistika_Terjemahan.en-026.png)

# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi pencocokan kurva (fit) lainnya.


Sebagai permulaan, kita mencari garis regresi untuk data univariat dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan pencocokan regresi tanpa pembobot dan dengan pembobot. Pertama kita hitung koefisien regresi linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang kita hitung koefisien regresi dengan bobot yang menekankan nilai-nilai data terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita gabungkan semuanya ke dalam satu plot untuk titik-titik data, garis regresi, serta fungsi pembobot yang
digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-027.png](images/EMT4Statistika_Terjemahan.en-027.png)

Untuk contoh berikutnya, kita membaca data survei mahasiswa, usia mereka, usia kedua orang tua mereka, serta
jumlah saudara kandung dari sebuah file.


Tabel ini berisi "m" dan "f" pada kolom kedua. Kita menggunakan variabel tok2 untuk mengatur
terjemahan yang sesuai alih-alih membiarkan readtable() mengumpulkan terjemahannya secara otomatis.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana ketergantungan antar-usia tersebut? Gambaran awal diperoleh dari matriks diagram pencar berpasangan (scatterplots).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/EMT4Statistika_Terjemahan.en-028.png](images/EMT4Statistika_Terjemahan.en-028.png)

Terlihat jelas bahwa usia ayah dan usia ibu saling bergantung satu sama lain. Mari kita tentukan dan
plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Model ini jelas kurang tepat secara alami. Garis regresinya adalah s=17.38+0.74t, di mana t adalah usia
ibu dan s adalah usia ayah. Selisih usia pasangan mungkin sedikit bergantung pada usia,
namun tidak sebesar itu.


Sebaliknya, kita menduga fungsi berbentuk s=a+t, di mana a adalah rata-rata dari s-t, yaitu rata-rata selisih
usia antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita plot keduanya ke dalam satu diagram pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/EMT4Statistika_Terjemahan.en-029.png](images/EMT4Statistika_Terjemahan.en-029.png)

Berikut adalah diagram kotak-garis (boxplot) dari kedua usia tersebut yang menunjukkan bahwa sebaran usianya berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/EMT4Statistika_Terjemahan.en-030.png](images/EMT4Statistika_Terjemahan.en-030.png)

Menarik untuk dicatat bahwa selisih nilai mediannya tidak sebesar selisih nilai rata-ratanya.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi Pearson menunjukkan adanya korelasi positif yang kuat.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat (Spearman) merupakan ukuran kesamaan urutan peringkat pada kedua vektor dan nilainya juga sangat
positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa pemrograman EMT dapat digunakan untuk memprogram fungsi baru. Contohnya, kita mendefinisikan
fungsi kemencengan (skewness).


di mana m adalah nilai rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang terlihat, kita dapat menggunakan bahasa matriks dengan mudah untuk mendapatkan implementasi yang sangat ringkas
dan efisien. Mari kita uji fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya yang disebut koefisien kemencengan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk mensimulasikan kejadian acak. Kita telah melihat contoh sederhananya di atas. Berikut
adalah contoh lainnya yang mensimulasikan 1000 kali pelemparan 3 buah dadu dan mencari distribusi
jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang kita dapat memplot hasil simulasi ini.


\>columnsplot(fs,lab=3:18):


![images/EMT4Statistika_Terjemahan.en-031.png](images/EMT4Statistika_Terjemahan.en-031.png)

Menentukan distribusi yang diharapkan secara teoretis tidaklah mudah. Kita menggunakan rekursi tingkat lanjut untuk hal ini.


Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan sebagai jumlah dari
n bilangan pada rentang 1 sampai m secara rekursif.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil perhitungan teoretis untuk pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita tambahkan kurva nilai harapan teoretis ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/EMT4Statistika_Terjemahan.en-032.png](images/EMT4Statistika_Terjemahan.en-032.png)

Pada simulasi berikutnya, simpangan baku dari nilai rata-rata n variabel acak berdistribusi normal (0,1)
adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini melalui simulasi dengan membangkitkan 10.000 kali masing-masing 10 vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/EMT4Statistika_Terjemahan.en-033.png](images/EMT4Statistika_Terjemahan.en-033.png)

Nilai median dari 10 bilangan acak berdistribusi normal (0,1) memiliki simpangan baku yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat membangkitkan langkah acak (random walk) dengan mudah, kita dapat mensimulasikan Proses Wiener. Kita mengambil 1000
langkah dari 1000 proses, lalu memplot simpangan baku dan rata-rata pada langkah ke-n dari
proses-proses tersebut bersama nilai harapannya yang berwarna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-034.png](images/EMT4Statistika_Terjemahan.en-034.png)

# Uji Hipotesis (Tests)

Uji hipotesis merupakan alat penting dalam statistika. Di dalam Euler, banyak pengujian telah diimplementasikan. Semua uji
tersebut mengembalikan peluang galat (p-value) yang kita tanggung jika menolak hipotesis nol (H0).


Sebagai contoh, kita menguji pelemparan dadu untuk distribusi seragam. Pada 600 kali lemparan, diperoleh
frekuensi berikut yang kemudian dimasukkan ke dalam uji chi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-kuadrat juga memiliki mode yang menggunakan simulasi Monte Carlo untuk menguji
statistiknya. Hasilnya seharusnya hampir sama. Parameter &gt;p menafsirkan vektor kedua sebagai
vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Nilai galat (p-value) ini terlalu besar sehingga kita tidak dapat menolak distribusi seragam. Hal ini tidak membuktikan
bahwa dadu kita sepenuhnya adil, namun kita tidak dapat menolak hipotesis nol.


Selanjutnya kita bangkitkan 6000 lemparan dadu menggunakan generator bilangan acak dan melakukan pengujian yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rata-rata 200 dengan menggunakan uji-t (ttest).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan nilai rata-rata sampel, simpangan baku sampel, jumlah data, serta nilai rata-rata
yang diuji.


Sekarang kita periksa dua hasil pengukuran untuk kesamaan rata-rata. Kita menolak hipotesis bahwa keduanya memiliki
rata-rata yang sama jika hasilnya &lt; 0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada salah satu distribusi, kita akan lebih sering menolak hipotesis nol. Ulangi simulasi ini beberapa
kali untuk melihat pengaruhnya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikutnya, kita membangkitkan 20 lemparan dadu acak sebanyak 100 kali dan menghitung kemunculan angka 1 di dalamnya.
Secara rata-rata harus muncul sekitar 20/6 = 3.33 angka 1.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita bandingkan jumlah kemunculan angka 1 dengan distribusi binomial. Pertama kita plot
distribusi kemunculan angka 1 tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/EMT4Statistika_Terjemahan.en-035.png](images/EMT4Statistika_Terjemahan.en-035.png)

\>t=count(R,21);


Kemudian kita hitung nilai harapan teoretisnya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus menggabungkan beberapa nilai kategori agar ukuran frekuensinya cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-kuadrat menolak hipotesis bahwa distribusi data kita adalah distribusi binomial
jika nilai hasilnya &lt; 0.05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil dua kelompok responden (misalnya pria dan wanita) yang memilih
satu dari enam partai politik.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan (independensi) pilihan partai terhadap jenis kelamin. Uji tabel chi-kuadrat melakukan hal ini.
Hasilnya terlalu besar untuk menolak independensi, sehingga dari data ini kita tidak dapat menyatakan bahwa pilihan bergantung pada
jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel frekuensi harapan jika kita mengasumsikan independensi berdasarkan frekuensi teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat mendekati 0, kita menyimpulkan
bahwa pilihan partai tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Statistika Lainnya

Selanjutnya kita menggunakan analisis varians (uji-F) untuk menguji tiga sampel data berdistribusi normal
terhadap kesamaan nilai rata-ratanya. Metode ini disebut ANOVA (analysis of variance). Di Euler, digunakan fungsi
varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Artinya, kita menolak hipotesis kesamaan nilai rata-rata dengan peluang galat sebesar
1.38%.


Tersedia juga uji median (mediantest) yang menolak sampel data dengan distribusi rata-rata berbeda
melalui pengujian median dari sampel gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji kesamaan distribusi lainnya adalah uji peringkat (ranktest) yang jauh lebih tajam dibandingkan uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki nilai rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang mari kita simulasikan dua perlakuan a dan b yang diberikan kepada subjek
berbeda secara berpasangan.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signtest) memutuskan apakah perlakuan a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Nilai galat ini terlalu besar (p &gt; 0.05), sehingga kita tidak dapat menolak bahwa a sama baiknya dengan b.


Uji peringkat bertanda Wilcoxon (wilcoxon) lebih tajam dibandingkan uji tanda karena memperhitungkan besar selisih kuantitatif
antar-data.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua pengujian lainnya menggunakan deret acak yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah pengujian untuk generator bilangan acak. Euler menggunakan generator yang sangat baik sehingga
kita tidak perlu mengkhawatirkan masalah keacakannya.


Pertama kita bangkitkan sepuluh juta bilangan acak dalam selang [0,1].


\>n:=10000000; r:=random(1,n);


Next kita hitung jarak kemunculan di antara dua bilangan yang bernilai kurang dari 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita memplot frekuensi kemunculan setiap jarak dan membandingkannya dengan nilai
harapannya.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/EMT4Statistika_Terjemahan.en-036.png](images/EMT4Statistika_Terjemahan.en-036.png)

Hapus variabel data.


\>remvalue n;


# Pengantar EMT bagi Pengguna Proyek R

Tentu saja, EMT tidak bersaing dengan R sebagai paket perangkat lunak statistika khusus. Namun, banyak
prosedur dan fungsi statistika yang juga tersedia di EMT sehingga mampu memenuhi kebutuhan dasar.
Terlebih lagi, EMT dilengkapi paket numerik dan sistem aljabar komputer (CAS).


Bagian ini ditujukan bagi Anda yang terbiasa menggunakan R namun perlu mengetahui perbedaan
sintaks antara EMT dan R. Kami memberikan gambaran mengenai hal-hal mendasar maupun detail yang perlu Anda
ketahui.


Selain itu, kita juga membahas cara pertukaran data di antara kedua sistem tersebut.


Catatan: bagian panduan ini masih terus dikembangkan.


# Sintaks Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya adalah operator :
dapat menerima ukuran langkah (step size) dan memiliki prioritas pengikatan (binding power) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak tersedia di EMT. Anda dapat menggunakan tanda kurung siku vektor untuk menggabungkan elemen.


Contoh berikut, seperti banyak contoh lainnya, diambil dari panduan "Introduction to R" yang disertakan bersama
proyek R.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT menggantikan fungsi seq() di R. Kita dapat menuliskan
fungsi tiruannya di EMT seperti berikut.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak tersedia secara bawaan di EMT. Untuk masukan vektor, fungsinya dapat ditulis sebagai
berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk penugasan nilai (assignment). Operator "-&gt;" digunakan untuk konversi satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan nilai di R sering menimbulkan ambiguitas. Perintah berikut
akan membandingkan apakah a lebih kecil dari -4 di EMT.


\>a=2; a<-4


    0

Di R, ekspresi "a&lt;-4&lt;3" dapat berjalan, tetapi "a&lt;-4&lt;-3" tidak. Ambiguitas serupa di EMT telah dihilangkan secara bertahap.


EMT and R sama-sama memiliki vektor bertipe boolean. Namun di EMT, angka 0 dan 1 digunakan untuk merepresentasikan
salah (false) dan benar (true), yang juga dapat langsung digunakan dalam aritmetika biasa.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT menampilkan pesan galat atau menghasilkan NAN bergantung pada pengaturan flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String pada dasarnya sama di R dan EMT. Di EMT, sebuah string dapat berupa string Unicode (u"...")
yang dapat diterjemahkan ke pengkodean lokal maupun sebaliknya, serta mendukung entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Karakter berikut mungkin tampil berbeda pada sistem Anda bergantung pada jenis font yang digunakan.


\>chartoutf([480])


    Ç 

Penggabungan string (concatenation) dilakukan dengan operator "+" atau "|" dan dapat menyertakan
angka yang akan dicetak sesuai format aktif.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan (Indexing)

Sebagian besar aturan pengindeksan bekerja mirip seperti di R.


Namun, EMT menafsirkan indeks negatif dari arah belakang vektor, sedangkan R menafsirkan x[-n]
sebagai vektor x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku penghapusan elemen seperti di R dapat dicapai di EMT menggunakan fungsi drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara otomatis sebagai indeks di EMT seperti halnya di R. Anda perlu
mengekstrak indeks elemen yang bernilai bukan nol terlebih dahulu menggunakan nonzeros().


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat memuat pengulangan indeks.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun pemberian nama pada indeks vektor tidak tersedia secara langsung di EMT.


Untuk meniru perilaku tersebut, kita dapat mendefinisikan fungsi pencari indeks berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki tipe data yang lebih tetap dibandingkan R. Di R terdapat vektor yang ukurannya dapat membesar otomatis,
sedangkan di EMT hal tersebut tidak dilakukan secara otomatis.


Cara berikut agak kurang efisien karena menyalin ulang vektor di setiap iterasi.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT akan menyusun vektor baru dengan menambahkan i pada tumpukan dan menyalinnya kembali
ke variabel global v.


Cara yang jauh lebih efisien adalah mendefinisikan ukuran vektor terlebih dahulu dengan zeros().


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya tersedia secara langsung untuk tipe data elementer.


Untuk vektor, Anda dapat dengan mudah menulis fungsi konversi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

For komunikasi dengan Maxima, tersedia fungsi convertmxm() yang juga dapat memformat vektor untuk keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk format LaTeX, perintah tex() dapat digunakan untuk memperoleh kode LaTeX-nya.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R terdapat contoh mengenai faktor (factors).


Berikut adalah daftar kode wilayah dari 30 negara bagian di Australia.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki data pendapatan yang bersesuaian pada masing-masing wilayah tersebut.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rata-rata pendapatan di setiap wilayah. Di R tersedia
fungsi factor() dan tapply() untuk keperluan ini.


EMT melakukannya dengan mencari indeks wilayah di dalam daftar wilayah unik yang telah diurutkan.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada tahap ini, kita dapat menulis fungsi perulangan sendiri atau meniru fungsi tapply() seperti berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini sedikit kurang efisien karena menghitung daftar wilayah unik pada setiap pemanggilan, tetapi berjalan dengan baik.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa fungsi ini bekerja untuk sembarang vektor wilayah yang diberikan.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Paket statistika EMT mendefinisikan tabel sebagaimana di R. Fungsi readtable() dan
writetable() dapat digunakan untuk masukan dan keluaran tabel.


Dengan demikian kita dapat mencetak rata-rata pendapatan tiap wilayah secara rapi.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat meniru perilaku faktor di R secara lebih lengkap dengan menyimpan data, kategori unik, dan indeksnya dalam sebuah koleksi (collection).


\>function makef (t) ...


    ## Data faktor
    ## Mengembalikan koleksi berisi data t, data unik, dan indeks.
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Kini elemen ketiga dari koleksi tersebut menyimpan daftar indeks kategorinya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() yang mengembalikan tabel berupa koleksi data hasil agregasi dan tajuk kolomnya.


\>function tapply (t:vector,tf,f$:call) ...


    ## Membuat tabel data dan faktor
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Pemeriksaan tipe data pada fungsi ini masih sederhana, namun sudah menangani kategori yang tidak memiliki data dengan nilai NAN.


Hasilnya dapat langsung dicetak sebagai tabel menggunakan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Larik (Arrays)

EMT hanya memiliki struktur larik dua dimensi yang disebut matriks.


Di R, larik dapat memiliki lebih dari dua dimensi.


Di EMT, sebuah vektor adalah matriks satu baris yang dapat dibentuk ulang menjadi matriks berdimensi tertentu dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris, kolom, maupun sub-matriks bekerja sangat mirip dengan R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Untuk mengubah elemen matriks pada daftar posisi indeks tertentu seperti di R, di EMT dapat dilakukan menggunakan perulangan.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Contoh ini sekaligus menunjukkan bahwa matriks dikirimkan berdasarkan referensi (pass-by-reference) ke dalam fungsi di EMT.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Perkalian luar (outer product) di EMT dilakukan secara otomatis antara vektor kolom dan vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam panduan pengantar R terdapat contoh menghitung distribusi ab-cd untuk a,b,c,d acak dari 0 sampai n.


Di EMT, kita dapat meratakan hasil perkalian ab menjadi vektor dan membentuk matriks selisih ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/EMT4Statistika_Terjemahan.en-037.png](images/EMT4Statistika_Terjemahan.en-037.png)

Selain menghitung kemunculan tepat (multiplicities), EMT dapat menghitung frekuensi dalam selang kelas menggunakan getfrequencies().


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk memplot distribusi ini adalah dengan opsi distribution pada plot2d().


\>plot2d(q,distribution=11):


![images/EMT4Statistika_Terjemahan.en-038.png](images/EMT4Statistika_Terjemahan.en-038.png)

Namun kita juga dapat menghitung frekuensi pada interval tertentu terlebih dahulu menggunakan histo() dan menskalakannya agar luas di bawah kurva bernilai 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/EMT4Statistika_Terjemahan.en-039.png](images/EMT4Statistika_Terjemahan.en-039.png)

# Daftar (Lists)

EMT memiliki dua jenis daftar: daftar global yang dapat diubah dan daftar tak-berubah (immutable) yang disebut koleksi (collection) dengan tanda kurung kurawal ganda {{...}}.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Elemen-elemen di dalam koleksi diakses menggunakan nomor urut indeksnya.


\>(L[4])[2]


    1992

# Input dan Output File (Membaca dan Menulis Data)

Anda sering kali perlu mengimpor matriks data dari sumber lain ke EMT. Fungsi dasarnya adalah writematrix() dan readmatrix().


Mari kita demonstrasikan cara menulis dan membaca vektor bilangan real ke dalam sebuah file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menyimpan data ke dalam file, kita menggunakan fungsi writematrix().


\>filename="test.dat";


Sekarang kita tuliskan vektor kolom a' ke dalam file sehingga menghasilkan satu angka pada setiap baris.


\>writematrix(a',filename);


Untuk membaca kembali datanya, kita gunakan readmatrix().


\>a=readmatrix(filename)';


Dan hapus file sementara tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk pengaturan regional bahasa lain,
misalnya sistem Indonesia/Jerman yang menggunakan koma desimal dan pemisah titik koma pada file CSV.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Anda kini dapat membuka file CSV tersebut secara langsung di Excel dengan pengaturan regional koma.


\>fileremove(filename);


Terkadang kita memiliki string yang berisi token kategorik seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memecahnya menjadi token, kita definisikan vektor token terlebih dahulu.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung frekuensi kemunculan setiap token di dalam string dan menyusunnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Cetak tabel tersebut lengkap dengan tajuk tokennya.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk keperluan statistika, EMT dapat membaca dan menulis tabel beserta tajuk kolomnya.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Isi file yang dihasilkan tampak seperti berikut.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca file ini dan mengembalikan koleksi berisi matriks nilai serta baris tajuk.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook maupun ke dalam file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai merupakan elemen pertama dari L. Perhatikan bahwa mean() di EMT menghitung rata-rata pada setiap baris matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# File CSV

Pertama, mari kita tulis sebuah matriks ke dalam file CSV pada direktori kerja aktif.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi dari file CSV tersebut.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

File CSV dengan pemisah koma dan titik desimal merupakan format bawaan di EMT sehingga dapat langsung dibaca dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Kita juga dapat menuliskan beberapa matriks ke dalam satu file menggunakan perintah open() dengan mode "w".


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh baris kosong dan dapat dibaca berurutan dengan memanggil readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau program lembar kerja serupa, Anda dapat mengekspor tabel sebagai file CSV.


Berikut adalah contoh isi file CSV dari sistem dengan pengaturan regional Eropa/Indonesia.


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Seperti terlihat, file tersebut menggunakan titik koma sebagai pemisah kolom dan tanda koma sebagai pemisah desimal.


Cara termudah membacanya ke dalam Euler adalah readmatrix() dengan parameter &gt;comma untuk mengonversi koma desimal menjadi titik secara otomatis.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita buat grafik plot dari data tersebut.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/EMT4Statistika_Terjemahan.en-040.png](images/EMT4Statistika_Terjemahan.en-040.png)

Terdapat juga cara yang lebih mendasar untuk membaca data baris demi baris menggunakan fungsi getvectorline().


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Semua angka di dalam file juga dapat dibaca sekaligus sebagai satu vektor menggunakan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian sangat mudah menyimpan vektor nilai (satu nilai per baris) dan membacanya kembali.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca maupun menulis data numerik lengkap dengan tajuk baris dan kolom.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

File ini dapat diimpor ke Excel maupun dibaca kembali di EMT menggunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Baris Teks

Anda juga dapat menguraikan setiap baris teks secara manual. Misalkan kita memiliki baris data dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama kita pecah baris tersebut menjadi token menggunakan strtokens().


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita evaluasi masing-masing elemen menggunakan fungsi konversi tanggal, indeks hari, dan penggantian string.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan menggunakan ekspresi reguler (regular expressions), hampir semua informasi dapat diekstrak dari sebuah baris data.


Misalkan kita memiliki sebaris kode tabel HTML berikut.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstraknya, kita menggunakan ekspresi reguler strxfind() yang mencari pola teks di antara tanda kurung sudut &gt; dan &lt;.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, serta vektor string untuk sub-kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah fungsi yang membaca seluruh item di antara tag &lt;td&gt; dan &lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca Data dari Web

Sebuah situs web atau file dengan alamat URL dapat dibuka di EMT dan dibaca baris demi baris menggunakan urlopen() dan urlgetline().


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input dan Output Variabel

Anda dapat menuliskan suatu variabel dalam bentuk definisi perintah Euler ke dalam file atau ke baris perintah menggunakan writevar().


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai pengujian, kita buat sebuah file skrip Euler (.e) pada direktori kerja aktif EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat file tersebut menggunakan load() yang otomatis mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Sebagai catatan, jika writevar() digunakan langsung pada suatu variabel tanpa nama baru, fungsi ini akan mencetak definisi variabel beserta nama aslinya.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan data ke akhir file yang sudah ada menggunakan mode "a" (append).


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus file sementara tersebut, gunakan fileremove().


\>fileremove(file);


Sebuah vektor baris di dalam file tidak memerlukan tanda koma jika setiap angkanya ditulis pada baris baru menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

=========================================================================================


# PENGEMBANGAN MATERI STATISTIKA, STUDI KASUS EMPIRIS, DAN LATIHAN

SOAL


Nama        : Salma Fitri Bakhitoh


NIM         : 25030630032
=========================================================================================


Bagian pengembangan ini menyajikan landasan teori statistika yang
lebih mendalam disertai studi kasus empiris menggunakan dataset nyata
(GOOG.csv dan sample.csv) serta latihan soal terapan beserta
penyelesaiannya di EMT.


=========================================================================================


## 1. Landasan Teori Statistika Deskriptif dan Ukuran

Pemusatan/Penyebaran
=========================================================================================


Statistika deskriptif bertujuan merangkum, mengorganisasi, dan
menyajikan sekumpulan data numerik maupun kategorik agar mudah
dipahami tanpa menarik kesimpulan yang melampaui data itu sendiri. Dua
kelompok ukuran utama dalam statistika deskriptif meliputi ukuran
pemusatan data dan ukuran penyebaran data.


1. Rata-Rata Hitung (Mean Sampel): Didefinisikan sebagai jumlah
seluruh nilai pengamatan dibagi banyaknya data n:


$$\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$2. Median (Nilai Tengah): Merupakan nilai yang membagi data terurut
menjadi dua bagian sama besar (50% di bawah median dan 50% di atas
median). Median bersifat kekar (robust) terhadap keberadaan pencilan
(outlier).


3. Varians dan Simpangan Baku Sampel (Sample Standard Deviation):
Varians sampel mengukur rata-rata kuadrat simpangan setiap data
terhadap mean-nya dengan pembagi derajat kebebasan (n - 1) agar
bersifat tak-bias:


$$s^2 = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2, \qquad s = \sqrt{s^2}$$4. Koefisien Variasi (Coefficient of Variation / CV): Mengukur tingkat
keragaman relatif terhadap nilai rata-ratanya dalam satuan persen,
sehingga memungkinkan perbandingan dispersi antar-variabel bersatuan
berbeda:


$$\text{CV} = \frac{s}{\bar{x}} \times 100\%$$5. Kuartil dan Jangkauan Interkuartil (Interquartile Range / IQR):
Kuartil membagi data terurut menjadi empat bagian sama besar (Q1 =
25%, Q2 = 50% / median, Q3 = 75%). Jangkauan interkuartil dirumuskan
sebagai:


$$\text{IQR} = Q_3 - Q_1$$---

Contoh Soal 1.1: Analisis Deskriptif Harga Saham Google (Dataset
GOOG.csv)


---

Soal: Diberikan data mingguan harga saham Alphabet Inc. (GOOG.csv)
selama 53 minggu pengamatan valid (setelah menyaring 1 baris kosong
berlabel null). (a) Muat 53 minggu data harga penutupan (Close) dan
volume perdagangan (Volume)     saham Google ke dalam Euler Math
Toolbox. (b) Hitung ukuran pemusatan (mean, median) dan ukuran
penyebaran (minimum,     maksimum, simpangan baku, varians, koefisien
variasi, kuartil Q1, Q3, dan IQR). (c) Visualisasikan pergerakan harga
Close selama 53 minggu, serta buat histogram     dan diagram
kotak-garis (boxplot) harga penutupan tersebut.


Penyelesaian di EMT: Langkah 1: Membaca dataset GOOG.csv menggunakan
perintah bawaan readtable() dengan token "null" agar baris kosong
otomatis ditandai dan disaring:


\>{Draw, hdgoog, tokgoog} = readtable("GOOG.csv", ctok=[1], NA="null"),


    Real 54 x 7 matrix
    
            1    1276.4    1323.7    1276.4    1311.4    1311.4     ...
            2    1303.2    1334.9    1293.5    1334.9    1334.9     ...
            3    1332.2    1335.5    1291.2    1295.3    1295.3     ...
            4    1299.2    1318.4    1298.1      1305      1305     ...
            5      1301      1344      1279    1340.6    1340.6     ...
            6      1338    1359.4      1336    1347.8    1347.8     ...
            7    1356.5      1365      1349    1349.6    1349.6     ...
            8    1355.9    1364.5    1342.8    1351.9    1351.9     ...
            9      1350    1372.5    1329.1    1360.7    1360.7     ...
           10      1350    1434.9      1350    1429.7    1429.7     ...
           11    1436.1    1481.3      1426    1480.4    1480.4     ...
           12    1479.1    1503.2    1465.3    1466.7    1466.7     ...
           13      1431    1470.1    1421.2    1434.2    1434.2     ...
           14      1462      1490    1426.3    1479.2    1479.2     ...
           15    1474.3    1529.6    1474.3    1520.7    1520.7     ...
           16      1515    1532.1    1480.4    1485.1    1485.1     ...
           17    1426.1    1438.1      1271    1339.3    1339.3     ...
           18    1351.6    1410.2    1261.1    1298.4    1298.4     ...
           19    1205.3    1281.2    1113.3    1219.7    1219.7     ...
           20      1096      1158    1037.3    1072.3    1072.3     ...
        ...

\>{cvalid, ivalid} = tablecol(Draw, 5),


    [1311.4,  1334.9,  1295.3,  1305,  1340.6,  1347.8,  1349.6,  1351.9,
    1360.7,  1429.7,  1480.4,  1466.7,  1434.2,  1479.2,  1520.7,  1485.1,
    1339.3,  1298.4,  1219.7,  1072.3,  1110.7,  1097.9,  1211.4,  1283.3,
    1279.3,  1320.6,  1388.4,  1373.2,  1410.4,  1428.9,  1438.4,  1413.2,
    1431.7,  1359.9,  1464.7,  1541.7,  1515.6,  1511.9,  1483,  1494.5,
    1507.7,  1580.4,  1644.4,  1591,  1520.7,  1460,  1445,  1458.4,
    1515.2,  1573,  1641,  1621,  1638.3]

\>Dgoog := Draw[ivalid],


    Real 53 x 7 matrix
    
            1    1276.4    1323.7    1276.4    1311.4    1311.4     ...
            2    1303.2    1334.9    1293.5    1334.9    1334.9     ...
            3    1332.2    1335.5    1291.2    1295.3    1295.3     ...
            4    1299.2    1318.4    1298.1      1305      1305     ...
            5      1301      1344      1279    1340.6    1340.6     ...
            6      1338    1359.4      1336    1347.8    1347.8     ...
            7    1356.5      1365      1349    1349.6    1349.6     ...
            8    1355.9    1364.5    1342.8    1351.9    1351.9     ...
            9      1350    1372.5    1329.1    1360.7    1360.7     ...
           10      1350    1434.9      1350    1429.7    1429.7     ...
           11    1436.1    1481.3      1426    1480.4    1480.4     ...
           12    1479.1    1503.2    1465.3    1466.7    1466.7     ...
           13      1431    1470.1    1421.2    1434.2    1434.2     ...
           14      1462      1490    1426.3    1479.2    1479.2     ...
           15    1474.3    1529.6    1474.3    1520.7    1520.7     ...
           16      1515    1532.1    1480.4    1485.1    1485.1     ...
           17    1426.1    1438.1      1271    1339.3    1339.3     ...
           18    1351.6    1410.2    1261.1    1298.4    1298.4     ...
           19    1205.3    1281.2    1113.3    1219.7    1219.7     ...
           20      1096      1158    1037.3    1072.3    1072.3     ...
        ...

\>closep := Dgoog[,5]',


    [1311.4,  1334.9,  1295.3,  1305,  1340.6,  1347.8,  1349.6,  1351.9,
    1360.7,  1429.7,  1480.4,  1466.7,  1434.2,  1479.2,  1520.7,  1485.1,
    1339.3,  1298.4,  1219.7,  1072.3,  1110.7,  1097.9,  1211.4,  1283.3,
    1279.3,  1320.6,  1388.4,  1373.2,  1410.4,  1428.9,  1438.4,  1413.2,
    1431.7,  1359.9,  1464.7,  1541.7,  1515.6,  1511.9,  1483,  1494.5,
    1507.7,  1580.4,  1644.4,  1591,  1520.7,  1460,  1445,  1458.4,
    1515.2,  1573,  1641,  1621,  1638.3]

\>volp := Dgoog[,7]',


    [7.2178e+06,  5.9006e+06,  6.4464e+06,  3.6885e+06,  6.7197e+06,
    6.1294e+06,  9.5588e+06,  2.9365e+06,  4.6057e+06,  8.0846e+06,
    8.0638e+06,  6.7833e+06,  8.1669e+06,  1.1826e+07,  6.0594e+06,
    4.8983e+06,  1.4317e+07,  1.1969e+07,  1.6512e+07,  1.96e+07,
    1.825e+07,  1.1683e+07,  9.2025e+06,  1.0349e+07,  9.1482e+06,
    1.3087e+07,  7.1566e+06,  7.9246e+06,  7.4544e+06,  7.2767e+06,
    6.9706e+06,  8.2741e+06,  9.5012e+06,  1.0226e+07,  7.4869e+06,
    7.5515e+06,  8.0181e+06,  6.8795e+06,  9.166e+06,  9.7852e+06,
    6.9914e+06,  8.2194e+06,  1.1012e+07,  1.1878e+07,  7.6013e+06,
    9.3231e+06,  8.9026e+06,  7.7503e+06,  6.728e+06,  8.9893e+06,
    9.2265e+06,  1.1249e+07,  1.2789e+06]

\>ngoog := cols(closep),


    53

Langkah 2: Menghitung statistik deskriptif lengkap untuk harga penutupan (Close):


\>mclose := mean(closep),


    1414.7

\>medclose := median(closep),


    1431.7

\>sdclose := dev(closep),


    132.74

\>varclose := sdclose^2,


    17620

\>cvclose := (sdclose / mclose) \* 100,


    9.383

\>q1close := median(closep, p=0.25),


    1339.3

\>q3close := median(closep, p=0.75),


    1507.7

\>iqrclose := q3close - q1close,


    168.4

Menampilkan ringkasan statistik deskriptif dalam bentuk tabel:


\>statclose := [ngoog; mclose; medclose; sdclose; varclose; cvclose; min(closep); q1close; q3close; max(closep); iqrclose],


           53 
       1414.7 
       1431.7 
       132.74 
        17620 
        9.383 
       1072.3 
       1339.3 
       1507.7 
       1644.4 
        168.4 

\>labstat := ["Jumlah Data (n)", "Rata-rata (Mean)", "Median (Q2)", "Simpangan Baku", "Varians", "Koef. Variasi (%)", "Minimum", "Kuartil 1 (Q1)", "Kuartil 3 (Q3)", "Maksimum", "IQR (Q3-Q1)"],


    Jumlah Data (n)
    Rata-rata (Mean)
    Median (Q2)
    Simpangan Baku
    Varians
    Koef. Variasi (%)
    Minimum
    Kuartil 1 (Q1)
    Kuartil 3 (Q3)
    Maksimum
    IQR (Q3-Q1)

\>writetable(statclose, labr=labstat, labc=["NilaiClose"], wc=16, dc=4),


                          NilaiClose
     Jumlah Data (n)              53
    Rata-rata (Mean)         1414.68
         Median (Q2)         1431.72
      Simpangan Baku         132.739
             Varians         17619.8
    Koef. Variasi (%)           9.383
             Minimum         1072.32
      Kuartil 1 (Q1)         1339.33
      Kuartil 3 (Q3)         1507.73
            Maksimum         1644.41
         IQR (Q3-Q1)           168.4

Langkah 3: Visualisasi deret waktu harga penutupan (Close) dan volume mingguan:


\>minggu := 1:ngoog,


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10,  11,  12,  13,  14,  15,  16,
    17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,  28,  29,  30,
    31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,  42,  43,  44,
    45,  46,  47,  48,  49,  50,  51,  52,  53]

\>figure(2,1); ...  
\>   figure(1); plot2d(minggu, closep, color=blue, thickness=2, xl="Minggu ke-", yl="Harga Close (USD)"); ...  
\>   figure(2); columnsplot(volp/1e6, lab=1:ngoog, color=cyan); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-045.png](images/EMT4Statistika_Terjemahan.en-045.png)

Langkah 4: Visualisasi histogram distribusi &amp; kurva normal serta boxplot harga Close:


\>figure(1,2); ...  
\>   figure(1); plot2d(closep, distribution=10, style="\\/"); ...  
\>     plot2d("qnormal(x,mclose,sdclose)", color=red, thickness=2, \>add); ...  
\>   figure(2); boxplot(closep, ["Harga Close (USD)"]); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-046.png](images/EMT4Statistika_Terjemahan.en-046.png)

Analisis Contoh Soal 1.1:
Selama 53 minggu pengamatan valid diperoleh rata-rata harga penutupan saham
Google sebesar USD 1414.68, median USD 1431.72, dan simpangan baku USD 132.74
(koefisien variasi 9.38%). Diagram kotak-garis (boxplot) memperlihatkan sebaran
data tanpa pencilan ekstrem dengan rentang dari USD 1072.32 hingga USD 1644.41
dan jangkauan interkuartil (IQR) sebesar USD 168.40.


=========================================================================================


## 2. Landasan Teori Distribusi Peluang Teoretis (Diskrit dan Kontinu)

=========================================================================================


Variabel acak dibagi menjadi distribusi diskrit (Binomial dan Poisson) serta
distribusi kontinu (Normal dan Student-t).


1. Distribusi Binomial X ~ Bin(n, p):


2. Distribusi Poisson X ~ Poisson(lambda):


3. Distribusi Normal X ~ N(mu, sigma^2):


---

Contoh Soal 2.1: Pemodelan Distribusi Binomial, Poisson, dan Normal


---

Soal:
(a) Sebuah lini produksi komponen elektronik memiliki tingkat cacat p = 0.04.
    Dari sampel acak n = 50 komponen, hitung P(X = 2), P(X &lt;= 3), dan P(X &gt; 4),
    lalu bandingkan hasilnya dengan pendekatan distribusi Poisson (lambda = 2).
(b) Nilai ujian akhir mahasiswa berdistribusi normal dengan mu = 72 dan sigma = 8.
    Tentukan persentase mahasiswa dengan nilai di atas 85 serta batas persentil ke-90.


Penyelesaian di EMT:
Bagian (a): Perbandingan Distribusi Binomial Bin(50, 0.04) dan Poisson(2)


\>nb := 50, pb := 0.04, lam := nb \* pb,


    50
    0.04
    2

\>pbinomeq2 := bin(nb, 2) \* pb^2 \* (1 - pb)^(nb - 2),


    0.27623

\>pbinomle3 := bindis(3, nb, pb),


    0.86087

\>pbinomgt4 := 1 - bindis(4, nb, pb),


    0.048971

\>ppoiseq2 := exp(-lam) \* lam^2 / 2!,


    0.27067

\>ppoisle3 := sum(exp(-lam) \* (lam^(0:3)) / (0:3)!),


    0.85712

\>ppoisgt4 := 1 - sum(exp(-lam) \* (lam^(0:4)) / (0:4)!),


    0.052653

\>hasildiskrit := [pbinomeq2, ppoiseq2; pbinomle3, ppoisle3; pbinomgt4, ppoisgt4],


      0.27623   0.27067 
      0.86087   0.85712 
     0.048971  0.052653 

\>writetable(hasildiskrit, labr=["P(X = 2)", "P(X <= 3)", "P(X \> 4)"], labc=["Binomial(50,0.04)", "Poisson(2)"], wc=18, dc=6),


                       Binomial(50,0.04)        Poisson(2)
              P(X = 2)          0.276233          0.270671
             P(X &lt;= 3)          0.860869          0.857123
              P(X &gt; 4)          0.048971          0.052653

Visualisasi perbandingan PMF Binomial vs Poisson untuk k = 0..10:


\>kvals := 0:10,


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>pmfbin := bin(nb, kvals) \* pb^kvals \* (1 - pb)^(nb - kvals),


    [0.12989,  0.2706,  0.27623,  0.18416,  0.090159,  0.034561,  0.0108,
    0.0028287,  0.0006335,  0.00012318,  2.1043e-05]

\>pmfpois := exp(-lam) \* (lam^kvals) / kvals!,


    [0.13534,  0.27067,  0.27067,  0.18045,  0.090224,  0.036089,  0.01203,
    0.0034371,  0.00085927,  0.00019095,  3.819e-05]

\>figure(1,2); ...  
\>   figure(1); columnsplot(pmfbin, lab=kvals, color=blue); ...  
\>   figure(2); columnsplot(pmfpois, lab=kvals, color=orange); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-047.png](images/EMT4Statistika_Terjemahan.en-047.png)

Bagian (b): Peluang dan Kuantil pada Distribusi Normal N(72, 8^2)


\>muu := 72, sdu := 8,


    72
    8

\>peluangA := (1 - normaldis(85, muu, sdu)) \* 100,


    5.2081

\>batastop10 := invnormaldis(0.90, muu, sdu),


    82.252

\>plot2d("qnormal(x, muu, sdu)", 45, 100, xl="Nilai Ujian", yl="Kepadatan Peluang"); ...  
\>   plot2d("qnormal(x, muu, sdu)", a=85, b=100, fillcolor=red, \>filled, \>add); ...  
\>   plot2d([batastop10, batastop10], [0, qnormal(batastop10, muu, sdu)], color=blue, thickness=2, \>add); ...  
\>   textbox(["Area Merah: P(X \> 85) = 5.21%", "Garis Biru: Persentil 90 = 82.25"], x=0.45, y=0.75):


![images/EMT4Statistika_Terjemahan.en-048.png](images/EMT4Statistika_Terjemahan.en-048.png)

=========================================================================================


## 3. Landasan Teori Pengujian Hipotesis Parametrik dan Non-Parametrik

=========================================================================================


Pengujian hipotesis mengevaluasi hipotesis nol (H0) terhadap hipotesis alternatif
(H1) pada taraf signifikansi alpha = 0.05. Keputusan menolak H0 diambil apabila
nilai-p (p-value) &lt; alpha.


---

Contoh Soal 3.1: Uji Komparasi Prestasi Akademik Mahasiswa (Dataset sample.csv)


---

Soal:
Menggunakan data 200 siswa pada sample.csv (variabel female, read, write, math, hon):
(a) Uji apakah rata-rata skor matematika (math) berbeda signifikan dari mu0 = 50.
(b) Uji apakah rata-rata skor menulis (write) berbeda antara laki-laki (female=0)
    dan perempuan (female=1) menggunakan uji-t dua sampel serta uji Mann-Whitney.
(c) Bandingkan skor matematika siswa reguler (hon=0) dan unggulan (hon=1).


Penyelesaian di EMT:
Langkah 1: Memuat dataset sample.csv menggunakan readtable().


\>{Dsmp, hdsmp} = readtable("sample.csv", \>clabs),


    Real 200 x 6 matrix
    
            0        57        52        41         0         0 
            1        68        59        53         0        53 
            0        44        33        54         0         0 
            0        63        44        47         0         0 
            0        47        52        57         0         0 
            0        44        52        51         0         0 
            0        50        59        42         0         0 
            0        34        46        45         0         0 
            0        63        57        54         0         0 
            0        57        55        52         0         0 
            0        60        46        51         0         0 
            0        57        65        51         1         0 
            0        73        60        71         0         0 
            0        54        63        57         1         0 
            0        45        57        50         0         0 
            0        42        49        43         0         0 
            0        47        52        51         0         0 
            0        57        57        60         0         0 
            0        68        65        62         1         0 
            0        55        39        57         0         0 
        ...

\>writetable(Dsmp[1:6], labc=hdsmp, wc=12, dc=0),


          female        read       write        math         hon femalexmath
               0          57          52          41           0           0
               1          68          59          53           0          53
               0          44          33          54           0           0
               0          63          44          47           0           0
               0          47          52          57           0           0
               0          44          52          51           0           0

\>vfem := Dsmp[,1]',


    [0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,  1,
    1,  1]

\>vread := Dsmp[,2]',


    [57,  68,  44,  63,  47,  44,  50,  34,  63,  57,  60,  57,  73,  54,
    45,  42,  47,  57,  68,  55,  63,  63,  50,  60,  37,  34,  65,  47,
    44,  52,  42,  76,  65,  42,  52,  60,  68,  65,  47,  39,  47,  55,
    52,  42,  65,  55,  50,  65,  47,  57,  53,  39,  44,  63,  73,  39,
    37,  42,  63,  48,  50,  47,  44,  34,  50,  44,  60,  47,  63,  50,
    44,  60,  73,  68,  55,  47,  55,  68,  31,  47,  63,  36,  68,  63,
    55,  55,  52,  34,  50,  55,  52,  63,  68,  39,  44,  50,  71,  63,
    34,  63,  68,  47,  47,  63,  52,  55,  60,  35,  47,  71,  57,  44,
    65,  68,  73,  36,  43,  73,  52,  41,  60,  50,  50,  47,  47,  55,
    50,  39,  50,  34,  57,  57,  68,  42,  61,  76,  47,  46,  39,  52,
    28,  42,  47,  47,  52,  47,  50,  44,  47,  45,  47,  65,  43,  47,
    57,  68,  52,  42,  42,  66,  47,  57,  47,  57,  52,  44,  50,  39,
    57,  57,  42,  47,  42,  60,  44,  63,  65,  39,  50,  52,  60,  44,
    52,  55,  50,  65,  52,  47,  63,  50,  42,  36,  50,  41,  47,  55,
    42,  57,  55,  63]

\>vwrite := Dsmp[,3]',


    [52,  59,  33,  44,  52,  52,  59,  46,  57,  55,  46,  65,  60,  63,
    57,  49,  52,  57,  65,  39,  49,  63,  40,  52,  44,  37,  65,  57,
    38,  44,  31,  52,  67,  41,  59,  65,  54,  62,  31,  31,  47,  59,
    54,  41,  65,  59,  40,  59,  59,  54,  61,  33,  44,  59,  62,  39,
    37,  39,  57,  49,  46,  62,  44,  33,  42,  41,  54,  39,  43,  33,
    44,  54,  67,  59,  45,  40,  61,  59,  36,  41,  59,  49,  59,  65,
    41,  62,  41,  49,  31,  49,  62,  49,  62,  44,  44,  62,  65,  65,
    44,  63,  60,  59,  46,  52,  59,  54,  62,  35,  54,  65,  52,  50,
    59,  65,  61,  44,  54,  67,  57,  47,  54,  52,  52,  46,  62,  57,
    41,  53,  49,  35,  59,  65,  62,  54,  59,  63,  59,  52,  41,  49,
    46,  54,  42,  57,  59,  52,  62,  52,  41,  55,  37,  54,  57,  54,
    62,  59,  55,  57,  39,  67,  62,  50,  61,  62,  59,  44,  59,  54,
    62,  60,  57,  46,  36,  59,  49,  60,  67,  54,  52,  65,  62,  49,
    67,  65,  67,  65,  54,  44,  62,  46,  54,  57,  52,  59,  65,  59,
    46,  41,  62,  65]

\>vmath := Dsmp[,4]',


    [41,  53,  54,  47,  57,  51,  42,  45,  54,  52,  51,  51,  71,  57,
    50,  43,  51,  60,  62,  57,  35,  75,  45,  57,  45,  46,  66,  57,
    49,  49,  57,  64,  63,  57,  50,  58,  75,  68,  44,  40,  41,  62,
    57,  43,  48,  63,  39,  70,  63,  59,  61,  38,  61,  49,  73,  44,
    42,  39,  55,  52,  45,  61,  39,  41,  50,  40,  60,  47,  59,  49,
    46,  58,  71,  58,  46,  43,  54,  56,  46,  54,  57,  54,  71,  48,
    40,  64,  51,  39,  40,  61,  66,  49,  65,  52,  46,  61,  72,  71,
    40,  69,  64,  56,  49,  54,  53,  66,  67,  40,  46,  69,  40,  41,
    57,  58,  57,  37,  55,  62,  64,  40,  50,  46,  53,  52,  45,  56,
    45,  54,  56,  41,  54,  72,  56,  47,  49,  60,  54,  55,  33,  49,
    43,  50,  52,  48,  58,  43,  41,  43,  46,  44,  43,  61,  40,  49,
    56,  61,  50,  51,  42,  67,  53,  50,  51,  72,  48,  40,  53,  39,
    63,  51,  45,  39,  42,  62,  44,  65,  63,  54,  45,  60,  49,  48,
    57,  55,  66,  64,  55,  42,  56,  53,  41,  42,  53,  42,  60,  52,
    38,  57,  58,  65]

\>vhon := Dsmp[,5]',


    [0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0,  0,  0,
    1,  0,  0,  1,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  1,
    0,  1,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0,
    1,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
    1,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0,  0,  0,
    1,  0,  1,  0,  0,  1,  1,  1,  0,  1,  0,  0,  0,  0,  0,  0,  1,  0,
    0,  1,  0,  0,  0,  1,  1,  0,  0,  1,  0,  0,  0,  0,  0,  0,  1,  0,
    0,  0,  0,  0,  0,  1,  1,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  0,
    0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  1,  1,  0,
    1,  1,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1,
    1,  0,  1,  1,  1,  1,  0,  0,  1,  0,  0,  0,  0,  0,  1,  0,  0,  0,
    1,  1]

Langkah 2 (a): Uji-t Satu Sampel untuk skor matematika terhadap mu0 = 50:


\>mmath := mean(vmath),


    52.645

\>sdmath := dev(vmath),


    9.3684

\>nmath := cols(vmath),


    200

\>pval1samp := ttest(mmath, sdmath, nmath, 50),


    4.5919e-05

Langkah 3 (b): Perbandingan skor menulis (write) berdasarkan jenis kelamin:


\>writelaki := vwrite[nonzeros(vfem == 0)],


    [52,  33,  44,  52,  52,  59,  46,  57,  55,  46,  65,  60,  63,  57,
    49,  52,  57,  65,  39,  49,  63,  40,  52,  44,  37,  65,  57,  38,
    44,  31,  52,  67,  41,  59,  65,  54,  62,  31,  31,  47,  59,  54,
    41,  65,  59,  40,  59,  59,  54,  61,  33,  44,  59,  62,  39,  37,
    39,  57,  49,  46,  62,  44,  33,  42,  41,  54,  39,  43,  33,  44,
    54,  67,  59,  45,  40,  61,  59,  36,  41,  59,  49,  59,  65,  41,
    62,  41,  49,  31,  49,  62,  49]

\>writepr := vwrite[nonzeros(vfem == 1)],


    [59,  62,  44,  44,  62,  65,  65,  44,  63,  60,  59,  46,  52,  59,
    54,  62,  35,  54,  65,  52,  50,  59,  65,  61,  44,  54,  67,  57,
    47,  54,  52,  52,  46,  62,  57,  41,  53,  49,  35,  59,  65,  62,
    54,  59,  63,  59,  52,  41,  49,  46,  54,  42,  57,  59,  52,  62,
    52,  41,  55,  37,  54,  57,  54,  62,  59,  55,  57,  39,  67,  62,
    50,  61,  62,  59,  44,  59,  54,  62,  60,  57,  46,  36,  59,  49,
    60,  67,  54,  52,  65,  62,  49,  67,  65,  67,  65,  54,  44,  62,
    46,  54,  57,  52,  59,  65,  59,  46,  41,  62,  65]

\>mean(writelaki), mean(writepr),


    50.121
    54.991

\>pvalt2 := tcomparedata(writelaki, writepr),


    0.00016982

\>pvalmw := ranktest(writelaki, writepr),


    0.00044912

Langkah 4 (c): Perbandingan skor matematika berdasarkan status kelas unggulan:


\>mathreg := vmath[nonzeros(vhon == 0)],


    [41,  53,  54,  47,  57,  51,  42,  45,  54,  52,  51,  71,  50,  43,
    51,  60,  57,  35,  45,  57,  45,  46,  57,  49,  49,  57,  64,  57,
    50,  75,  44,  40,  41,  62,  57,  43,  63,  39,  70,  63,  59,  38,
    61,  49,  44,  42,  39,  55,  52,  45,  39,  41,  50,  40,  60,  47,
    59,  49,  46,  58,  58,  46,  43,  56,  46,  54,  57,  54,  71,  40,
    51,  39,  40,  61,  49,  52,  46,  40,  64,  56,  49,  54,  53,  66,
    40,  46,  40,  41,  57,  37,  55,  64,  40,  50,  46,  53,  52,  56,
    45,  54,  56,  41,  54,  47,  49,  54,  55,  33,  49,  43,  50,  52,
    48,  58,  43,  43,  46,  44,  43,  61,  40,  49,  61,  50,  51,  42,
    50,  48,  40,  53,  39,  51,  45,  39,  42,  62,  44,  65,  54,  45,
    48,  55,  42,  53,  41,  42,  53,  42,  52,  38,  57]

\>mathhon := vmath[nonzeros(vhon == 1)],


    [51,  57,  62,  75,  66,  63,  58,  68,  48,  61,  73,  61,  71,  54,
    48,  64,  66,  65,  61,  72,  71,  69,  67,  69,  58,  57,  62,  45,
    72,  56,  60,  41,  56,  67,  53,  51,  72,  63,  63,  60,  49,  57,
    55,  66,  64,  56,  60,  58,  65]

\>mean(mathreg), mean(mathhon),


    49.954
    60.939

\>pvalhon := tcomparedata(mathreg, mathhon),


    0

Visualisasi Boxplot untuk masing-masing kelompok perbandingan:


\>figure(2,2); ...  
\>   figure(1); boxplot(writelaki, ["Write Laki-laki"]); ...  
\>   figure(2); boxplot(writepr, ["Write Perempuan"]); ...  
\>   figure(3); boxplot(mathreg, ["Math Reguler"]); ...  
\>   figure(4); boxplot(mathhon, ["Math Unggulan"]); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-049.png](images/EMT4Statistika_Terjemahan.en-049.png)

=========================================================================================


## 4. Landasan Teori Analisis Korelasi dan Regresi Linear Sederhana

=========================================================================================


Koefisien korelasi Pearson (r) mengukur kekuatan hubungan linear antara dua
variabel kuantitatif, sedangkan model regresi linear sederhana memprediksi Y
melalui persamaan:


---

Contoh Soal 4.1: Analisis Korelasi dan Regresi Skor Akademik (Dataset sample.csv)


---

Soal:
Menggunakan data 200 siswa pada sample.csv:
(a) Hitung korelasi Pearson dan Spearman antara skor membaca (read), menulis
    (write), dan matematika (math), serta tampilkan matriks diagram pencar.
(b) Bentuk model regresi linear sederhana Y (math) terhadap X (read), lalu
    hitung koefisien determinasi R^2 dan galat baku estimasi (RMSE).


Penyelesaian di EMT:
Langkah 1 (a): Korelasi Pearson dan Spearman antar-mata pelajaran:


\>correl(vread, vwrite), correl(vread, vmath), correl(vwrite, vmath),


    0.59678
    0.66228
    0.61745

\>rankcorrel(vread, vwrite), rankcorrel(vread, vmath), rankcorrel(vwrite, vmath),


    0.61675
    0.66313
    0.64394

\>skormat := Dsmp[,2:4],


    Real 200 x 3 matrix
    
           57        52        41 
           68        59        53 
           44        33        54 
           63        44        47 
           47        52        57 
           44        52        51 
           50        59        42 
           34        46        45 
           63        57        54 
           57        55        52 
           60        46        51 
           57        65        51 
           73        60        71 
           54        63        57 
           45        57        50 
           42        49        43 
           47        52        51 
           57        57        60 
           68        65        62 
           55        39        57 
        ...

\>scatterplots(skormat', ["Membaca (read)", "Menulis (write)", "Matematika (math)"]):


![images/EMT4Statistika_Terjemahan.en-050.png](images/EMT4Statistika_Terjemahan.en-050.png)

Langkah 2 (b): Regresi linear Y (math) terhadap X (read) dengan polyfit():


\>koefreg := polyfit(vread, vmath, 1),


    [21.038,  0.60515]

\>b0 := koefreg[1], b1 := koefreg[2],


    21.038
    0.60515

\>yhat := evalpoly(vread, koefreg),


    [55.532,  62.188,  47.665,  59.162,  49.48,  47.665,  51.296,  41.613,
    59.162,  55.532,  57.347,  55.532,  65.214,  53.716,  48.27,  46.454,
    49.48,  55.532,  62.188,  54.321,  59.162,  59.162,  51.296,  57.347,
    43.429,  41.613,  60.373,  49.48,  47.665,  52.506,  46.454,  67.029,
    60.373,  46.454,  52.506,  57.347,  62.188,  60.373,  49.48,  44.639,
    49.48,  54.321,  52.506,  46.454,  60.373,  54.321,  51.296,  60.373,
    49.48,  55.532,  53.111,  44.639,  47.665,  59.162,  65.214,  44.639,
    43.429,  46.454,  59.162,  50.085,  51.296,  49.48,  47.665,  41.613,
    51.296,  47.665,  57.347,  49.48,  59.162,  51.296,  47.665,  57.347,
    65.214,  62.188,  54.321,  49.48,  54.321,  62.188,  39.798,  49.48,
    59.162,  42.823,  62.188,  59.162,  54.321,  54.321,  52.506,  41.613,
    51.296,  54.321,  52.506,  59.162,  62.188,  44.639,  47.665,  51.296,
    64.004,  59.162,  41.613,  59.162,  62.188,  49.48,  49.48,  59.162,
    52.506,  54.321,  57.347,  42.218,  49.48,  64.004,  55.532,  47.665,
    60.373,  62.188,  65.214,  42.823,  47.059,  65.214,  52.506,  45.849,
    57.347,  51.296,  51.296,  49.48,  49.48,  54.321,  51.296,  44.639,
    51.296,  41.613,  55.532,  55.532,  62.188,  46.454,  57.952,  67.029,
    49.48,  48.875,  44.639,  52.506,  37.982,  46.454,  49.48,  49.48,
    52.506,  49.48,  51.296,  47.665,  49.48,  48.27,  49.48,  60.373,
    47.059,  49.48,  55.532,  62.188,  52.506,  46.454,  46.454,  60.978,
     ... ]

\>resid := vmath - yhat,


    [-14.532,  -9.1882,  6.3354,  -12.162,  7.5199,  3.3354,  -9.2955,
    3.3868,  -5.1624,  -3.5316,  -6.347,  -4.5316,  5.7861,  3.2839,
    1.7302,  -3.4543,  1.5199,  4.4684,  -0.18817,  2.6787,  -24.162,
    15.838,  -6.2955,  -0.34699,  1.5714,  4.3868,  5.6273,  7.5199,
    1.3354,  -3.5058,  10.546,  -3.0294,  2.6273,  10.546,  -2.5058,
    0.65301,  12.812,  7.6273,  -5.4801,  -4.6389,  -8.4801,  7.6787,
    4.4942,  -3.4543,  -12.373,  8.6787,  -12.296,  9.6273,  13.52,
    3.4684,  7.889,  -6.6389,  13.335,  -10.162,  7.7861,  -0.6389,
    -1.4286,  -7.4543,  -4.1624,  1.9148,  -6.2955,  11.52,  -8.6646,
    -0.61317,  -1.2955,  -7.6646,  2.653,  -2.4801,  -0.16244,  -2.2955,
    -1.6646,  0.65301,  5.7861,  -4.1882,  -8.3213,  -6.4801,  -0.32126,
    -6.1882,  6.2023,  4.5199,  -2.1624,  11.177,  8.8118,  -11.162,
    -14.321,  9.6787,  -1.5058,  -2.6132,  -11.296,  6.6787,  13.494,
    -10.162,  2.8118,  7.3611,  -1.6646,  9.7045,  7.9964,  11.838,
    -1.6132,  9.8376,  1.8118,  6.5199,  -0.48008,  -5.1624,  0.49418,
    11.679,  9.653,  -2.2183,  -3.4801,  4.9964,  -15.532,  -6.6646,
    -3.3727,  -4.1882,  -8.2139,  -5.8235,  7.9405,  -3.2139,  11.494,
    -5.8492,  -7.347,  -5.2955,  1.7045,  2.5199,  -4.4801,  1.6787,
    -6.2955,  9.3611,  4.7045,  -0.61317,  -1.5316,  16.468,  -6.1882,
    0.54566,  -8.9521,  -7.0294,  4.5199,  6.1251,  -11.639,  -3.5058,
     ... ]

\>sst := sum((vmath - mean(vmath))^2),


    17466

\>sse := sum(resid^2),


    9805

\>rsq := 1 - (sse / sst),


    0.43861

\>rmse := sqrt(sse / nmath),


    7.0018

Visualisasi garis regresi linear dan plot sisaan (residual plot):


\>figure(1,2); ...  
\>   figure(1); plot2d(vread, vmath, \>points, style="o", xl="Skor Membaca (read)", yl="Skor Matematika (math)"); ...  
\>     plot2d("evalpoly(x, koefreg)", color=red, thickness=2, \>add); ...  
\>   figure(2); plot2d(yhat, resid, \>points, style="x", color=blue, xl="Nilai Prediksi (yhat)", yl="Sisaan (e)"); ...  
\>     plot2d([min(yhat), max(yhat)], [0, 0], color=red, style="--", \>add); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-051.png](images/EMT4Statistika_Terjemahan.en-051.png)

=========================================================================================


## 5. Simulasi Monte Carlo dan Teorema Limit Pusat (Central Limit Theorem)

=========================================================================================


Teorema Limit Pusat menyatakan bahwa distribusi rata-rata sampel berukuran n
dari populasi berdistribusi apa pun (termasuk eksponensial) akan mendekati
distribusi normal N(mu, sigma^2 / n) seiring bertambahnya ukuran sampel n.


---

Contoh Soal 5.1: Demonstrasi Empiris Teorema Limit Pusat pada Distribusi Eksponensial


---

Soal:
Lakukan simulasi Monte Carlo sebanyak M = 800 replikasi dari distribusi
eksponensial dengan rata-rata mu = 2 (sigma = 2) untuk ukuran sampel n = 2,
n = 10, dan n = 30 guna membuktikan konvergensi menuju kurva normal!


Penyelesaian di EMT:


\>Mrep := 800, muexp := 2, sdexp := 2,


    800
    2
    2

\>S2 := mean(randexponential(Mrep, 2, muexp))',


    [2.2922,  1.5024,  2.9221,  0.22301,  1.4909,  0.49648,  1.463,
    1.3937,  4.4562,  0.7113,  1.2692,  1.1623,  2.5144,  1.0511,  2.9197,
    0.33994,  5.4226,  0.43727,  3.1467,  0.88539,  4.5383,  0.2511,
    5.225,  1.5335,  1.9048,  0.82728,  2.0255,  0.73973,  0.60273,
    0.44437,  1.338,  3.1177,  0.29506,  1.5969,  0.64026,  0.24833,
    1.3294,  3.288,  2.8314,  0.14758,  1.2803,  0.91788,  1.3545,
    0.49113,  6.431,  2.5096,  1.0763,  1.514,  2.0661,  3.5795,  2.9302,
    4.0229,  2.426,  0.67782,  0.71339,  3.0592,  2.266,  1.3796,  2.3106,
    0.79079,  1.4017,  1.5008,  0.85093,  0.71471,  2.6673,  3.9709,
    1.7954,  0.60348,  0.90704,  2.1959,  0.99295,  3.2824,  1.4171,
    2.1389,  1.4898,  0.87852,  0.88283,  1.5809,  4.0761,  0.57509,
    3.0158,  4.307,  2.0824,  0.20875,  1.706,  5.084,  9.2179,  1.5866,
    2.3147,  0.72036,  1.1277,  0.48975,  0.86665,  2.088,  3.559,
    0.8116,  2.2084,  6.0351,  0.96631,  0.51821,  1.6768,  1.1617,
    0.15578,  1.0323,  7.2026,  1.3897,  2.1878,  0.83304,  1.4537,
    3.1268,  0.42229,  1.6869,  2.2975,  1.0664,  0.38399,  1.6391,
    1.3661,  2.4656,  2.3474,  1.4528,  2.7704,  2.8044,  0.8743,  2.8015,
    0.53106,  1.5879,  0.65323,  2.3671,  0.54531,  3.1931,  1.0745,
    0.088542,  0.88494,  8.0697,  1.7216,  0.31217,  1.1995,  4.3676,
    0.44706,  0.87198,  1.0938,  1.47,  1.2849,  2.1998,  0.792,  8.3226,
     ... ]

\>S10 := mean(randexponential(Mrep, 10, muexp))',


    [2.6894,  3.2045,  2.7603,  1.7005,  2.6379,  3.2651,  1.6272,  1.9979,
    1.7312,  1.0599,  1.9064,  1.7972,  1.1441,  2.5229,  2.1522,  2.8725,
    1.683,  1.2997,  2.1685,  2.0632,  2.3293,  3.1006,  3.2425,  2.5066,
    1.1168,  1.6688,  3.04,  2.0262,  1.2516,  3.0084,  2.4335,  1.8881,
    1.3641,  1.6615,  1.6924,  1.8531,  1.1921,  1.2679,  2.1791,  1.7526,
    1.5986,  1.5261,  1.2736,  1.8568,  2.6095,  0.95801,  2.6729,  1.34,
    1.7622,  1.9913,  2.0348,  1.3914,  1.9704,  1.5327,  3.1547,  1.8927,
    1.1378,  1.5364,  3.2944,  2.6616,  1.922,  1.3363,  2.5872,  2.5579,
    1.2677,  2.7465,  1.5954,  2.3279,  1.844,  1.2156,  1.6114,  2.5167,
    2.1991,  1.1999,  1.8564,  3.0069,  1.0363,  1.4756,  2.7222,  1.8695,
    2.2548,  1.2173,  1.331,  1.3836,  2.936,  1.6854,  1.5161,  1.3722,
    1.1552,  2.7552,  1.9116,  3.2499,  2.1407,  1.7751,  1.6779,  1.3206,
    1.4542,  2.5494,  1.2921,  1.7236,  2.4293,  2.4618,  2.6455,  2.2367,
    1.2099,  1.9098,  1.8442,  1.0607,  2.6364,  3.0895,  2.0222,  1.3886,
    0.97646,  1.7881,  2.5118,  2.0707,  3.3966,  2.0249,  2.1962,
    1.5574,  2.0982,  1.9797,  2.4655,  1.6737,  0.80115,  2.6468,
    2.4289,  3.3697,  1.3552,  1.0875,  1.9483,  3.0396,  1.7906,  1.8145,
    1.6583,  2.4564,  1.9059,  3.3599,  1.3629,  1.8262,  2.37,  1.0382,
    1.7796,  1.779,  1.809,  1.428,  4.0137,  2.1685,  1.8681,  2.2692,
    1.0034,  0.93166,  1.5259,  2.8532,  1.4616,  3.7299,  2.1118,
     ... ]

\>S30 := mean(randexponential(Mrep, 30, muexp))',


    [2.5431,  2.5861,  1.4535,  2.8135,  1.8747,  1.7585,  1.9173,  2.0509,
    1.7744,  2.3471,  1.7889,  2.0929,  1.7431,  2.4773,  2.252,  1.848,
    2.0274,  0.97693,  2.2641,  2.466,  2.2626,  1.785,  1.8899,  2.2922,
    1.8901,  2.0217,  2.2244,  2.0783,  2.4778,  1.543,  2.6557,  1.6812,
    2.7095,  1.7147,  1.3878,  2.2368,  1.5931,  1.713,  2.4871,  1.5066,
    1.9719,  2.1218,  2.1516,  1.6463,  1.5474,  2.2036,  1.6151,  1.6323,
    1.4261,  1.9166,  2.2266,  2.1878,  1.7413,  1.8696,  1.9056,  2.6481,
    2.3626,  2.0665,  1.7203,  1.5084,  1.3758,  2.3192,  2.3195,  2.149,
    2.0606,  1.8767,  1.1451,  1.6497,  1.7033,  2.3887,  1.8077,  1.8938,
    1.8354,  1.8731,  2.0022,  2.2717,  2.7421,  1.6555,  1.9655,  2.2616,
    1.8061,  1.6355,  1.7401,  2.8517,  2.1869,  2.0623,  2.0781,  1.9606,
    1.6285,  1.6105,  1.9331,  1.6074,  1.8457,  1.8013,  1.9096,  2.1001,
    1.9235,  1.3369,  1.5742,  2.1731,  1.9312,  1.8718,  2.034,  1.8444,
    1.9342,  1.3666,  2.0213,  2.3992,  1.7121,  1.6954,  1.4288,  1.4627,
    2.2983,  1.754,  1.7577,  2.6427,  1.6426,  2.9783,  2.6411,  1.7758,
    1.7811,  1.8903,  2.3418,  1.5425,  1.4193,  1.7732,  2.3644,  1.4263,
    1.7633,  1.912,  1.4098,  2.271,  2.2187,  2.748,  2.3415,  1.4798,
    2.3409,  1.9952,  2.8907,  2.4749,  1.7939,  2.3728,  2.1505,  1.7609,
    1.8512,  2.1935,  1.8195,  2.0156,  2.7252,  1.4471,  2.7279,  2.3988,
    3.0977,  2.044,  2.0248,  1.6497,  1.7179,  1.9324,  1.9574,  1.696,
     ... ]

\>teorisd := [sdexp/sqrt(2), sdexp/sqrt(10), sdexp/sqrt(30)],


    [1.4142,  0.63246,  0.36515]

\>empirsd := [dev(S2), dev(S10), dev(S30)],


    [1.4745,  0.64389,  0.3698]

\>empirmn := [mean(S2), mean(S10), mean(S30)],


    [2.0248,  2.0134,  1.991]

\>writetable(empirmn' | empirsd' | teorisd', labr=["n = 2", "n = 10", "n = 30"], labc=["Mean Empiris", "SD Empiris", "SD Teoretis"], wc=15, dc=4),


                      Mean Empiris     SD Empiris    SD Teoretis
              n = 2         2.0248         1.4745         1.4142
             n = 10         2.0134         0.6439         0.6325
             n = 30          1.991         0.3698         0.3651

\>figure(1,3); ...  
\>   figure(1); plot2d(S2, distribution=15, style="\\/"); ...  
\>     plot2d("qnormal(x, muexp, sdexp/sqrt(2))", color=red, thickness=2, \>add); ...  
\>   figure(2); plot2d(S10, distribution=15, style="\\/"); ...  
\>     plot2d("qnormal(x, muexp, sdexp/sqrt(10))", color=red, thickness=2, \>add); ...  
\>   figure(3); plot2d(S30, distribution=15, style="\\/"); ...  
\>     plot2d("qnormal(x, muexp, sdexp/sqrt(30))", color=red, thickness=2, \>add); ...  
\>   figure(0):


![images/EMT4Statistika_Terjemahan.en-052.png](images/EMT4Statistika_Terjemahan.en-052.png)

