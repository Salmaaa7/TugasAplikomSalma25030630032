# PENYELESAIAN MASALAH-MASALAH ALJABAR (OPERASI BENTUK ALJABAR)
Nama : Salma Fitri Bakhitoh


NIM : 25030630032


## PENDAHULUAN 

Aljabar merupakan salah satu cabang matematika yang mempelajari
bilangan, simbol, variabel, dan hubungan di antara semuanya. Dalam
aljabar, huruf digunakan untuk mewakili bilangan yang belum diketahui
atau bilangan yang dapat berubah. Penggunaan simbol membuat suatu
hubungan matematika dapat dinyatakan secara umum dan dapat diterapkan
pada banyak keadaan.


Operasi bentuk aljabar meliputi penjumlahan, pengurangan, perkalian,
pembagian, perpangkatan, penyederhanaan, dan pemfaktoran. Setiap
operasi memiliki aturan yang perlu dipahami agar hasil perhitungan
benar. Kesalahan dalam mengelompokkan suku sejenis, menerapkan sifat
distributif, atau menggunakan aturan tanda dapat menyebabkan hasil
yang keliru.


Euler Math Toolbox (EMT) dapat membantu menyelesaikan berbagai
persoalan aljabar melalui kemampuan komputasi simbolik yang
terintegrasi dengan Maxima. Perintah simbolik memungkinkan pengguna
mengembangkan, menyederhanakan, memfaktorkan, dan menyelesaikan
ekspresi atau persamaan. Dalam rangkuman ini, setiap konsep disertai
contoh soal, langkah penyelesaian, perintah EMT, serta penjelasan
hasil.


Tujuan penggunaan EMT bukan sekadar memperoleh jawaban secara cepat.
Pengguna tetap perlu memahami konsep dan langkah aljabarnya. Oleh
karena itu, hasil yang ditampilkan EMT dibandingkan dengan aturan
matematika yang mendasarinya.


\>1+1


    2

## 1. PENGERTIAN BENTUK ALJABAR 

Bentuk aljabar adalah bentuk matematika yang memuat konstanta,
variabel, koefisien, dan operasi aljabar. Variabel adalah lambang yang
mewakili suatu bilangan, biasanya ditulis menggunakan huruf seperti x,
y, a, atau b. Konstanta adalah bilangan tetap yang tidak memuat
variabel. Koefisien adalah bilangan yang mengalikan variabel.


Sebagai contoh, pada bentuk 5x + 7, bilangan 5 merupakan koefisien
dari x, x merupakan variabel, dan 7 merupakan konstanta. Bentuk
aljabar dapat terdiri atas satu suku atau beberapa suku. Suku-suku
dipisahkan oleh tanda tambah atau kurang.


Dalam EMT, bentuk aljabar yang memuat variabel dapat diolah secara
simbolik dengan mengawali perintah Maxima menggunakan tanda ::.
Perintah expand digunakan untuk mengembangkan bentuk perkalian,
sedangkan factor digunakan untuk memfaktorkan bentuk aljabar.


\>:: expand(5\*x+7)


    
                                   5 x + 7
    

\>:: factor(5\*x+7)


    
                                   5 x + 7
    

## 2. UNSUR-UNSUR BENTUK ALJABAR 

Unsur pertama adalah variabel, yaitu simbol yang nilainya dapat
berubah. Unsur kedua adalah koefisien, yaitu faktor bilangan pada
suatu suku yang memuat variabel. Unsur ketiga adalah konstanta, yaitu
suku yang nilainya tetap. Unsur keempat adalah suku, yaitu bagian
bentuk aljabar yang dipisahkan oleh operasi penjumlahan atau
pengurangan.


Pada bentuk 4x^2 - 3x + 9 terdapat tiga suku, yaitu 4x^2, -3x, dan 9.
Koefisien dari x^2 adalah 4, koefisien dari x adalah -3, dan konstanta
adalah 9. Pangkat tertinggi variabel x adalah 2, sehingga bentuk
tersebut merupakan polinom berderajat dua.


\>:: expand(4\*x^2-3\*x+9)


    
                                   2
                                4 x  - 3 x + 9
    

\>:: coeff(4\*x^2-3\*x+9,x,2)


    
                                      4
    

\>:: coeff(4\*x^2-3\*x+9,x,1)


    
                                     - 3
    

## 3. SUKU SEJENIS DAN SUKU TIDAK SEJENIS 

Suku sejenis adalah suku-suku yang memiliki variabel dan pangkat
variabel yang sama. Koefisiennya boleh berbeda. Contohnya 3x dan 7x
merupakan suku sejenis, begitu pula 2a^2 dan -5a^2. Suku 3x dan 3x^2
bukan suku sejenis karena pangkat variabelnya berbeda.


Suku sejenis dapat dijumlahkan atau dikurangkan dengan mengoperasikan
koefisiennya, sedangkan bagian variabel tetap. Sebagai contoh, 3x + 7x
= 10x. Namun, 3x + 7x^2 tidak dapat digabungkan menjadi satu suku.


\>:: expand(3\*x+7\*x)


    
                                     10 x
    

\>:: expand(8\*a^2-5\*a^2+2\*a^2)


    
                                        2
                                     5 a
    

\>:: expand(3\*x+7\*x^2)


    
                                     2
                                  7 x  + 3 x
    

## 4. PENJUMLAHAN BENTUK ALJABAR 

Penjumlahan bentuk aljabar dilakukan dengan menggabungkan suku-suku
sejenis. Koefisien dari variabel yang sama dijumlahkan, sedangkan
variabel dan pangkatnya dipertahankan. Jika terdapat suku tidak
sejenis, suku tersebut tetap ditulis secara terpisah.


Contoh: (3x + 5) + (2x + 7). Kelompokkan suku yang memuat x dan
konstanta. Hasilnya adalah (3x + 2x) + (5 + 7) = 5x + 12. Tanda kurung
dapat dihilangkan karena seluruh suku dijumlahkan.


\>:: expand((3\*x+5)+(2\*x+7))


    
                                   5 x + 12
    

\>:: expand((4\*a^2+3\*a-8)+(2\*a^2-5\*a+6))


    
                                   2
                                6 a  - 2 a - 2
    

\>:: expand((7\*x^3-2\*x+1)+(3\*x^3+5\*x-9))


    
                                   3
                               10 x  + 3 x - 8
    

## 5. LATIHAN PENJUMLAHAN BENTUK ALJABAR

Soal 1. Sederhanakan (5x + 3) + (4x + 8). Koefisien x dijumlahkan,
yaitu 5 + 4, sedangkan konstanta dijumlahkan, yaitu 3 + 8.


Soal 2. Sederhanakan (3a^2 + 4a - 7) + (5a^2 - 2a + 9). Kelompokkan
suku kuadrat, suku linear, dan konstanta.


Soal 3. Sederhanakan (2x^3 + 3x^2 - x + 4) + (5x^3 - x^2 + 6x - 10).
Gabungkan suku dengan pangkat sama.


Soal 4. Sederhanakan (6p^2 - 4p + 1) + (-2p^2 + 7p - 5). Perhatikan
tanda negatif pada suku-suku di suku kedua.


\>:: expand((5\*x+3)+(4\*x+8))


    
                                   9 x + 11
    

\>:: expand((3\*a^2+4\*a-7)+(5\*a^2-2\*a+9))


    
                                   2
                                8 a  + 2 a + 2
    

\>:: expand((2\*x^3+3\*x^2-x+4)+(5\*x^3-x^2+6\*x-10))


    
                               3      2
                            7 x  + 2 x  + 5 x - 6
    

\>:: expand((6\*p^2-4\*p+1)+(-2\*p^2+7\*p-5))


    
                                   2
                                4 p  + 3 p - 4
    

## 6. PENGURANGAN BENTUK ALJABAR 

Pengurangan bentuk aljabar dilakukan dengan mengubah tanda setiap suku
pada bentuk yang dikurangkan, kemudian menggabungkan suku-suku
sejenis. Prinsip ini sama dengan mengurangkan suatu bilangan dengan
bilangan lain menggunakan lawan tambahnya.


Contoh: (7x + 9) - (3x + 4). Tanda kurung kedua dibuka dengan mengubah
tanda menjadi 7x + 9 - 3x - 4. Selanjutnya diperoleh 4x + 5. Kesalahan
yang sering terjadi adalah hanya mengurangi suku pertama dan lupa
mengubah tanda suku berikutnya.


\>:: expand((7\*x+9)-(3\*x+4))


    
                                   4 x + 5
    

\>:: expand((8\*a^2+5\*a-6)-(3\*a^2-2\*a+4))


    
                                  2
                               5 a  + 7 a - 10
    

\>:: expand((5\*x^3-2\*x^2+7\*x-1)-(2\*x^3+4\*x^2-3\*x+6))


    
                               3      2
                            3 x  - 6 x  + 10 x - 7
    

## 7. LATIHAN PENGURANGAN BENTUK ALJABAR 

Soal 1. Sederhanakan (9x + 12) - (4x + 5). Kurangkan koefisien x dan
konstanta setelah membuka tanda kurung.


Soal 2. Sederhanakan (7a^2 - 3a + 8) - (2a^2 + 5a - 4). Perhatikan
bahwa tanda pada suku kedua berubah ketika tanda kurung dibuka.


Soal 3. Sederhanakan (6m^3 + 2m^2 - 5m + 9) - (m^3 - 4m^2 + 3m - 2).


Soal 4. Sederhanakan (4x^2 - 7x + 2) - (-3x^2 + 2x - 6).


\>:: expand((9\*x+12)-(4\*x+5))


    
                                   5 x + 7
    

\>:: expand((7\*a^2-3\*a+8)-(2\*a^2+5\*a-4))


    
                                  2
                               5 a  - 8 a + 12
    

\>:: expand((6\*m^3+2\*m^2-5\*m+9)-(m^3-4\*m^2+3\*m-2))


    
                               3      2
                            5 m  + 6 m  - 8 m + 11
    

\>:: expand((4\*x^2-7\*x+2)-(-3\*x^2+2\*x-6))


    
                                   2
                                7 x  - 9 x + 8
    

## 8. PERKALIAN BENTUK ALJABAR 

Perkalian bentuk aljabar menggunakan sifat distributif, yaitu
a(b+c)=ab+ac. Setiap suku pada bentuk pertama dikalikan dengan setiap
suku pada bentuk kedua. Setelah perkalian dilakukan, suku-suku sejenis
dapat digabungkan.


Contoh: 3x(2x + 5). Bilangan 3x dikalikan dengan 2x dan 5 sehingga
diperoleh 6x^2 + 15x. Pada perkalian variabel dengan basis sama,
pangkat dijumlahkan, misalnya x^2 dikalikan x^3 menghasilkan x^5.


\>:: expand(3\*x\*(2\*x+5))


    
                                    2
                                 6 x  + 15 x
    

\>:: expand(2\*a\*(4\*a^2-3\*a+6))


    
                                 3      2
                              8 a  - 6 a  + 12 a
    

\>:: expand(x^2\*x^3)


    
                                       5
                                      x
    

\>:: expand(4\*x^2\*(3\*x^3-2\*x+1))


    
                                 5      3      2
                             12 x  - 8 x  + 4 x
    

## 9. PERKALIAN DUA SUKU DUA 

Perkalian dua bentuk yang masing-masing terdiri atas dua suku sering
disebut perkalian binomial. Setiap suku pada bentuk pertama dikalikan
dengan kedua suku pada bentuk kedua. Hasil akhirnya disederhanakan
dengan menggabungkan suku sejenis.


Contoh: (x+2)(x+3). Perkalian menghasilkan x^2 + 3x + 2x + 6. Setelah
suku sejenis digabungkan, diperoleh x^2 + 5x + 6. Cara ini dapat
diperiksa dengan perintah expand pada EMT.


\>:: expand((x+2)\*(x+3))


    
                                  2
                                 x  + 5 x + 6
    

\>:: expand((x+4)\*(x+5))


    
                                 2
                                x  + 9 x + 20
    

\>:: expand((2\*x+3)\*(x+6))


    
                                  2
                               2 x  + 15 x + 18
    

\>:: expand((3\*a-2)\*(2\*a+5))


    
                                  2
                               6 a  + 11 a - 10
    

## 10. PERKALIAN POLINOM 

Polinom adalah bentuk aljabar yang terdiri atas suku-suku dengan
pangkat variabel bilangan bulat tidak negatif. Perkalian polinom
dilakukan dengan mengalikan setiap suku dari polinom pertama dengan
setiap suku polinom kedua.


Setelah semua perkalian dilakukan, hasilnya disusun menurut pangkat
variabel dan suku sejenis digabungkan. Pada polinom berderajat dua
yang dikalikan dengan polinom berderajat dua, hasil tertinggi dapat
berderajat empat.


\>:: expand((x^2+2\*x+1)\*(x+3))


    
                              3      2
                             x  + 5 x  + 7 x + 3
    

\>:: expand((2\*x^2-x+4)\*(x^2+3\*x-2))


    
                           4      3      2
                        2 x  + 5 x  - 3 x  + 14 x - 8
    

\>:: expand((a^2-3\*a+2)\*(a^2+a+5))


    
                          4      3      2
                         a  - 2 a  + 4 a  - 13 a + 10
    

\>:: expand((x^3-2\*x+1)\*(x^2+x-4))


    
                         5    4      3    2
                        x  + x  - 6 x  - x  + 9 x - 4
    

## 11. SIFAT DISTRIBUTIF 

Sifat distributif menghubungkan operasi perkalian dengan penjumlahan
atau pengurangan. Bentuk a(b+c) setara dengan ab+ac, sedangkan a(b-c)
setara dengan ab-ac. Sifat ini menjadi dasar dalam membuka tanda
kurung dan mengembangkan bentuk aljabar.


Sifat distributif juga berlaku apabila terdapat lebih dari dua suku di
dalam tanda kurung. Setiap suku di luar kurung harus dikalikan dengan
seluruh suku di dalam kurung. Jika terdapat dua tanda kurung, lakukan
perkalian secara bertahap.


\>:: expand(5\*(2\*x+7))


    
                                  10 x + 35
    

\>:: expand(-3\*(4\*x-5))


    
                                  15 - 12 x
    

\>:: expand(2\*x\*(3\*x^2-4\*x+8))


    
                                 3      2
                              6 x  - 8 x  + 16 x
    

\>:: expand((x+1)\*(x^2+2\*x+3))


    
                              3      2
                             x  + 3 x  + 5 x + 3
    

## 12. PERKALIAN BENTUK KHUSUS 

Beberapa perkalian aljabar memiliki pola khusus sehingga dapat
diselesaikan dengan rumus identitas. Bentuk kuadrat jumlah dua suku
adalah (a+b)^2 = a^2+2ab+b^2. Bentuk kuadrat selisih adalah (a-b)^2 =
a^2-2ab+b^2. Selisih dua kuadrat adalah (a+b)(a-b)=a^2-b^2.


Rumus tersebut dapat mempercepat perhitungan, tetapi pengguna tetap
harus memahami asalnya dari perkalian distributif. EMT dapat
mengembangkan bentuk khusus untuk memeriksa kesesuaian hasil.


\>:: expand((x+5)^2)


    
                                 2
                                x  + 10 x + 25
    

\>:: expand((x-7)^2)


    
                                 2
                                x  - 14 x + 49
    

\>:: expand((2\*x+3)^2)


    
                                  2
                               4 x  + 12 x + 9
    

\>:: expand((3\*a-4\*b)^2)


    
                                2               2
                            16 b  - 24 a b + 9 a
    

\>:: expand((x+6)\*(x-6))


    
                                    2
                                   x  - 36
    

## 13. LATIHAN PERKALIAN BENTUK ALJABAR 

Soal 1. Kembangkan 4x(3x-2).


Soal 2. Kembangkan (x+8)(x+2).


Soal 3. Kembangkan (2x-5)(x+4).


Soal 4. Kembangkan (3a+2)(a-6).


Soal 5. Kembangkan (x^2+2x+3)(x-1).


Soal 6. Kembangkan (2x^2-3x+1)(x^2+2).


Soal 7. Kembangkan (5y-2)^2.


Soal 8. Kembangkan (4p+3q)(4p-3q).


\>:: expand(4\*x\*(3\*x-2))


    
                                     2
                                 12 x  - 8 x
    

\>:: expand((x+8)\*(x+2))


    
                                 2
                                x  + 10 x + 16
    

\>:: expand((2\*x-5)\*(x+4))


    
                                  2
                               2 x  + 3 x - 20
    

\>:: expand((3\*a+2)\*(a-6))


    
                                  2
                               3 a  - 16 a - 12
    

\>:: expand((x^2+2\*x+3)\*(x-1))


    
                                3    2
                               x  + x  + x - 3
    

\>:: expand((2\*x^2-3\*x+1)\*(x^2+2))


    
                            4      3      2
                         2 x  - 3 x  + 5 x  - 6 x + 2
    

\>:: expand((5\*y-2)^2)


    
                                   2
                               25 y  - 20 y + 4
    

\>:: expand((4\*p+3\*q)\*(4\*p-3\*q))


    
                                     2      2
                                 16 p  - 9 q
    

## 14. PEMBAGIAN BENTUK ALJABAR 

Pembagian bentuk aljabar dapat dilakukan dengan membagi koefisien dan
mengurangkan pangkat variabel yang memiliki basis sama. Untuk bilangan
a yang tidak nol, x^m/x^n = x^(m-n). Pembagian juga dapat diselesaikan
dengan memfaktorkan pembilang dan penyebut terlebih dahulu.


Pada pecahan aljabar, faktor yang sama pada pembilang dan penyebut
dapat dicoret dengan syarat faktor tersebut tidak bernilai nol. Oleh
karena itu, penyederhanaan pecahan aljabar harus tetap memperhatikan
syarat nilai variabel.


\>:: ratsimp((12\*x^5)/(3\*x^2))


    
                                        3
                                     4 x
    

\>:: ratsimp((15\*a^4\*b^3)/(5\*a^2\*b))


    
                                      2  2
                                   3 a  b
    

\>:: ratsimp((x^2-9)/(x-3))


    
                                    x + 3
    

\>:: ratsimp((x^2+5\*x+6)/(x+2))


    
                                    x + 3
    

## 15. PEMBAGIAN POLINOM 

Pembagian polinom merupakan proses membagi suatu polinom dengan
polinom lain. Jika pembagian habis, sisa pembagian sama dengan nol.
Jika tidak habis, hasil pembagian terdiri atas hasil bagi dan sisa.


Dalam pembagian polinom, derajat polinom pembagi tidak boleh lebih
tinggi daripada derajat polinom yang dibagi jika ingin memperoleh
hasil bagi polinom biasa. Metode pembagian bersusun dapat dilakukan
secara manual, sedangkan EMT melalui Maxima dapat membantu memeriksa
hasil bagi dan sisa.


\>:: divide(x^2+5\*x+6,x+2,x)


    
                                  [x + 3, 0]
    

\>:: divide(x^3-1,x-1,x)


    
                                 2
                               [x  + x + 1, 0]
    

\>:: divide(2\*x^3+3\*x^2-5\*x+6,x+2,x)


    
                                  2
                              [2 x  - x - 3, 12]
    

## 16. PENYEDERHANAAN PECAHAN ALJABAR 

Pecahan aljabar adalah pecahan yang pembilang atau penyebutnya memuat
variabel. Penyederhanaan dilakukan dengan memfaktorkan pembilang dan
penyebut, kemudian menghilangkan faktor yang sama. Faktor yang dicoret
tidak boleh bernilai nol.


Contoh: (x^2-9)/(x-3). Pembilang merupakan selisih dua kuadrat,
sehingga x^2-9=(x-3)(x+3). Setelah faktor x-3 dicoret, diperoleh x+3
dengan syarat x tidak sama dengan 3. Syarat tersebut tetap berasal
dari bentuk pecahan awal.


\>:: factor(x^2-9)


    
                               (x - 3) (x + 3)
    

\>:: ratsimp((x^2-9)/(x-3))


    
                                    x + 3
    

\>:: ratsimp((x^2+7\*x+12)/(x+3))


    
                                    x + 4
    

\>:: ratsimp((x^2-4\*x+4)/(x-2))


    
                                    x - 2
    

## 17. OPERASI PENJUMLAHAN PECAHAN ALJABAR 

Penjumlahan pecahan aljabar mengikuti aturan penjumlahan pecahan
biasa. Jika penyebut sama, pembilang dijumlahkan dan penyebut tetap.
Jika penyebut berbeda, tentukan penyebut persekutuan terlebih dahulu,
kemudian ubah setiap pecahan menjadi pecahan senilai.


Dalam bentuk simbolik, penyebut persekutuan biasanya diperoleh dari
kelipatan persekutuan atau faktorisasi penyebut. Setelah pecahan
digabungkan, hasil dapat disederhanakan menggunakan ratsimp.


\>:: ratsimp(2/x+3/x)


    
                                      5
                                      -
                                      x
    

\>:: ratsimp(1/x+1/(2\*x))


    
                                      3
                                     ---
                                     2 x
    

\>:: ratsimp(2/(x+1)+3/(x+1))


    
                                      5
                                    -----
                                    x + 1
    

\>:: ratsimp(1/(x+1)+1/(x+2))


    
                                   2 x + 3
                                 ------------
                                  2
                                 x  + 3 x + 2
    

## 18. OPERASI PENGURANGAN PECAHAN ALJABAR 

Pengurangan pecahan aljabar dilakukan dengan menyamakan penyebut,
kemudian mengurangkan pembilang. Tanda negatif harus diterapkan pada
seluruh pembilang pecahan yang dikurangkan. Setelah itu, hasil
disederhanakan jika terdapat faktor yang sama.


Kesalahan yang sering muncul adalah mengurangkan penyebut secara
langsung. Penyebut tidak dikurangkan. Penyebut harus disamakan
terlebih dahulu seperti pada operasi pecahan biasa.


\>:: ratsimp(5/x-2/x)


    
                                      3
                                      -
                                      x
    

\>:: ratsimp(1/x-1/(2\*x))


    
                                      1
                                     ---
                                     2 x
    

\>:: ratsimp(3/(x+1)-1/(x+1))


    
                                      2
                                    -----
                                    x + 1
    

\>:: ratsimp(1/(x+1)-1/(x+2))


    
                                      1
                                 ------------
                                  2
                                 x  + 3 x + 2
    

## 19. OPERASI PERKALIAN DAN PEMBAGIAN PECAHAN ALJABAR 

Perkalian pecahan aljabar dilakukan dengan mengalikan pembilang dengan
pembilang dan penyebut dengan penyebut. Sebelum atau sesudah
perkalian, faktor yang sama dapat disederhanakan selama faktor
tersebut bukan nol.


Pembagian pecahan aljabar dilakukan dengan mengalikan pecahan pertama
dengan kebalikan pecahan kedua. Pecahan yang menjadi pembagi tidak
boleh bernilai nol. Oleh sebab itu, syarat variabel perlu diperhatikan
pada setiap bentuk.


\>:: ratsimp((2\*x/3)\*(9/(4\*x)))


    
                                      3
                                      -
                                      2
    

\>:: ratsimp(((x+1)/(x+2))\*((x+2)/(x-3)))


    
                                    x + 1
                                    -----
                                    x - 3
    

\>:: ratsimp((2/x)/(4/(x+3)))


    
                                    x + 3
                                    -----
                                     2 x
    

\>:: ratsimp(((x^2-4)/(x+1))/((x-2)/(x+1)))


    
                                    x + 2
    

## 20. PERPANGKATAN BENTUK ALJABAR 

Perpangkatan menyatakan perkalian berulang dari faktor yang sama.
Untuk basis yang sama, berlaku a^m*a^n=a^(m+n), a^m/a^n=a^(m-n) untuk
a tidak nol, dan (a^m)^n=a^(mn). Pangkat nol dari bilangan bukan nol
bernilai satu.


Jika suatu bentuk yang terdiri atas beberapa suku dipangkatkan,
gunakan identitas aljabar atau kembangkan perkalian secara berulang.
Contohnya (x+2)^2 tidak sama dengan x^2+4, karena terdapat suku tengah
4x.


\>:: expand((x+2)^2)


    
                                  2
                                 x  + 4 x + 4
    

\>:: expand((x-3)^3)


    
                             3      2
                            x  - 9 x  + 27 x - 27
    

\>:: expand((2\*a\*b)^3)


    
                                      3  3
                                   8 a  b
    

\>:: ratsimp(x^7/x^3)


    
                                       4
                                      x
    

\>:: expand((x^2)^3)


    
                                       6
                                      x
    

## 21. PEMANGKATAN BINOMIAL 

Pemangkatan binomial adalah pemangkatan bentuk aljabar yang terdiri
atas dua suku. Untuk pangkat dua, hasil dapat menggunakan identitas
kuadrat jumlah atau selisih. Untuk pangkat tiga, hasil dapat diperoleh
dengan mengalikan binomial secara berulang atau menggunakan teorema
binomial.


Teorema binomial menyatakan bahwa (a+b)^n dapat dikembangkan menjadi
jumlah suku yang koefisiennya berkaitan dengan kombinasi. EMT dapat
membantu mengembangkan pangkat yang lebih tinggi sehingga pola
koefisien lebih mudah diamati.


\>:: expand((x+1)^3)


    
                              3      2
                             x  + 3 x  + 3 x + 1
    

\>:: expand((x-2)^3)


    
                              3      2
                             x  - 6 x  + 12 x - 8
    

\>:: expand((2\*x+1)^4)


    
                           4       3       2
                       16 x  + 32 x  + 24 x  + 8 x + 1
    

\>:: expand((a-b)^4)


    
                      4        3      2  2      3      4
                     b  - 4 a b  + 6 a  b  - 4 a  b + a
    

## 22. PEMFAKTORAN BENTUK ALJABAR 

Pemfaktoran adalah proses mengubah bentuk penjumlahan atau pengurangan
menjadi bentuk perkalian faktor-faktor. Pemfaktoran merupakan
kebalikan dari pengembangan. Misalnya, x^2+5x+6 dapat difaktorkan
menjadi (x+2)(x+3).


Pemfaktoran bermanfaat untuk menyederhanakan pecahan aljabar,
menyelesaikan persamaan, dan menentukan akar-akar polinom. EMT
menyediakan perintah factor untuk mencari bentuk faktor dari ekspresi
simbolik.


\>:: factor(x^2+5\*x+6)


    
                               (x + 2) (x + 3)
    

\>:: factor(x^2+7\*x+12)


    
                               (x + 3) (x + 4)
    

\>:: factor(x^2-9)


    
                               (x - 3) (x + 3)
    

\>:: factor(2\*x^2+8\*x)


    
                                 2 x (x + 4)
    

## 23. FAKTOR PERSEKUTUAN TERBESAR 

Pemfaktoran dengan faktor persekutuan dilakukan dengan mencari faktor
yang terdapat pada setiap suku. Faktor tersebut dikeluarkan dari
bentuk aljabar, sedangkan sisa setiap suku ditempatkan di dalam tanda
kurung.


Contoh: 6x^2+9x memiliki faktor persekutuan 3x. Dengan mengeluarkan 3x
diperoleh 3x(2x+3). Pemfaktoran ini dapat diperiksa dengan
mengembangkan kembali hasilnya.


\>:: factor(6\*x^2+9\*x)


    
                                3 x (2 x + 3)
    

\>:: factor(12\*a^3-18\*a^2)


    
                                   2
                                6 a  (2 a - 3)
    

\>:: factor(15\*x^3\*y+20\*x^2\*y^2)


    
                                 2
                              5 x  y (4 y + 3 x)
    

\>:: expand(3\*x\*(2\*x+3))


    
                                     2
                                  6 x  + 9 x
    

## 24. FAKTORISASI SELISIH DUA KUADRAT 

Selisih dua kuadrat memiliki bentuk a^2-b^2 dan dapat difaktorkan
menjadi (a-b)(a+b). Bentuk ini berbeda dari jumlah dua kuadrat, yang
pada bilangan real umumnya tidak dapat difaktorkan dengan pola yang
sama.


Pola selisih dua kuadrat dapat digunakan untuk memfaktorkan ekspresi
seperti x^2-16, 9a^2-25, dan 4x^2-y^2. Setelah pemfaktoran, hasil
dapat diuji dengan mengembangkan kembali faktor-faktornya.


\>:: factor(x^2-16)


    
                               (x - 4) (x + 4)
    

\>:: factor(9\*a^2-25)


    
                             (3 a - 5) (3 a + 5)
    

\>:: factor(4\*x^2-y^2)


    
                            - (y - 2 x) (y + 2 x)
    

\>:: expand((2\*x-y)\*(2\*x+y))


    
                                     2    2
                                  4 x  - y
    

## 25. FAKTORISASI TRINOMIAL KUADRAT 

Trinomial kuadrat adalah bentuk aljabar ax^2+bx+c dengan a tidak sama
dengan nol. Untuk bentuk x^2+bx+c, pemfaktoran dapat dilakukan dengan
mencari dua bilangan yang jumlahnya b dan hasil kalinya c.


Contoh x^2+7x+12. Dua bilangan yang jumlahnya 7 dan hasil kalinya 12
adalah 3 dan 4. Oleh karena itu, bentuk tersebut dapat ditulis sebagai
(x+3)(x+4). Untuk koefisien x^2 selain satu, proses dapat lebih
panjang dan dapat dibantu dengan factor.


\>:: factor(x^2+7\*x+12)


    
                               (x + 3) (x + 4)
    

\>:: factor(x^2-5\*x+6)


    
                               (x - 3) (x - 2)
    

\>:: factor(x^2+x-12)


    
                               (x - 3) (x + 4)
    

\>:: factor(2\*x^2+7\*x+3)


    
                              (x + 3) (2 x + 1)
    

\>:: factor(3\*x^2-10\*x+8)


    
                              (x - 2) (3 x - 4)
    

## 26. FAKTORISASI BENTUK KUADRAT SEMPURNA 

Bentuk kuadrat sempurna merupakan hasil pemangkatan binomial, yaitu
a^2+2ab+b^2=(a+b)^2 atau a^2-2ab+b^2=(a-b)^2. Ciri utamanya adalah
suku pertama dan suku terakhir merupakan kuadrat sempurna, sedangkan
suku tengah sama dengan dua kali hasil kali akar kedua suku kuadrat.


Bentuk kuadrat sempurna sering muncul dalam penyelesaian persamaan
kuadrat dan penyusunan bentuk puncak fungsi kuadrat. Pemahaman pola
ini membantu mengenali struktur ekspresi tanpa mencoba faktor secara
acak.


\>:: factor(x^2+6\*x+9)


    
                                          2
                                   (x + 3)
    

\>:: factor(x^2-10\*x+25)


    
                                          2
                                   (x - 5)
    

\>:: factor(4\*x^2+12\*x+9)


    
                                           2
                                  (2 x + 3)
    

\>:: factor(9\*a^2-24\*a\*b+16\*b^2)


    
                                            2
                                 (4 b - 3 a)
    

## 27. FAKTORISASI POLINOM DERAJAT TIGA 

Polinom derajat tiga memiliki pangkat tertinggi tiga. Beberapa polinom
derajat tiga dapat difaktorkan dengan mencari faktor linear terlebih
dahulu, kemudian memfaktorkan hasil bagi yang berbentuk kuadrat.


Identitas jumlah kubus adalah a^3+b^3=(a+b)(a^2-ab+b^2), sedangkan
selisih kubus adalah a^3-b^3=(a-b)(a^2+ab+b^2). Identitas ini dapat
digunakan untuk mengenali pola faktorisasi kubik.


\>:: factor(x^3+8)


    
                                      2
                            (x + 2) (x  - 2 x + 4)
    

\>:: factor(x^3-27)


    
                                      2
                            (x - 3) (x  + 3 x + 9)
    

\>:: factor(8\*a^3- b^3)


    
                                     2              2
                       - (b - 2 a) (b  + 2 a b + 4 a )
    

\>:: factor(x^3+2\*x^2-x-2)


    
                           (x - 1) (x + 1) (x + 2)
    

## 28. SUBSTITUSI NILAI KE DALAM BENTUK ALJABAR 

Substitusi adalah proses mengganti variabel dengan nilai tertentu.
Setelah nilai dimasukkan, ekspresi aljabar dapat dihitung secara
numerik. Substitusi digunakan untuk menentukan nilai fungsi, memeriksa
identitas, dan menguji apakah suatu nilai memenuhi persamaan.


Contoh: jika f(x)=2x^2-3x+4, maka untuk x=2 diperoleh
f(2)=2(2)^2-3(2)+4=6. Dalam Maxima, perintah subst dapat digunakan
untuk mengganti variabel pada suatu ekspresi.


\>:: subst(x=2,2\*x^2-3\*x+4)


    
                                      6
    

\>:: subst(x=-1,x^3-2\*x^2+5\*x-7)


    
                                     - 15
    

\>:: subst([x=2,y=3],x^2+2\*x\*y+y^2)


    
                                      25
    

\>:: subst(a=4,3\*a^2-2\*a+1)


    
                                      41
    

## 29. MENENTUKAN NILAI EKSPRESI DENGAN BEBERAPA VARIABEL 

Bentuk aljabar dapat memuat lebih dari satu variabel. Untuk menentukan
nilainya, semua variabel yang muncul harus diberi nilai. Substitusi
dilakukan secara serentak sesuai informasi yang diberikan.


Sebagai contoh, ekspresi x^2+2xy+y^2 untuk x=2 dan y=3 bernilai 25.
Bentuk tersebut juga merupakan kuadrat sempurna, yaitu (x+y)^2. Dua
cara ini menunjukkan hubungan antara substitusi dan identitas aljabar.


\>:: subst([x=2,y=3],x^2+2\*x\*y+y^2)


    
                                      25
    

\>:: subst([a=1,b=4],3\*a^2-2\*a\*b+b^2)


    
                                      11
    

\>:: subst([p=5,q=2],p^2-q^2)


    
                                      21
    

\>:: subst([x=-2,y=4],2\*x^2-3\*x\*y+y^2)


    
                                      48
    

## 30. MENYEDERHANAKAN EKSPRESI ALJABAR DENGAN MAXIMA 

Penyederhanaan ekspresi bertujuan menuliskan bentuk yang setara dalam
susunan lebih ringkas. Perintah expand mengembangkan perkalian dan
pangkat, factor mencari bentuk perkalian faktor, sedangkan ratsimp
menyederhanakan ekspresi rasional.


Pemilihan perintah harus disesuaikan dengan tujuan. Jika ingin membuka
tanda kurung, gunakan expand. Jika ingin memperoleh faktor-faktor,
gunakan factor. Jika bentuknya berupa pecahan rasional, gunakan
ratsimp. Hasil yang berbeda bentuknya belum tentu berbeda nilai;
kesetaraan dapat diperiksa dengan menyederhanakan selisih kedua
ekspresi.


\>:: expand((x+2)\*(x-5))


    
                                 2
                                x  - 3 x - 10
    

\>:: factor(x^2-3\*x-10)


    
                               (x - 5) (x + 2)
    

\>:: ratsimp((x^2-4)/(x^2-4\*x+4))


    
                                    x + 2
                                    -----
                                    x - 2
    

\>:: ratsimp((x^2+3\*x+2)/(x^2-1))


    
                                    x + 2
                                    -----
                                    x - 1
    

## 31. MENYELESAIKAN PERSAMAAN LINEAR 

Persamaan linear satu variabel adalah persamaan yang pangkat tertinggi
variabelnya satu. Bentuk umum persamaan linear satu variabel adalah
ax+b=0 dengan a tidak sama dengan nol. Penyelesaian persamaan adalah
nilai variabel yang membuat kedua ruas bernilai sama.


Untuk menyelesaikan persamaan, lakukan operasi yang sama pada kedua
ruas. Tujuannya adalah mengisolasi variabel. EMT melalui Maxima dapat
menggunakan perintah solve untuk memperoleh nilai penyelesaian secara
simbolik.


\>:: solve(2\*x+5=17,x)


    
                                   [x = 6]
    

\>:: solve(5\*x-7=18,x)


    
                                   [x = 5]
    

\>:: solve(3\*(x-2)=2\*x+5,x)


    
                                   [x = 11]
    

\>:: solve(4\*x+9=2\*x-3,x)


    
                                  [x = - 6]
    

## 32. PERSAMAAN LINEAR DENGAN PECAHAN 

Persamaan linear dapat memuat pecahan. Salah satu cara
menyelesaikannya adalah mengalikan kedua ruas dengan kelipatan
persekutuan terkecil penyebut agar pecahan hilang. Setelah itu,
persamaan diselesaikan seperti persamaan linear biasa.


Ketika menggunakan EMT, persamaan dapat langsung dimasukkan ke
perintah solve. Namun, pengguna tetap perlu memahami langkah manual
agar dapat memeriksa apakah penyelesaian sesuai dengan persamaan awal.


\>:: solve(x/2+3=7,x)


    
                                   [x = 8]
    

\>:: solve((x-1)/3+(x+2)/2=4,x)


    
                                   [x = 4]
    

\>:: solve(2\*x/5-1=3\*x/10+2,x)


    
                                   [x = 30]
    

\>:: solve((3\*x+1)/4=(x-2)/2,x)


    
                                  [x = - 5]
    

## 33. PERSAMAAN KUADRAT

Persamaan kuadrat adalah persamaan dengan pangkat tertinggi variabel
dua. Bentuk umumnya ax^2+bx+c=0 dengan a tidak sama dengan nol.
Penyelesaian persamaan kuadrat disebut akar- akar persamaan.


Persamaan kuadrat dapat diselesaikan melalui pemfaktoran, melengkapkan
kuadrat sempurna, atau rumus kuadrat. Rumus kuadrat adalah x=(-b plus
atau minus akar(b^2-4ac))/(2a). Nilai diskriminan D=b^2-4ac menentukan
jenis akar: dua akar real berbeda jika D positif, satu akar real
kembar jika D nol, dan akar kompleks jika D negatif.


\>:: solve(x^2-5\*x+6=0,x)


    
                                [x = 3, x = 2]
    

\>:: solve(x^2-9=0,x)


    
                               [x = - 3, x = 3]
    

\>:: solve(2\*x^2-7\*x+3=0,x)


    
                                            1
                                [x = 3, x = -]
                                            2
    

\>:: solve(x^2+2\*x+5=0,x)


    
                         [x = - 2 I - 1, x = 2 I - 1]
    

## 34. PERSAMAAN KUADRAT DENGAN PEMFAKTORAN 

Pemfaktoran dapat digunakan apabila bentuk kuadrat dapat ditulis
sebagai hasil kali dua faktor linear. Setelah persamaan ditulis dalam
bentuk hasil kali sama dengan nol, gunakan sifat hasil kali nol: jika
AB=0, maka A=0 atau B=0.


Contoh: x^2-5x+6=0 dapat difaktorkan menjadi (x-2)(x-3)=0. Oleh karena
itu, penyelesaiannya adalah x=2 atau x=3. Hasil tersebut dapat
diperiksa dengan substitusi ke persamaan semula.


\>:: factor(x^2-5\*x+6)


    
                               (x - 3) (x - 2)
    

\>:: solve((x-2)\*(x-3)=0,x)


    
                                [x = 2, x = 3]
    

\>:: factor(2\*x^2+x-6)


    
                              (x + 2) (2 x - 3)
    

\>:: solve(2\*x^2+x-6=0,x)


    
                                    3
                               [x = -, x = - 2]
                                    2
    

## 35. SISTEM PERSAMAAN LINEAR DUA VARIABEL 

Sistem persamaan linear dua variabel terdiri atas dua persamaan linear
yang memuat dua variabel, biasanya x dan y. Penyelesaian sistem adalah
pasangan terurut (x,y) yang memenuhi kedua persamaan sekaligus.


Metode penyelesaian secara manual antara lain metode substitusi,
eliminasi, dan grafik. Dalam Maxima, perintah solve dapat digunakan
dengan memasukkan daftar persamaan dan daftar variabel yang dicari.


\>:: solve([x+y=10, x-y=2],[x,y])


    
                               [[x = 6, y = 4]]
    

\>:: solve([2\*x+3\*y=13, x-y=1],[x,y])


    
                                    16      11
                              [[x = --, y = --]]
                                    5       5
    

\>:: solve([3\*x+2\*y=16, x+2\*y=8],[x,y])


    
                               [[x = 4, y = 2]]
    

## 36. SISTEM PERSAMAAN LINEAR TIGA VARIABEL 

Sistem persamaan linear tiga variabel terdiri atas tiga persamaan yang
memuat variabel x, y, dan z. Penyelesaiannya berupa tripel terurut
yang memenuhi seluruh persamaan.


Metode eliminasi dapat digunakan untuk mengurangi jumlah variabel
secara bertahap. EMT dapat membantu memperoleh pasangan atau tripel
penyelesaian, sedangkan langkah manual menjelaskan bagaimana
persamaan-persamaan tersebut saling dikombinasikan.


\>:: solve([x+y+z=6, x-y+z=2, 2\*x+y-z=1],[x,y,z])


    
                           [[x = 1, y = 2, z = 3]]
    

\>:: solve([2\*x+y+z=7, x+2\*y+z=8, x+y+2\*z=9],[x,y,z])


    
                           [[x = 1, y = 2, z = 3]]
    

## 37. SOAL CERITA YANG DIMODELKAN DENGAN ALJABAR 

Aljabar dapat digunakan untuk memodelkan masalah sehari-hari. Langkah
awal adalah menentukan variabel yang mewakili besaran yang belum
diketahui. Selanjutnya, informasi dalam soal diterjemahkan menjadi
persamaan atau ekspresi aljabar.


Setelah model diperoleh, persamaan diselesaikan dan hasilnya
ditafsirkan sesuai konteks. Jawaban perlu diperiksa apakah memenuhi
syarat soal, misalnya jumlah benda tidak negatif atau ukuran panjang
bernilai positif.


\>:: solve([x+y=30, 2\*x+3\*y=70],[x,y])


    
                              [[x = 20, y = 10]]
    

\>:: solve(3\*x+2\*(x+5)=40,x)


    
                                   [x = 6]
    

\>:: solve([2\*x+3\*y=24, x+y=10],[x,y])


    
                               [[x = 6, y = 4]]
    

## 38. PEMERIKSAAN HASIL DAN KESALAHAN UMUM 

Setiap hasil penyelesaian aljabar perlu diperiksa. Untuk persamaan,
substitusikan nilai yang diperoleh ke persamaan awal. Untuk identitas
atau penyederhanaan, kurangkan dua bentuk yang dibandingkan lalu
sederhanakan selisihnya. Jika hasil selisih nol, kedua bentuk setara
pada domain yang diperhatikan.


Kesalahan umum meliputi menggabungkan suku tidak sejenis, salah
mengubah tanda ketika membuka kurung, salah menjumlahkan pangkat,
menghilangkan syarat penyebut tidak nol, dan salah memasukkan tanda
sama dengan. Pemeriksaan dengan EMT dapat membantu menemukan
kesalahan, tetapi tidak menggantikan penalaran.


\>:: ratsimp((x+2)\*(x+3)-(x^2+5\*x+6))


    
                                      0
    

\>:: ratsimp((x^2-9)-(x-3)\*(x+3))


    
                                      0
    

\>:: subst(x=2,2\*x+5)


    
                                      9
    

\>:: subst(x=2,x^2-5\*x+6)


    
                                      0
    

## 39. LATIHAN TERPADU OPERASI BENTUK ALJABAR 

Latihan berikut menggabungkan beberapa jenis operasi. Setiap soal
sebaiknya diselesaikan terlebih dahulu secara manual, kemudian
diperiksa dengan EMT. Tuliskan alasan mengapa suatu operasi atau
perintah digunakan.


Soal 1. Sederhanakan 4x+7x-3x+8-5.


Soal 2. Sederhanakan 3(2x-5)+4(x+1).


Soal 3. Kembangkan (2x+3)(x-4).


Soal 4. Faktorkan x^2-2x-15.


Soal 5. Sederhanakan (x^2-16)/(x+4).


Soal 6. Sederhanakan 2/(x+1)+3/(x+1).


Soal 7. Tentukan nilai 2x^2-3x+1 untuk x=-2.


Soal 8. Selesaikan 5x-9=2x+12.


Soal 9. Selesaikan x^2-7x+12=0.


Soal 10. Selesaikan sistem x+y=12 dan 2x-y=3.


\>:: expand(4\*x+7\*x-3\*x+8-5)


    
                                   8 x + 3
    

\>:: expand(3\*(2\*x-5)+4\*(x+1))


    
                                  10 x - 11
    

\>:: expand((2\*x+3)\*(x-4))


    
                                  2
                               2 x  - 5 x - 12
    

\>:: factor(x^2-2\*x-15)


    
                               (x - 5) (x + 3)
    

\>:: ratsimp((x^2-16)/(x+4))


    
                                    x - 4
    

\>:: ratsimp(2/(x+1)+3/(x+1))


    
                                      5
                                    -----
                                    x + 1
    

\>:: subst(x=-2,2\*x^2-3\*x+1)


    
                                      15
    

\>:: solve(5\*x-9=2\*x+12,x)


    
                                   [x = 7]
    

\>:: solve(x^2-7\*x+12=0,x)


    
                                [x = 3, x = 4]
    

\>:: solve([x+y=12,2\*x-y=3],[x,y])


    
                               [[x = 5, y = 7]]
    

## 40. LATIHAN LANJUTAN DAN PEMBAHASAN 

Soal 1. Kembangkan dan sederhanakan (x+2)(x^2-2x+4). Bentuk ini
berkaitan dengan identitas jumlah kubus.


Soal 2. Faktorkan 4x^2-12x+9. Periksa apakah bentuk tersebut merupakan
kuadrat sempurna.


Soal 3. Sederhanakan (x^2-1)/(x^2+2x+1). Perhatikan faktor yang sama
dan syarat penyebut tidak nol.


Soal 4. Selesaikan 3(x-2)-2(2x+1)=7.


Soal 5. Selesaikan 2x^2-5x-3=0.


Soal 6. Selesaikan sistem 2x+y=11 dan x-2y=-1.


Soal 7. Tentukan nilai x^2+xy+y^2 untuk x=1 dan y=2.


Soal 8. Bagi x^3+2x^2-x-2 dengan x+2, lalu tentukan hasil bagi dan
sisanya.


\>:: factor((x+2)\*(x^2-2\*x+4))


    
                                      2
                            (x + 2) (x  - 2 x + 4)
    

\>:: factor(4\*x^2-12\*x+9)


    
                                           2
                                  (2 x - 3)
    

\>:: ratsimp((x^2-1)/(x^2+2\*x+1))


    
                                    x - 1
                                    -----
                                    x + 1
    

\>:: solve(3\*(x-2)-2\*(2\*x+1)=7,x)


    
                                  [x = - 15]
    

\>:: solve(2\*x^2-5\*x-3=0,x)


    
                                             1
                               [x = 3, x = - -]
                                             2
    

\>:: solve([2\*x+y=11,x-2\*y=-1],[x,y])


    
                                    21      13
                              [[x = --, y = --]]
                                    5       5
    

\>:: subst([x=1,y=2],x^2+x\*y+y^2)


    
                                      7
    

\>:: divide(x^3+2\*x^2-x-2,x+2,x)


    
                                   2
                                 [x  - 1, 0]
    

## 41. KESIMPULAN

Operasi bentuk aljabar merupakan dasar penting untuk mempelajari
berbagai materi matematika lanjutan. Operasi penjumlahan dan
pengurangan dilakukan dengan memperhatikan suku sejenis. Perkalian
menggunakan sifat distributif dan aturan perpangkatan, sedangkan
pembagian dapat diselesaikan melalui penyederhanaan faktor atau
pembagian polinom.


Pemfaktoran merupakan proses mengubah bentuk aljabar menjadi perkalian
faktor. Bentuk khusus seperti selisih dua kuadrat, kuadrat sempurna,
trinomial kuadrat, jumlah kubus, dan selisih kubus dapat membantu
proses pemfaktoran. Substitusi digunakan untuk menentukan nilai
ekspresi, sedangkan persamaan aljabar diselesaikan untuk memperoleh
nilai variabel yang memenuhi hubungan yang diberikan.


Euler Math Toolbox membantu proses penyelesaian melalui komputasi
simbolik Maxima. Perintah expand, factor, ratsimp, subst, divide, dan
solve memiliki fungsi yang berbeda sesuai jenis persoalan. Pengguna
perlu memilih perintah dengan tepat, membaca hasil, serta memeriksa
kembali kesesuaian hasil dengan konsep matematika.


Dengan memadukan penyelesaian manual dan bantuan EMT, proses belajar
aljabar dapat menjadi lebih terstruktur. Perhitungan komputer
mempercepat pemeriksaan, sedangkan pemahaman konsep tetap menjadi
dasar utama dalam menentukan langkah penyelesaian dan menafsirkan
jawaban.


## PENYELESAIAN MASALAH-MASALAH ALJABAR (Menyelesaikan Persamaan dan

Pertidaksamaan)


## PENDAHULUAN

Aljabar menggunakan simbol dan variabel untuk menyatakan hubungan
bilangan. Persamaan menyatakan dua bentuk bernilai sama.
Pertidaksamaan menyatakan hubungan lebih besar, lebih kecil, atau sama
dengan. Solusi persamaan adalah nilai variabel yang membuat persamaan
benar, sedangkan solusi pertidaksamaan merupakan himpunan nilai yang
memenuhi hubungan tersebut. EMT membantu menghitung, memfaktorkan,
menyederhanakan, dan memeriksa bentuk aljabar. Hasil komputasi perlu
ditafsirkan sesuai domain dan konteks soal.


## BAB I. PERINTAH DASAR 

\>$solve(3\*x+6=0,x)


$$\left[ x=-2 \right] $$\>$factor(x^2-5\*x+6)


$$\left(x-3\right)\,\left(x-2\right)$$\>$expand((x-2)\*(x-3))


$$x^2-5\,x+6$$\>$ratsimp((x^2-1)/(x-1))


$$x+1$$Bentuk terakhir menjadi x+1 dengan syarat x tidak sama dengan 1.


## BAB II. PERSAMAAN LINEAR 

Contoh 1. Selesaikan 3x-4=2x-7. Kumpulkan suku yang memuat x pada satu
ruas, lalu isolasi variabel.


\>:: solve(3\*x-4=2\*x-7,x)


    
                                  [x = - 3]
    

Solusi: x=-3. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 2. Selesaikan 4x-3=3x-5. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(4\*x-3=3\*x-5,x)


    
                                  [x = - 2]
    

Solusi: x=-2. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 3. Selesaikan 5x-2=4x-3. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(5\*x-2=4\*x-3,x)


    
                                  [x = - 1]
    

Solusi: x=-1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 4. Selesaikan 6x-1=1x-1. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(6\*x-1=1\*x-1,x)


    
                                   [x = 0]
    

Solusi: x=0. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 5. Selesaikan 7x+0=2x+5. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(7\*x+0=2\*x+5,x)


    
                                   [x = 1]
    

Solusi: x=1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 6. Selesaikan 8x+1=3x+11. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(8\*x+1=3\*x+11,x)


    
                                   [x = 2]
    

Solusi: x=2. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 7. Selesaikan 2x+2=4x-4. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(2\*x+2=4\*x-4,x)


    
                                   [x = 3]
    

Solusi: x=3. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 8. Selesaikan 3x+3=1x+11. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(3\*x+3=1\*x+11,x)


    
                                   [x = 4]
    

Solusi: x=4. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 9. Selesaikan 4x+4=2x-4. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(4\*x+4=2\*x-4,x)


    
                                  [x = - 4]
    

Solusi: x=-4. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 10. Selesaikan 5x+5=3x-1. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(5\*x+5=3\*x-1,x)


    
                                  [x = - 3]
    

Solusi: x=-3. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 11. Selesaikan 6x-5=4x-9. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(6\*x-5=4\*x-9,x)


    
                                  [x = - 2]
    

Solusi: x=-2. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 12. Selesaikan 7x-4=1x-10. Kumpulkan suku yang memuat x pada satu ruas, lalu
isolasi variabel.


\>:: solve(7\*x-4=1\*x-10,x)


    
                                  [x = - 1]
    

Solusi: x=-1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 13. Selesaikan 8x-3=2x-3. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(8\*x-3=2\*x-3,x)


    
                                   [x = 0]
    

Solusi: x=0. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 14. Selesaikan 2x-2=3x-3. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(2\*x-2=3\*x-3,x)


    
                                   [x = 1]
    

Solusi: x=1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 15. Selesaikan 3x-1=4x-3. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(3\*x-1=4\*x-3,x)


    
                                   [x = 2]
    

Solusi: x=2. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 16. Selesaikan 4x+0=1x+9. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(4\*x+0=1\*x+9,x)


    
                                   [x = 3]
    

Solusi: x=3. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 17. Selesaikan 5x+1=2x+13. Kumpulkan suku yang memuat x pada satu ruas, lalu
isolasi variabel.


\>:: solve(5\*x+1=2\*x+13,x)


    
                                   [x = 4]
    

Solusi: x=4. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 18. Selesaikan 6x+2=3x-10. Kumpulkan suku yang memuat x pada satu ruas, lalu
isolasi variabel.


\>:: solve(6\*x+2=3\*x-10,x)


    
                                  [x = - 4]
    

Solusi: x=-4. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 19. Selesaikan 7x+3=4x-6. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(7\*x+3=4\*x-6,x)


    
                                  [x = - 3]
    

Solusi: x=-3. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 20. Selesaikan 8x+4=1x-10. Kumpulkan suku yang memuat x pada satu ruas, lalu
isolasi variabel.


\>:: solve(8\*x+4=1\*x-10,x)


    
                                  [x = - 2]
    

Solusi: x=-2. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 21. Selesaikan 2x+5=2x+5. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(2\*x+5=2\*x+5,x)


    
                                     all
    

Solusi: x=-1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 22. Selesaikan 3x-5=3x-5. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(3\*x-5=3\*x-5,x)


    
                                     all
    

Solusi: x=0. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 23. Selesaikan 4x-4=4x-4. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(4\*x-4=4\*x-4,x)


    
                                     all
    

Solusi: x=1. Substitusi ke persamaan awal dapat digunakan sebagai pemeriksaan.


Contoh 24. Selesaikan 5x-3=1x+5. Kumpulkan suku yang memuat x pada satu ruas, lalu isolasi
variabel.


\>:: solve(5\*x-3=1\*x+5,x)


    
                                   [x = 2]
    

Solusi: x=2. Substitusi ke persamaan awal dapat digunakan sebagai
pemeriksaan.


## BAB III. PERSAMAAN KUADRAT 

Contoh 25. Selesaikan x^2-3*x+2=0. Faktorkan polinom dan gunakan sifat
hasil kali nol.


\>:: factor(x^2-3\*x+2)


    
                               (x - 2) (x - 1)
    

\>:: solve(x^2-3\*x+2=0,x)


    
                                [x = 1, x = 2]
    

Akar persamaan adalah x=1 dan x=2.


Contoh 26. Selesaikan x^2-3*x-10=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-3\*x-10)


    
                               (x - 5) (x + 2)
    

\>:: solve(x^2-3\*x-10=0,x)


    
                               [x = - 2, x = 5]
    

Akar persamaan adalah x=-2 dan x=5.


Contoh 27. Selesaikan x^2-7*x+12=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-7\*x+12)


    
                               (x - 4) (x - 3)
    

\>:: solve(x^2-7\*x+12=0,x)


    
                                [x = 3, x = 4]
    

Akar persamaan adalah x=3 dan x=4.


Contoh 28. Selesaikan x^2+5*x+4=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2+5\*x+4)


    
                               (x + 1) (x + 4)
    

\>:: solve(x^2+5\*x+4=0,x)


    
                              [x = - 4, x = - 1]
    

Akar persamaan adalah x=-4 dan x=-1.


Contoh 29. Selesaikan x^2-9*x+14=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-9\*x+14)


    
                               (x - 7) (x - 2)
    

\>:: solve(x^2-9\*x+14=0,x)


    
                                [x = 7, x = 2]
    

Akar persamaan adalah x=2 dan x=7.


Contoh 30. Selesaikan x^2-3*x-18=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-3\*x-18)


    
                               (x - 6) (x + 3)
    

\>:: solve(x^2-3\*x-18=0,x)


    
                               [x = 6, x = - 3]
    

Akar persamaan adalah x=-3 dan x=6.


Contoh 31. Selesaikan x^2-6*x+5=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-6\*x+5)


    
                               (x - 5) (x - 1)
    

\>:: solve(x^2-6\*x+5=0,x)


    
                                [x = 1, x = 5]
    

Akar persamaan adalah x=1 dan x=5.


Contoh 32. Selesaikan x^2+3*x-10=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2+3\*x-10)


    
                               (x - 2) (x + 5)
    

\>:: solve(x^2+3\*x-10=0,x)


    
                               [x = - 5, x = 2]
    

Akar persamaan adalah x=-5 dan x=2.


Contoh 33. Selesaikan x^2-10*x+24=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-10\*x+24)


    
                               (x - 6) (x - 4)
    

\>:: solve(x^2-10\*x+24=0,x)


    
                                [x = 6, x = 4]
    

Akar persamaan adalah x=4 dan x=6.


Contoh 34. Selesaikan x^2+9*x+14=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2+9\*x+14)


    
                               (x + 2) (x + 7)
    

\>:: solve(x^2+9\*x+14=0,x)


    
                              [x = - 2, x = - 7]
    

Akar persamaan adalah x=-2 dan x=-7.


Contoh 35. Selesaikan x^2-11*x+24=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-11\*x+24)


    
                               (x - 8) (x - 3)
    

\>:: solve(x^2-11\*x+24=0,x)


    
                                [x = 3, x = 8]
    

Akar persamaan adalah x=3 dan x=8.


Contoh 36. Selesaikan x^2-6*x-7=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-6\*x-7)


    
                               (x - 7) (x + 1)
    

\>:: solve(x^2-6\*x-7=0,x)


    
                               [x = 7, x = - 1]
    

Akar persamaan adalah x=-1 dan x=7.


Contoh 37. Selesaikan x^2-11*x+18=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-11\*x+18)


    
                               (x - 9) (x - 2)
    

\>:: solve(x^2-11\*x+18=0,x)


    
                                [x = 9, x = 2]
    

Akar persamaan adalah x=2 dan x=9.


Contoh 38. Selesaikan x^2+5*x-6=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2+5\*x-6)


    
                               (x - 1) (x + 6)
    

\>:: solve(x^2+5\*x-6=0,x)


    
                               [x = - 6, x = 1]
    

Akar persamaan adalah x=-6 dan x=1.


Contoh 39. Selesaikan x^2-12*x+35=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2-12\*x+35)


    
                               (x - 7) (x - 5)
    

\>:: solve(x^2-12\*x+35=0,x)


    
                                [x = 7, x = 5]
    

Akar persamaan adalah x=5 dan x=7.


Contoh 40. Selesaikan x^2+8*x+15=0. Faktorkan polinom dan gunakan sifat hasil kali nol.


\>:: factor(x^2+8\*x+15)


    
                               (x + 3) (x + 5)
    

\>:: solve(x^2+8\*x+15=0,x)


    
                              [x = - 3, x = - 5]
    

Akar persamaan adalah x=-3 dan x=-5.


## BAB IV. PERSAMAAN POLINOM 

Contoh 41. Selesaikan x^3-6*x^2+11*x-6=0. Faktorkan polinom untuk
menemukan akar.


\>:: factor(x^3-6\*x^2+11\*x-6)


    
                           (x - 3) (x - 2) (x - 1)
    

\>:: solve(x^3-6\*x^2+11\*x-6=0,x)


    
                            [x = 1, x = 2, x = 3]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 42. Selesaikan x^3+x^2-4*x-4=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3+x^2-4\*x-4)


    
                           (x - 2) (x + 1) (x + 2)
    

\>:: solve(x^3+x^2-4\*x-4=0,x)


    
                          [x = - 2, x = - 1, x = 2]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 43. Selesaikan x^4-5*x^2+4=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^4-5\*x^2+4)


    
                       (x - 2) (x - 1) (x + 1) (x + 2)
    

\>:: solve(x^4-5\*x^2+4=0,x)


    
                       [x = - 2, x = 2, x = - 1, x = 1]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 44. Selesaikan x^3-3*x^2-4*x+12=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3-3\*x^2-4\*x+12)


    
                           (x - 3) (x - 2) (x + 2)
    

\>:: solve(x^3-3\*x^2-4\*x+12=0,x)


    
                           [x = - 2, x = 2, x = 3]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 45. Selesaikan x^3-7*x+6=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3-7\*x+6)


    
                           (x - 2) (x - 1) (x + 3)
    

\>:: solve(x^3-7\*x+6=0,x)


    
                           [x = 1, x = 2, x = - 3]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 46. Selesaikan x^4-16=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^4-16)


    
                                             2
                           (x - 2) (x + 2) (x  + 4)
    

\>:: solve(x^4-16=0,x)


    
                     [x = 2 I, x = - 2, x = - 2 I, x = 2]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 47. Selesaikan x^3+2*x^2-x-2=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3+2\*x^2-x-2)


    
                           (x - 1) (x + 1) (x + 2)
    

\>:: solve(x^3+2\*x^2-x-2=0,x)


    
                          [x = - 2, x = - 1, x = 1]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 48. Selesaikan x^3-4*x^2+x+6=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3-4\*x^2+x+6)


    
                           (x - 3) (x - 2) (x + 1)
    

\>:: solve(x^3-4\*x^2+x+6=0,x)


    
                           [x = 3, x = - 1, x = 2]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 49. Selesaikan x^4-13*x^2+36=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^4-13\*x^2+36)


    
                       (x - 3) (x - 2) (x + 2) (x + 3)
    

\>:: solve(x^4-13\*x^2+36=0,x)


    
                       [x = - 2, x = 2, x = - 3, x = 3]
    

Periksa akar dengan substitusi jika diperlukan.


Contoh 50. Selesaikan x^3-2*x^2-5*x+6=0. Faktorkan polinom untuk menemukan akar.


\>:: factor(x^3-2\*x^2-5\*x+6)


    
                           (x - 3) (x - 1) (x + 2)
    

\>:: solve(x^3-2\*x^2-5\*x+6=0,x)


    
                           [x = 3, x = - 2, x = 1]
    

Periksa akar dengan substitusi jika diperlukan.


## BAB V. PERSAMAAN RASIONAL DAN IRASIONAL 

Contoh 51. Selesaikan (x+1)/(x-2)=3. Syarat x tidak sama dengan 2.


\>:: solve((x+1)/(x-2)=3,x)


    
                                        7
                                   [x = -]
                                        2
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 52. Selesaikan 1/x+1/2=1. Syarat x tidak sama dengan 0.


\>:: solve(1/x+1/2=1,x)


    
                                   [x = 2]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 53. Selesaikan (2*x-1)/(x+3)=1. Syarat x tidak sama dengan -3.


\>:: solve((2\*x-1)/(x+3)=1,x)


    
                                   [x = 4]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 54. Selesaikan (x-4)/(x+1)=2. Syarat x tidak sama dengan -1.


\>:: solve((x-4)/(x+1)=2,x)


    
                                  [x = - 6]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 55. Selesaikan sqrt(x+1)=3. Syarat x&gt;=-1.


\>:: solve(sqrt(x+1)=3,x)


    
                                   [x = 8]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 56. Selesaikan sqrt(2*x+3)=x. Syarat x&gt;=0; periksa kandidat setelah dikuadratkan.


\>:: solve(sqrt(2\*x+3)=x,x)


    
                             [x = sqrt(2 x + 3)]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 57. Selesaikan sqrt(x+5)=x-1. Syarat x&gt;=1; periksa hasil pada persamaan asal.


\>:: solve(sqrt(x+5)=x-1,x)


    
                            [x = sqrt(x + 5) + 1]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


Contoh 58. Selesaikan sqrt(3*x-2)=4. Syarat x&gt;=2/3.


\>:: solve(sqrt(3\*x-2)=4,x)


    
                                   [x = 6]
    

Periksa syarat domain dan substitusikan solusi ke persamaan awal.


## BAB VI. SISTEM PERSAMAAN 

Contoh 59. Selesaikan sistem [x+y=7,x-y=1]. Solusi harus memenuhi
seluruh persamaan.


\>:: solve([x+y=7,x-y=1],[x,y])


    
                               [[x = 4, y = 3]]
    

Contoh 60. Selesaikan sistem [2*x+3*y=12,x-y=1]. Solusi harus memenuhi seluruh persamaan.


\>:: solve([2\*x+3\*y=12,x-y=1],[x,y])


    
                               [[x = 3, y = 2]]
    

Contoh 61. Selesaikan sistem [3*x+y=11,x+2*y=9]. Solusi harus memenuhi seluruh persamaan.


\>:: solve([3\*x+y=11,x+2\*y=9],[x,y])


    
                                    13      16
                              [[x = --, y = --]]
                                    5       5
    

Contoh 62. Selesaikan sistem [x+y=10,2*x-y=5]. Solusi harus memenuhi seluruh persamaan.


\>:: solve([x+y=10,2\*x-y=5],[x,y])


    
                               [[x = 5, y = 5]]
    

Contoh 63. Selesaikan sistem [2*x-y=4,x+y=5]. Solusi harus memenuhi seluruh persamaan.


\>:: solve([2\*x-y=4,x+y=5],[x,y])


    
                               [[x = 3, y = 2]]
    

Contoh 64. Selesaikan sistem [x+y+z=6,2*x-y+z=3,x+2*y-z=2]. Solusi harus memenuhi seluruh
persamaan.


\>:: solve([x+y+z=6,2\*x-y+z=3,x+2\*y-z=2],[x,y,z])


    
                           [[x = 1, y = 2, z = 3]]
    

## BAB VII. PERTIDAKSAMAAN LINEAR 

Contoh 65. Selesaikan 3*x+2&gt;11. Titik batas dicari dari persamaan
3*x+2=11.


\>:: solve(3\*x+2=11,x)


    
                                   [x = 3]
    

Analisis tanda memberikan solusi x&gt;3.


Contoh 66. Selesaikan 5*x-4&lt;16. Titik batas dicari dari persamaan 5*x-4=16.


\>:: solve(5\*x-4=16,x)


    
                                   [x = 4]
    

Analisis tanda memberikan solusi x&lt;4.


Contoh 67. Selesaikan -2*x+3&gt;=7. Titik batas dicari dari persamaan -2*x+3=7.


\>:: solve(-2\*x+3=7,x)


    
                                  [x = - 2]
    

Analisis tanda memberikan solusi x&lt;=-2.


Contoh 68. Selesaikan 2*(3*x-1)&lt;=4*x+8. Titik batas dicari dari persamaan 2*(3*x-1)=4*x+8.


\>:: solve(2\*(3\*x-1)=4\*x+8,x)


    
                                   [x = 5]
    

Analisis tanda memberikan solusi x&lt;=5.


Contoh 69. Selesaikan (x-1)/3&gt;2. Titik batas dicari dari persamaan (x-1)/3=2.


\>:: solve((x-1)/3=2,x)


    
                                   [x = 7]
    

Analisis tanda memberikan solusi x&gt;7.


Contoh 70. Selesaikan 6*x-5&gt;2*x+7. Titik batas dicari dari persamaan 6*x-5=2*x+7.


\>:: solve(6\*x-5=2\*x+7,x)


    
                                   [x = 3]
    

Analisis tanda memberikan solusi x&gt;3.


Contoh 71. Selesaikan -3*x+4&lt;=13. Titik batas dicari dari persamaan -3*x+4=13.


\>:: solve(-3\*x+4=13,x)


    
                                  [x = - 3]
    

Analisis tanda memberikan solusi x&gt;=-3.


Contoh 72. Selesaikan 4*x+7&gt;=2*x-5. Titik batas dicari dari persamaan 4*x+7=2*x-5.


\>:: solve(4\*x+7=2\*x-5,x)


    
                                  [x = - 6]
    

Analisis tanda memberikan solusi x&gt;=-6.


## BAB VIII. PERTIDAKSAMAAN KUADRAT 

Contoh 73. Selesaikan x^2-5*x+6&gt;0. Cari akar batas dari x^2-5*x+6=0.


\>:: solve(x^2-5\*x+6=0,x)


    
                                [x = 3, x = 2]
    

Gunakan arah parabola dan uji tanda interval. Solusi: x&lt;2 atau x&gt;3.


Contoh 74. Selesaikan x^2-5*x+6&lt;=0. Cari akar batas dari x^2-5*x+6=0.


\>:: solve(x^2-5\*x+6=0,x)


    
                                [x = 3, x = 2]
    

Gunakan arah parabola dan uji tanda interval. Solusi: 2&lt;=x&lt;=3.


Contoh 75. Selesaikan -x^2+4*x-3&gt;0. Cari akar batas dari -x^2+4*x-3=0.


\>:: solve(-x^2+4\*x-3=0,x)


    
                                [x = 3, x = 1]
    

Gunakan arah parabola dan uji tanda interval. Solusi: 1&lt;x&lt;3.


Contoh 76. Selesaikan 2*x^2-8*x+6&lt;0. Cari akar batas dari 2*x^2-8*x+6=0.


\>:: solve(2\*x^2-8\*x+6=0,x)


    
                                [x = 3, x = 1]
    

Gunakan arah parabola dan uji tanda interval. Solusi: 1&lt;x&lt;3.


Contoh 77. Selesaikan x^2+2*x+5&gt;0. Cari akar batas dari x^2+2*x+5=0.


\>:: solve(x^2+2\*x+5=0,x)


    
                         [x = - 2 I - 1, x = 2 I - 1]
    

Gunakan arah parabola dan uji tanda interval. Solusi: semua bilangan real.


Contoh 78. Selesaikan (x-4)^2&gt;=0. Cari akar batas dari (x-4)^2=0.


\>:: solve((x-4)^2=0,x)


    
                                   [x = 4]
    

Gunakan arah parabola dan uji tanda interval. Solusi: semua bilangan real.


Contoh 79. Selesaikan x^2-7*x+10&gt;=0. Cari akar batas dari x^2-7*x+10=0.


\>:: solve(x^2-7\*x+10=0,x)


    
                                [x = 5, x = 2]
    

Gunakan arah parabola dan uji tanda interval. Solusi: x&lt;=2 atau x&gt;=5.


Contoh 80. Selesaikan x^2+x-12&lt;0. Cari akar batas dari x^2+x-12=0.


\>:: solve(x^2+x-12=0,x)


    
                               [x = 3, x = - 4]
    

Gunakan arah parabola dan uji tanda interval. Solusi: -4&lt;x&lt;3.


## BAB IX. PERTIDAKSAMAAN RASIONAL 

Contoh 81. Selesaikan (x-2)/(x+1)&gt;0. Titik kritis: x-2=0 dan x+1=0.


\>:: solve(x-2=0,x)


    
                                   [x = 2]
    

\>:: solve(x+1=0,x)


    
                                  [x = - 1]
    

Perhatikan titik penyebut nol yang tidak boleh diikutkan. Solusi: x&lt;-1 atau x&gt;2.


Contoh 82. Selesaikan (x+3)/(x-4)&lt;=0. Titik kritis: x+3=0 dan x-4=0.


\>:: solve(x+3=0,x)


    
                                  [x = - 3]
    

\>:: solve(x-4=0,x)


    
                                   [x = 4]
    

Perhatikan titik penyebut nol yang tidak boleh diikutkan. Solusi: -3&lt;=x&lt;4.


Contoh 83. Selesaikan (x-1)^2/(x+2)&gt;0. Titik kritis: x-1=0 dan x+2=0.


\>:: solve(x-1=0,x)


    
                                   [x = 1]
    

\>:: solve(x+2=0,x)


    
                                  [x = - 2]
    

Perhatikan titik penyebut nol yang tidak boleh diikutkan. Solusi: x&gt;-2, x tidak sama
dengan 1.


Contoh 84. Selesaikan (x-4)/(x+2)&lt;0. Titik kritis: x-4=0 dan x+2=0.


\>:: solve(x-4=0,x)


    
                                   [x = 4]
    

\>:: solve(x+2=0,x)


    
                                  [x = - 2]
    

Perhatikan titik penyebut nol yang tidak boleh diikutkan. Solusi:
-2&lt;x&lt;4.


## BAB X. NILAI MUTLAK DAN AKAR 

Contoh 85. Selesaikan |x-2|&lt;3. Batas: x-2=-3 dan x-2=3.


\>:: solve(x-2=-3,x)


    
                                  [x = - 1]
    

\>:: solve(x-2=3,x)


    
                                   [x = 5]
    

Sertakan syarat domain. Solusi: -1&lt;x&lt;5.


Contoh 86. Selesaikan |x+1|&gt;=4. Batas: x+1=-4 dan x+1=4.


\>:: solve(x+1=-4,x)


    
                                  [x = - 5]
    

\>:: solve(x+1=4,x)


    
                                   [x = 3]
    

Sertakan syarat domain. Solusi: x&lt;=-5 atau x&gt;=3.


Contoh 87. Selesaikan |2*x-1|&lt;=5. Batas: 2*x-1=-5 dan 2*x-1=5.


\>:: solve(2\*x-1=-5,x)


    
                                  [x = - 2]
    

\>:: solve(2\*x-1=5,x)


    
                                   [x = 3]
    

Sertakan syarat domain. Solusi: -2&lt;=x&lt;=3.


Contoh 88. Selesaikan sqrt(x+2)&lt;3. Batas: sqrt(x+2)=3.


\>:: solve(sqrt(x+2)=3,x)


    
                                   [x = 7]
    

Sertakan syarat domain. Solusi: -2&lt;=x&lt;7.


Contoh 89. Selesaikan sqrt(2*x-1)&gt;=3. Batas: sqrt(2*x-1)=3.


\>:: solve(sqrt(2\*x-1)=3,x)


    
                                   [x = 5]
    

Sertakan syarat domain. Solusi: x&gt;=5.


## BAB XI. PENERAPAN DAN LATIHAN 

Contoh 90. Umur adik x tahun; kakak 4 tahun lebih tua; jumlah umur 30.
Model: x+(x+4)=30.


\>:: solve(x+(x+4)=30,x)


    
                                   [x = 13]
    

Interpretasi: x=13; kakak 17 tahun.


Contoh 91. Lebar persegi panjang x, panjang x+3, keliling 30 cm. Model: 2*(x+x+3)=30.


\>:: solve(2\*(x+x+3)=30,x)


    
                                   [x = 6]
    

Interpretasi: lebar 6 cm dan panjang 9 cm.


Contoh 92. Dua buku dan pena berharga 19 ribu; satu buku dan pena 11 ribu. Model:
[2*b+p=19,b+p=11].


\>:: solve([2\*b+p=19,b+p=11],[b,p])


    
                               [[b = 8, p = 3]]
    

Interpretasi: b=8 ribu dan p=3 ribu.


Contoh 93. Tiket 25 ribu, anggaran 200 ribu, banyak tiket x. Model: 25*x=200.


\>:: solve(25\*x=200,x)


    
                                   [x = 8]
    

Interpretasi: x&lt;=8; paling banyak 8 tiket.


Contoh 94. Tinggi h(t)=-5*t^2+20*t. Tentukan batas tinggi nol. Model: -5*t^2+20*t=0.


\>:: solve(-5\*t^2+20\*t=0,x)


    
                                      []
    

Interpretasi: akar t=0 dan t=4; tinggi positif pada 0&lt;t&lt;4.


Contoh 95. Luas persegi panjang 40; lebar x dan panjang x+3. Model: x*(x+3)=40.


\>:: solve(x\*(x+3)=40,x)


    
                               [x = - 8, x = 5]
    

Interpretasi: x=5 diterima, x=-8 ditolak.


LATIHAN MANDIRI Selesaikan.
7*x-9=26
4*(2*x+1)=3*x+18
x^2-9*x+20=0
2*x^2+x-6=0
x^3-4*x^2-x+4=0
(x+2)/(x-3)=2
sqrt(3*x+1)=4
6*x-5&gt;2*x+7
-3*x+4&lt;=13
x^2-7*x+10&gt;=0
(x-4)/(x+2)&lt;0
abs(2*x-1)&lt;=5


KESIMPULAN
Persamaan linear diselesaikan dengan mengisolasi variabel; persamaan kuadrat dengan
faktorisasi atau rumus kuadrat; dan polinom dengan pemfaktoran. Persamaan
rasional/irasional membutuhkan pemeriksaan domain. Pertidaksamaan memerlukan analisis
tanda interval dan bukan solve() langsung pada versi EMT ini. EMT membantu perhitungan,
tetapi penjelasan manual tetap diperlukan. LEMBAR PENGAYAAN 1 Ulangi strategi: tentukan
bentuk, cari titik kritis/akar, lakukan operasi setara, lalu periksa domain dan makna
solusi.


\>:: solve(3\*x+1=0,x)


    
                                         1
                                  [x = - -]
                                         3
    

\>:: factor(x^2-4\*x+3)


    
                               (x - 3) (x - 1)
    

\>:: solve(x^2-4\*x+3=0,x)


    
                                [x = 3, x = 1]
    

\>:: solve(2\*x-1=0,x)


    
                                        1
                                   [x = -]
                                        2
    

\>:: factor(x^2-2\*x+1)


    
                                          2
                                   (x - 1)
    

\>:: solve(x^2-2\*x+1=0,x)


    
                                   [x = 1]
    

LEMBAR PENGAYAAN 2 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(4\*x+2=0,x)


    
                                         1
                                  [x = - -]
                                         2
    

\>:: factor(x^2-5\*x+4)


    
                               (x - 4) (x - 1)
    

\>:: solve(x^2-5\*x+4=0,x)


    
                                [x = 1, x = 4]
    

\>:: solve(3\*x-2=0,x)


    
                                        2
                                   [x = -]
                                        3
    

\>:: factor(x^2-4\*x+4)


    
                                          2
                                   (x - 2)
    

\>:: solve(x^2-4\*x+4=0,x)


    
                                   [x = 2]
    

LEMBAR PENGAYAAN 3 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(5\*x+3=0,x)


    
                                         3
                                  [x = - -]
                                         5
    

\>:: factor(x^2-6\*x+5)


    
                               (x - 5) (x - 1)
    

\>:: solve(x^2-6\*x+5=0,x)


    
                                [x = 1, x = 5]
    

\>:: solve(4\*x-3=0,x)


    
                                        3
                                   [x = -]
                                        4
    

\>:: factor(x^2-6\*x+9)


    
                                          2
                                   (x - 3)
    

\>:: solve(x^2-6\*x+9=0,x)


    
                                   [x = 3]
    

LEMBAR PENGAYAAN 4 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(6\*x+4=0,x)


    
                                         2
                                  [x = - -]
                                         3
    

\>:: factor(x^2-7\*x+6)


    
                               (x - 6) (x - 1)
    

\>:: solve(x^2-7\*x+6=0,x)


    
                                [x = 6, x = 1]
    

\>:: solve(5\*x-4=0,x)


    
                                        4
                                   [x = -]
                                        5
    

\>:: factor(x^2-8\*x+16)


    
                                          2
                                   (x - 4)
    

\>:: solve(x^2-8\*x+16=0,x)


    
                                   [x = 4]
    

LEMBAR PENGAYAAN 5 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(7\*x+5=0,x)


    
                                         5
                                  [x = - -]
                                         7
    

\>:: factor(x^2-8\*x+7)


    
                               (x - 7) (x - 1)
    

\>:: solve(x^2-8\*x+7=0,x)


    
                                [x = 1, x = 7]
    

\>:: solve(6\*x-5=0,x)


    
                                        5
                                   [x = -]
                                        6
    

\>:: factor(x^2-10\*x+25)


    
                                          2
                                   (x - 5)
    

\>:: solve(x^2-10\*x+25=0,x)


    
                                   [x = 5]
    

LEMBAR PENGAYAAN 6 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(8\*x+6=0,x)


    
                                         3
                                  [x = - -]
                                         4
    

\>:: factor(x^2-9\*x+8)


    
                               (x - 8) (x - 1)
    

\>:: solve(x^2-9\*x+8=0,x)


    
                                [x = 1, x = 8]
    

\>:: solve(7\*x-6=0,x)


    
                                        6
                                   [x = -]
                                        7
    

\>:: factor(x^2-12\*x+36)


    
                                          2
                                   (x - 6)
    

\>:: solve(x^2-12\*x+36=0,x)


    
                                   [x = 6]
    

LEMBAR PENGAYAAN 7 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(9\*x+7=0,x)


    
                                         7
                                  [x = - -]
                                         9
    

\>:: factor(x^2-10\*x+9)


    
                               (x - 9) (x - 1)
    

\>:: solve(x^2-10\*x+9=0,x)


    
                                [x = 9, x = 1]
    

\>:: solve(8\*x-7=0,x)


    
                                        7
                                   [x = -]
                                        8
    

\>:: factor(x^2-14\*x+49)


    
                                          2
                                   (x - 7)
    

\>:: solve(x^2-14\*x+49=0,x)


    
                                   [x = 7]
    

LEMBAR PENGAYAAN 8 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(10\*x+8=0,x)


    
                                         4
                                  [x = - -]
                                         5
    

\>:: factor(x^2-11\*x+10)


    
                               (x - 10) (x - 1)
    

\>:: solve(x^2-11\*x+10=0,x)


    
                               [x = 10, x = 1]
    

\>:: solve(9\*x-8=0,x)


    
                                        8
                                   [x = -]
                                        9
    

\>:: factor(x^2-16\*x+64)


    
                                          2
                                   (x - 8)
    

\>:: solve(x^2-16\*x+64=0,x)


    
                                   [x = 8]
    

LEMBAR PENGAYAAN 9 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(11\*x+9=0,x)


    
                                         9
                                  [x = - --]
                                         11
    

\>:: factor(x^2-12\*x+11)


    
                               (x - 11) (x - 1)
    

\>:: solve(x^2-12\*x+11=0,x)


    
                               [x = 1, x = 11]
    

\>:: solve(10\*x-9=0,x)


    
                                        9
                                   [x = --]
                                        10
    

\>:: factor(x^2-18\*x+81)


    
                                          2
                                   (x - 9)
    

\>:: solve(x^2-18\*x+81=0,x)


    
                                   [x = 9]
    

LEMBAR PENGAYAAN 10 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(12\*x+10=0,x)


    
                                         5
                                  [x = - -]
                                         6
    

\>:: factor(x^2-13\*x+12)


    
                               (x - 12) (x - 1)
    

\>:: solve(x^2-13\*x+12=0,x)


    
                               [x = 12, x = 1]
    

\>:: solve(11\*x-10=0,x)


    
                                        10
                                   [x = --]
                                        11
    

\>:: factor(x^2-20\*x+100)


    
                                          2
                                  (x - 10)
    

\>:: solve(x^2-20\*x+100=0,x)


    
                                   [x = 10]
    

LEMBAR PENGAYAAN 11 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(13\*x+11=0,x)


    
                                         11
                                  [x = - --]
                                         13
    

\>:: factor(x^2-14\*x+13)


    
                               (x - 13) (x - 1)
    

\>:: solve(x^2-14\*x+13=0,x)


    
                               [x = 1, x = 13]
    

\>:: solve(12\*x-11=0,x)


    
                                        11
                                   [x = --]
                                        12
    

\>:: factor(x^2-22\*x+121)


    
                                          2
                                  (x - 11)
    

\>:: solve(x^2-22\*x+121=0,x)


    
                                   [x = 11]
    

LEMBAR PENGAYAAN 12 Ulangi strategi: tentukan bentuk, cari titik kritis/akar, lakukan
operasi setara, lalu periksa domain dan makna solusi.


\>:: solve(14\*x+12=0,x)


    
                                         6
                                  [x = - -]
                                         7
    

\>:: factor(x^2-15\*x+14)


    
                               (x - 14) (x - 1)
    

\>:: solve(x^2-15\*x+14=0,x)


    
                               [x = 1, x = 14]
    

\>:: solve(13\*x-12=0,x)


    
                                        12
                                   [x = --]
                                        13
    

\>:: factor(x^2-24\*x+144)


    
                                          2
                                  (x - 12)
    

\>:: solve(x^2-24\*x+144=0,x)


    
                                   [x = 12]
    

LATIHAN TAMBAHAN: PERSAMAAN LINEAR
Soal tambahan 1: 3x-3=2x-8.


\>&solve(3\*x-3=2\*x-8,x)


    
                                  [x = - 5]
    

Soal tambahan 2: 4x-2=3x-6.


\>$solve(4\*x-2=3\*x-6,x)


$$\left[ x=-4 \right] $$Soal tambahan 3: 5x-1=4x-4.


\>$solve(5\*x-1=4\*x-4,x)


$$\left[ x=-3 \right] $$Soal tambahan 4: 6x+0=1x-10.


\>$solve(6\*x+0=1\*x-10,x)


$$\left[ x=-2 \right] $$Soal tambahan 5: 7x+1=2x-4.


\>$solve(7\*x+1=2\*x-4,x)


$$\left[ x=-1 \right] $$Soal tambahan 6: 8x+2=3x+2.


\>$solve(8\*x+2=3\*x+2,x)


$$\left[ x=0 \right] $$Soal tambahan 7: 2x+3=4x+1.


\>$solve(2\*x+3=4\*x+1,x)


$$\left[ x=1 \right] $$Soal tambahan 8: 3x+4=1x+8.


\>$solve(3\*x+4=1\*x+8,x)


$$\left[ x=2 \right] $$Soal tambahan 9: 4x-4=2x+2.


\>$solve(4\*x-4=2\*x+2,x)


$$\left[ x=3 \right] $$Soal tambahan 10: 5x-3=3x+5.


\>$solve(5\*x-3=3\*x+5,x)


$$\left[ x=4 \right] $$Soal tambahan 11: 6x-2=4x+8.


\>$solve(6\*x-2=4\*x+8,x)


$$\left[ x=5 \right] $$Soal tambahan 12: 7x-1=1x+35.


\>$solve(7\*x-1=1\*x+35,x)


$$\left[ x=6 \right] $$Soal tambahan 13: 8x+0=2x-36.


\>$solve(8\*x+0=2\*x-36,x)


$$\left[ x=-6 \right] $$Soal tambahan 14: 2x+1=3x+6.


\>$solve(2\*x+1=3\*x+6,x)


$$\left[ x=-5 \right] $$Soal tambahan 15: 3x+2=4x+6.


\>$solve(3\*x+2=4\*x+6,x)


$$\left[ x=-4 \right] $$Soal tambahan 16: 4x+3=1x-6.


\>$solve(4\*x+3=1\*x-6,x)


$$\left[ x=-3 \right] $$Soal tambahan 17: 5x+4=2x-2.


\>$solve(5\*x+4=2\*x-2,x)


$$\left[ x=-2 \right] $$Soal tambahan 18: 6x-4=3x-7.


\>$solve(6\*x-4=3\*x-7,x)


$$\left[ x=-1 \right] $$Soal tambahan 19: 7x-3=4x-3.


\>$solve(7\*x-3=4\*x-3,x)


$$\left[ x=0 \right] $$Soal tambahan 20: 8x-2=1x+5.


\>$solve(8\*x-2=1\*x+5,x)


$$\left[ x=1 \right] $$Nilai penyelesaian: x=1.


Soal tambahan 21: 2x-1=2x-1.


\>$solve(2\*x-1=2\*x-1,x)


$${\it all}$$Nilai penyelesaian: x=2.


Soal tambahan 22: 3x+0=3x+0.


\>$solve(3\*x+0=3\*x+0,x)


$${\it all}$$Nilai penyelesaian: x=3.


Soal tambahan 23: 4x+1=4x+1.


\>$solve(4\*x+1=4\*x+1,x)


$${\it all}$$Soal tambahan 24: 5x+2=1x+22.


\>$solve(5\*x+2=1\*x+22,x)


$$\left[ x=5 \right] $$Soal tambahan 25: 6x+3=2x+27.


\>$solve(6\*x+3=2\*x+27,x)


$$\left[ x=6 \right] $$Soal tambahan 26: 7x+4=3x-20.


\>$solve(7\*x+4=3\*x-20,x)


$$\left[ x=-6 \right] $$Soal tambahan 27: 8x-4=4x-24.


\>$solve(8\*x-4=4\*x-24,x)


$$\left[ x=-5 \right] $$Soal tambahan 28: 2x-3=1x-7.


\>$solve(2\*x-3=1\*x-7,x)


$$\left[ x=-4 \right] $$Soal tambahan 29: 3x-2=2x-5.


\>$solve(3\*x-2=2\*x-5,x)


$$\left[ x=-3 \right] $$Soal tambahan 30: 4x-1=3x-3.


\>$solve(4\*x-1=3\*x-3,x)


$$\left[ x=-2 \right] $$LATIHAN TAMBAHAN:
PERTIDAKSAMAAN
Soal pertidaksamaan tambahan
1: 4*x-7&gt;9. Cari titik batas dengan persamaan: 4*x-7=9.


\>$solve(4\*x-7=9,x)


$$\left[ x=4 \right] $$Soal pertidaksamaan tambahan 2: 9-3*x&lt;=0. Cari titik batas dengan persamaan: 9-3*x=0.


\>$solve(9-3\*x=0,x)


$$\left[ x=3 \right] $$Soal pertidaksamaan tambahan 3: 2*x+5&lt;17. Cari titik batas dengan persamaan: 2*x+5=17.


\>$solve(2\*x+5=17,x)


$$\left[ x=6 \right] $$Soal pertidaksamaan tambahan 4: -5*x+10&gt;0. Cari titik batas dengan persamaan: -5*x+10=0.


\>$solve(-5\*x+10=0,x)


$$\left[ x=2 \right] $$Soal pertidaksamaan tambahan 5: 3*(x-2)&gt;=x+6. Cari titik batas dengan persamaan:
3*(x-2)=x+6.


\>$solve(3\*(x-2)=x+6,x)


$$\left[ x=6 \right] $$Soal pertidaksamaan tambahan 6: x^2-4&gt;0. Cari titik batas dengan persamaan: x^2-4=0.


\>$solve(x^2-4=0,x)


$$\left[ x=-2 , x=2 \right] $$Soal pertidaksamaan tambahan 7: x^2-9&lt;=0. Cari titik batas dengan persamaan: x^2-9=0.


\>$solve(x^2-9=0,x)


$$\left[ x=-3 , x=3 \right] $$Soal pertidaksamaan tambahan 8: x^2-2*x-8&gt;0. Cari titik batas dengan persamaan:
x^2-2*x-8=0.


\>$solve(x^2-2\*x-8=0,x)


$$\left[ x=-2 , x=4 \right] $$Soal pertidaksamaan tambahan 9: x^2+x-6&lt;=0. Cari titik batas dengan persamaan: x^2+x-6=0.


\>$solve(x^2+x-6=0,x)


$$\left[ x=-3 , x=2 \right] $$Soal pertidaksamaan tambahan 10: (x-5)/(x+2)&gt;0. Cari titik batas dengan persamaan: x-5=0
dan x+2=0.


\>$solve(x-5=0,x)


$$\left[ x=5 \right] $$\>$solve(x+2=0,x)


$$\left[ x=-2 \right] $$Soal pertidaksamaan tambahan 11: (x+1)/(x-3)&lt;=0. Cari titik batas dengan persamaan: x+1=0
dan x-3=0.


\>$solve(x+1=0,x)


$$\left[ x=-1 \right] $$\>$solve(x-3=0,x)


$$\left[ x=3 \right] $$