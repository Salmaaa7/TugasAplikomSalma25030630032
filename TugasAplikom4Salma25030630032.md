# PENGGAMBARAN GRAFIK 2D DENGAN EULER MATH TOOLBOX (EMT)


NIM  : 25030630032


Penggambaran grafik dua dimensi (2D) pada Euler Math Toolbox (EMT)
merupakan sarana visual untuk memahami hubungan antara variabel bebas
dan variabel terikat pada bidang koordinat Kartesius maupun bidang
kompleks. Melalui grafik, karakteristik penting suatu fungsi seperti
titik potong sumbu, interval naik dan turun, nilai ekstrem lokal,
kecekungan, simetri, asimtot, serta daerah penyelesaian dapat diamati
secara langsung sebelum dibuktikan secara analitik.


## 1. Menggambar Grafik Fungsi Satu Variabel dalam Bentuk Ekspresi

Langsung Fungsi satu variabel y = f(x) dapat langsung digambar
menggunakan perintah plot2d("ekspresi", a, b), dengan a adalah batas
bawah domain x dan b adalah batas atas domain x yang ditampilkan.
Penulisan ekspresi langsung dilakukan di dalam tanda kutip ganda tanpa
perlu mendefinisikan fungsi terlebih dahulu.


Contoh 1.1: Menggambar grafik fungsi kuadrat f(x) = x^2 - 4 pada
interval [-4, 4].


\>plot2d("x^2-4", -4, 4):


![images/TugasAplikom4Salma25030630032-001.png](images/TugasAplikom4Salma25030630032-001.png)

Analisis 1.1: Grafik berbentuk parabola terbuka ke atas dengan titik puncak minimum di (0, -4).
Kurva memotong sumbu x di titik (-2, 0) dan (2, 0), memotong sumbu y di (0, -4), serta simetris
terhadap sumbu y (x = 0).


Contoh 1.2: Menggambar fungsi trigonometri f(x) = sin(x) pada interval [-2*pi, 2*pi].


\>plot2d("sin(x)", -2\*pi, 2\*pi):


![images/TugasAplikom4Salma25030630032-002.png](images/TugasAplikom4Salma25030630032-002.png)

Analisis 1.2: Grafik berupa gelombang sinusoidal periodik dengan periode 2*pi, amplitudo 1,
nilai maksimum 1, dan nilai minimum -1. Kurva melalui titik asal (0, 0) dan simetris terhadap titik asal.


Contoh 1.3: Menggambar fungsi eksponensial teredam f(x) = exp(-0.4*x)*cos(2*x) pada interval [0, 10].


\>plot2d("exp(-0.4\*x)\*cos(2\*x)", 0, 10):


![images/TugasAplikom4Salma25030630032-003.png](images/TugasAplikom4Salma25030630032-003.png)

Analisis 1.3: Grafik menunjukkan osilasi kosinus yang amplitudonya menyusut secara eksponensial
seiring bertambahnya nilai x, memotong sumbu y di (0, 1), dan mendekati sumbu x sebagai asimtot datar.


## 2. Menggambar Grafik Fungsi Satu Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi

Rumus fungsi dapat disimpan terlebih dahulu ke dalam sebuah variabel string (ekspresi) menggunakan
operator ":=", kemudian nama variabel tersebut dipanggil di dalam perintah plot2d.
Pendekatan ini sangat efisien apabila ekspresi fungsi yang sama akan digunakan berulang kali pada
berbagai interval atau operasi perhitungan lainnya.


Contoh 2.1: Menyimpan ekspresi polinomial kubik ke variabel fexpr dan menggambarnya pada [-2.5, 2.5].


\>fexpr := "x^3 - 3\*x + 1";

\>plot2d(fexpr, -2.5, 2.5):


![images/TugasAplikom4Salma25030630032-004.png](images/TugasAplikom4Salma25030630032-004.png)

Analisis 2.1: Polinom kubik memiliki tiga titik potong sumbu x pada interval [-2.5, 2.5], memotong
sumbu y di (0, 1), memiliki maksimum lokal di x = -1 (y = 3) dan minimum lokal di x = 1 (y = -1).


Contoh 2.2: Menyimpan ekspresi fungsi rasional ke dalam variabel gexpr dan menggambarnya pada [-5, 5].


\>gexpr := "(2\*x + 1)/(x^2 + 1)";

\>plot2d(gexpr, -5, 5):


![images/TugasAplikom4Salma25030630032-005.png](images/TugasAplikom4Salma25030630032-005.png)

Analisis 2.2: Karena penyebut x^2 + 1 selalu positif untuk semua x bilangan real, fungsi terdefinisi
di seluruh domain tanpa asimtot tegak, memotong sumbu x di (-0.5, 0), dan memiliki asimtot datar y = 0.


Contoh 2.3: Menyimpan ekspresi fungsi nilai mutlak bergeser ke variabel hexpr pada [-4, 6].


\>hexpr := "abs(x - 1) - 2";

\>plot2d(hexpr, -4, 6):


![images/TugasAplikom4Salma25030630032-006.png](images/TugasAplikom4Salma25030630032-006.png)

Analisis 2.3: Grafik berbentuk huruf V dengan titik sudut (minimum global) di (1, -2), memotong
sumbu x di (-1, 0) dan (3, 0), memotong sumbu y di (0, -1), serta simetris terhadap garis x = 1.


## 3. Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan sebagai Fungsi Numerik

Fungsi numerik didefinisikan menggunakan definisi sebaris (one-line function) dengan ":=" maupun blok
prosedur multi-baris menggunakan kata kunci "function ... endfunction". Ketika memanggil fungsi numerik
ke dalam plot2d, cukup tuliskan nama fungsinya di dalam tanda kutip tanpa menuliskan argumen "(x)".


Contoh 3.1: Definisi fungsi numerik sebaris untuk polinom derajat empat fnum(x) = x^4 - 4*x^2 + 2.


\>function fnum(x) := x^4 - 4\*x^2 + 2

\>plot2d("fnum", -2.5, 2.5):


![images/TugasAplikom4Salma25030630032-007.png](images/TugasAplikom4Salma25030630032-007.png)

Analisis 3.1: Fungsi pangkat genap simetris terhadap sumbu y, memiliki maksimum lokal di (0, 2)
dan dua titik minimum global di (-sqrt(2), -2) dan (sqrt(2), -2), serta memotong sumbu x di empat titik.


Contoh 3.2: Definisi fungsi numerik multi-baris dengan struktur percabangan (fungsi sepotong-sepotong).


\>function fpotong(x) ...


      if x < 0 then return x^2;
      elseif x <= 2 then return x;
      else return 4 - x;
      endif;
    endfunction
</pre>
\>plot2d("fpotong", -3, 5):


![images/TugasAplikom4Salma25030630032-008.png](images/TugasAplikom4Salma25030630032-008.png)

Analisis 3.2: Grafik terbagi menjadi tiga segmen sesuai aturan domain: kurva parabola untuk x &lt; 0,
garis lurus naik y = x pada [0, 2], dan garis lurus turun y = 4 - x untuk x &gt; 2.


Contoh 3.3: Definisi fungsi numerik untuk fungsi rasional terpotong/terbatas gnum(x).


\>function gnum(x) := sqrt(abs(x^2 - 4))

\>plot2d("gnum", -4, 4):


![images/TugasAplikom4Salma25030630032-009.png](images/TugasAplikom4Salma25030630032-009.png)

Analisis 3.3: Nilai di dalam akar selalu tak negatif berkat fungsi abs(), menghasilkan kurva
yang menyentuh sumbu x di titik (-2, 0) dan (2, 0) serta memiliki puncak lokal di (0, 2).


## 4. Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan sebagai Fungsi Simbolik

Fungsi simbolik didefinisikan menggunakan operator "&amp;=" yang terhubung dengan mesin aljabar komputer
(Maxima) di dalam EMT. Keunggulan fungsi simbolik adalah kemampuannya untuk diturunkan, diintegralkan,
atau disederhanakan secara eksak sebelum langsung divisualisasikan dengan plot2d.


Contoh 4.1: Mendefinisikan fungsi simbolik fsym(x) = x^3 - 6*x^2 + 9*x + 1 dan menggambarnya.


\>function fsym(x) &= x^3 - 6\*x^2 + 9\*x + 1


    
                              3      2
                             x  - 6 x  + 9 x + 1
    

\>plot2d("fsym", -1, 5):


![images/TugasAplikom4Salma25030630032-010.png](images/TugasAplikom4Salma25030630032-010.png)

Analisis 4.1: Kurva kubik meningkat hingga mencapai maksimum lokal di (1, 5), kemudian menurun
menuju minimum lokal di (3, 1), dan kembali naik menuju tak hingga untuk x &gt; 3.


Contoh 4.2: Menghitung turunan pertama secara simbolik dfsym(x) dan menggambar grafiknya.


\>function dfsym(x) &= diff(fsym(x), x)


    
                                  2
                               3 x  - 12 x + 9
    

\>plot2d("dfsym", -1, 5):


![images/TugasAplikom4Salma25030630032-011.png](images/TugasAplikom4Salma25030630032-011.png)

Analisis 4.2: Turunan pertama dfsym(x) = 3*x^2 - 12*x + 9 berupa parabola terbuka ke atas yang
memotong sumbu x di x = 1 dan x = 3, tepat pada absis titik ekstrem fungsi asalnya fsym(x).


Contoh 4.3: Menghitung integral tak tentu simbolik intsym(x) dan menggambar hasilnya.


\>function intsym(x) &= integrate(x^2 - 1, x)


    
                                     3
                                    x
                                    -- - x
                                    3
    

\>plot2d("intsym", -3, 3):


![images/TugasAplikom4Salma25030630032-012.png](images/TugasAplikom4Salma25030630032-012.png)

Analisis 4.3: Integral dari x^2 - 1 menghasilkan fungsi kubik (x^3)/3 - x yang simetris terhadap
titik asal (0, 0) dan memotong sumbu x di x = -sqrt(3), x = 0, dan x = sqrt(3).


## 5. Menggambar Beberapa Kurva Sekaligus

Beberapa fungsi dapat digambar secara serentak dalam satu perintah plot2d dengan menggabungkan
ekspresi-ekspresi fungsi ke dalam satu vektor baris string berbentuk ["f1(x)", "f2(x)", "f3(x)"].
EMT secara otomatis memberikan warna yang berbeda pada setiap kurva agar mudah dibedakan.


Contoh 5.1: Menggambar tiga jenis fungsi berbeda (kuadrat, linear naik, dan linear turun) sekaligus.


\>plot2d(["x^2", "2\*x + 1", "-x + 3"], -3, 3):


![images/TugasAplikom4Salma25030630032-013.png](images/TugasAplikom4Salma25030630032-013.png)

Analisis 5.1: Ketiga kurva digambar pada rentang x yang sama [-3, 3], memperlihatkan titik-titik
perpotongan antara parabola y = x^2 dengan kedua garis lurus tersebut secara langsung.


Contoh 5.2: Menggambar perbandingan fungsi trigonometri sin(x), cos(x), dan penjumlahannya.


\>plot2d(["sin(x)", "cos(x)", "sin(x) + cos(x)"], -pi, pi):


![images/TugasAplikom4Salma25030630032-014.png](images/TugasAplikom4Salma25030630032-014.png)

Analisis 5.2: Penjumlahan sin(x) + cos(x) menghasilkan gelombang sinusoidal baru dengan amplitudo
lebih besar yaitu sqrt(2) sekitar 1,414 dan pergeseran fase sejauh pi/4 ke kiri.


Contoh 5.3: Membandingkan pertumbuhan fungsi linear, kuadrat, dan eksponensial pada [0, 3].


\>plot2d(["2\*x", "x^2", "2^x"], 0, 3):


![images/TugasAplikom4Salma25030630032-015.png](images/TugasAplikom4Salma25030630032-015.png)

Analisis 5.3: Pada interval awal fungsi linear berada di atas, namun untuk x yang lebih besar
fungsi eksponensial 2^x tumbuh paling cepat melampaui fungsi kuadrat dan linear.


## 6. Menggambar Beberapa Kurva dalam Satu Bidang Koordinat

Selain menggunakan vektor string dalam satu perintah, beberapa kurva juga dapat ditambahkan secara
bertahap ke dalam satu bidang koordinat yang sama menggunakan parameter "&gt;add" pada perintah plot2d
berikutnya. Metode ini berguna untuk menggabungkan kurva fungsi, garis asimtot, maupun titik khusus.


Contoh 6.1: Menggambar dua parabola saling berlawanan arah dan satu garis pemotong secara bertahap.


\>plot2d("x^2 - 2", -3, 3, color=blue);

\>plot2d("-x^2 + 2", -3, 3, color=red, \>add);

\>plot2d("0.5\*x", -3, 3, color=green, \>add):


![images/TugasAplikom4Salma25030630032-016.png](images/TugasAplikom4Salma25030630032-016.png)

Analisis 6.1: Kedua parabola berpotongan di (-sqrt(2), 0) dan (sqrt(2), 0), sedangkan garis
y = 0.5*x memotong kedua parabola tersebut di empat titik berbeda pada bidang koordinat yang sama.


Contoh 6.2: Menambahkan titik-titik perpotongan secara eksplisit pada grafik dua kurva.


\>plot2d(["x^2", "x + 2"], -2.5, 3.5);

\>plot2d([-1, 2], [1, 4], \>points, color=red, \>add):


![images/TugasAplikom4Salma25030630032-017.png](images/TugasAplikom4Salma25030630032-017.png)

Analisis 6.2: Parameter "&gt;points" dan "&gt;add" menandai koordinat titik potong eksak (-1, 1) dan
(2, 4) di atas kurva y = x^2 dan garis y = x + 2 yang telah digambar sebelumnya.


Contoh 6.3: Menggambar fungsi rasional beserta garis asimtot tegak dan datarnya dalam satu bidang.


\>plot2d("1/(x - 1) + 2", a=-3, b=5, c=-4, d=8, color=blue);

\>plot2d("2", a=-3, b=5, color=red, style="--", \>add);

\>plot2d([1, 1], [-4, 8], color=red, style="--", \>add):


![images/TugasAplikom4Salma25030630032-018.png](images/TugasAplikom4Salma25030630032-018.png)

Analisis 6.3: Garis putus-putus merah menunjukkan asimtot datar y = 2 dan asimtot tegak x = 1
yang menjadi batas pendekatan kurva hiperbola biru tanpa pernah disentuh.


## 7. Menuliskan Label Sumbu Koordinat, Label Kurva, dan Keterangan Kurva (Legend)

Agar grafik informatif dan mudah dibaca, judul utama ditambahkan melalui parameter title="...",
nama sumbu melalui xl="..." dan yl="...", kotak legenda melalui fungsi textbox([...]), serta teks
anotasi pada titik tertentu menggunakan perintah label("teks", x, y).


Contoh 7.1: Grafik perbandingan fungsi sinus dan kosinus lengkap dengan judul, label sumbu, dan legenda.


\>plot2d(["sin(x)", "cos(x)"], a=-pi, b=pi, color=[blue, red], ...  
\>     title="Perbandingan Grafik Sinus dan Kosinus", ...  
\>     xl="Sudut x (radian)", yl="Nilai Fungsi f(x)");

\>textbox(["Biru : y = sin(x)", "Merah: y = cos(x)"], x=0.45, y=0.05):


![images/TugasAplikom4Salma25030630032-019.png](images/TugasAplikom4Salma25030630032-019.png)

Analisis 7.1: Judul berada di bagian atas, sumbu mendatar dan tegak memiliki keterangan satuan
yang jelas, dan kotak legenda di sudut grafik membedakan kedua kurva secara akurat.


Contoh 7.2: Menambahkan label titik langsung di dalam bidang grafik menggunakan perintah label().


\>plot2d("x^2 - 4\*x + 3", a=0, b=4, title="Identifikasi Titik Penting Parabola", xl="Sumbu x", yl="Sumbu y");

\>plot2d([1, 3, 2], [0, 0, -1], \>points, color=red, \>add);

\>label("Akar (1,0)", 0.7, 0.4);

\>label("Akar (3,0)", 2.8, 0.4);

\>label("Puncak (2,-1)", 2, -1.4):


![images/TugasAplikom4Salma25030630032-020.png](images/TugasAplikom4Salma25030630032-020.png)

Analisis 7.2: Perintah label() menempatkan keterangan koordinat tepat di dekat masing-masing titik
penting sehingga pembaca dapat langsung mengetahui akar persamaan dan titik puncak parabola.


Contoh 7.3: Grafik model pertumbuhan populasi dengan judul, label sumbu, dan legenda terperinci.


\>plot2d(["100\*exp(0.2\*x)", "100\*exp(0.1\*x)"], a=0, b=10, color=[blue, green], ...  
\>     title="Model Pertumbuhan Eksponensial", ...  
\>     xl="Waktu t (tahun)", yl="Jumlah Populasi P(t)");

\>textbox(["Biru : Laju r = 20%", "Hijau: Laju r = 10%"], x=0.05, y=0.05):


![images/TugasAplikom4Salma25030630032-021.png](images/TugasAplikom4Salma25030630032-021.png)

Analisis 7.3: Penggunaan judul, label sumbu, dan legenda memberikan konteks terapan yang jelas
pada kurva eksponensial untuk membandingkan dua laju pertumbuhan berbeda.


## 8. Mengatur Ukuran Gambar, Format (Style), dan Warna Kurva

Tampilan visual grafik dapat disesuaikan menggunakan parameter color (nama warna atau kode RGB),
style (jenis garis: "-" garis penuh, "--" garis putus-putus, "." titik-titik, "-." titik-garis),
thickness (ketebalan garis), serta fungsi aspect() untuk mengatur rasio lebar dan tinggi gambar.


Contoh 8.1: Kustomisasi warna, jenis garis (style), dan ketebalan garis (thickness) pada tiga kurva.


\>plot2d(["x^2", "2\*x^2", "0.5\*x^2"], a=-3, b=3, ...  
\>     color=[red, blue, green], ...  
\>     style=["-", "--", "-."], ...  
\>     thickness=[3, 2, 2], ...  
\>     title="Variasi Warna, Style, dan Ketebalan Kurva");

\>textbox(["Merah: x^2 (tebal penuh)", "Biru : 2x^2 (putus-putus)", "Hijau: 0.5x^2 (titik-garis)"], x=0.35, y=0.05):


![images/TugasAplikom4Salma25030630032-022.png](images/TugasAplikom4Salma25030630032-022.png)

Analisis 8.1: Perbedaan warna, gaya garis, dan ketebalan memudahkan identifikasi kurva bahkan
apabila dokumen dicetak dalam mode hitam-putih (grayscale).


Contoh 8.2: Mengatur rasio aspek gambar menjadi melebar (aspect = 1.6) dengan garis kisi (grid).


\>aspect(1.6);

\>plot2d("sin(2\*x)\*cos(x)", a=-pi, b=pi, color=rgb(0.6, 0.1, 0.7), thickness=2.5, grid=1, ...  
\>     title="Pengaturan Rasio Aspek Melebar (1.6)"):


![images/TugasAplikom4Salma25030630032-023.png](images/TugasAplikom4Salma25030630032-023.png)

\>aspect(); // Mengembalikan ukuran rasio gambar ke pengaturan standar


Analisis 8.2: Fungsi aspect(1.6) membuat bidang koordinat melebar secara horizontal sehingga
gelombang trigonometri berfrekuensi tinggi terlihat lebih renggang dan mudah diamati.


Contoh 8.3: Mengatur rasio aspek bujur sangkar (aspect = 1) dengan warna kustom rgb().


\>aspect(1);

\>plot2d("x^3 - 4\*x", a=-2.5, b=2.5, color=rgb(0.8, 0.2, 0.1), thickness=3, ...  
\>     title="Rasio Aspek 1:1 dan Warna Kustom RGB"):


![images/TugasAplikom4Salma25030630032-024.png](images/TugasAplikom4Salma25030630032-024.png)

\>aspect();


Analisis 8.3: Pengaturan aspect(1) memastikan skala satuan pada sumbu x dan sumbu y proporsional,
sementara fungsi rgb() menghasilkan warna merah bata yang kontras.


## 9. Menggambar Sekumpulan Kurva dengan Satu Perintah plot2d

Sekumpulan kurva (keluarga fungsi / family of curves) yang memiliki bentuk rumus serupa namun
berbeda nilai parameternya dapat digambar sekaligus dalam satu perintah plot2d(x, Y) dengan
memanfaatkan vektorisasi matriks di EMT.


Contoh 9.1: Menggambar keluarga kurva parabola y = a*x^2 untuk enam nilai parameter a sekaligus.


\>a = [-2; -1; -0.5; 0.5; 1; 2];

\>x = linspace(-3, 3, 200);

\>plot2d(x, a\*x^2, title="Keluarga Kurva Parabola y = a\*x^2", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-025.png](images/TugasAplikom4Salma25030630032-025.png)

Analisis 9.1: Melalui perkalian vektor kolom a dengan vektor baris x^2, enam parabola dengan
arah bukaan dan kelengkungan berbeda terbentuk dalam satu langkah eksekusi.


Contoh 9.2: Menggambar keluarga kurva pergeseran fase gelombang y = sin(x + c) untuk lima nilai c.


\>c = [0; pi/6; pi/3; pi/2; 2\*pi/3];

\>x = linspace(-pi, pi, 200);

\>plot2d(x, sin(x + c), title="Keluarga Kurva Gelombang y = sin(x + c)", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-026.png](images/TugasAplikom4Salma25030630032-026.png)

Analisis 9.2: Setiap penambahan nilai parameter fase c menggeser kurva sinusoidal secara teratur
ke arah kiri sejauh c radian tanpa mengubah amplitudo maupun periodenya.


Contoh 9.3: Menggambar keluarga kurva eksponensial peluruhan y = exp(-k*x) untuk berbagai laju k.


\>k = [0.2; 0.5; 1.0; 1.5; 2.5];

\>x = linspace(0, 5, 200);

\>plot2d(x, exp(-k\*x), title="Keluarga Kurva Peluruhan y = exp(-k\*x)", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-027.png](images/TugasAplikom4Salma25030630032-027.png)

Analisis 9.3: Seluruh kurva berawal dari titik (0, 1), dan semakin besar nilai parameter k maka
semakin curam penurunan kurva menuju asimtot datar y = 0.


## 10. Membuat Gambar Kurva yang Bersifat Interaktif

EMT mendukung pembuatan grafik interaktif menggunakan fungsi dragvalues(), yang memungkinkan
pengguna menggeser nilai parameter secara langsung melalui penggeser (slider) di layar untuk
mengamati perubahan bentuk grafik secara waktu nyata (real-time).


Contoh 10.1: Fungsi interaktif pengatur amplitudo (A) dan frekuensi (w) pada gelombang y = A*sin(w*x).


\>function grafikgelombang(v) ...


      A = v[1]; w = v[2];
      x = linspace(-2*pi, 2*pi, 300);
      plot2d(x, A*sin(w*x), a=-2*pi, b=2*pi, c=-5, d=5, color=blue, thickness=2, ...
        title="Interaktif: y = " + print(A, 2) + "*sin(" + print(w, 2) + "*x)");
    endfunction
</pre>
\>grafikgelombang([2.5, 1.5]):


![images/TugasAplikom4Salma25030630032-028.png](images/TugasAplikom4Salma25030630032-028.png)

Catatan Interaktif 10.1: Untuk mengaktifkan slider interaktif saat menggunakan EMT secara langsung,
jalankan baris berikut (hilangkan tanda // di awal baris):


Contoh 10.2: Fungsi interaktif pengatur titik puncak parabola (h, k) pada y = (x - h)^2 + k.


\>function grafikparabola(v) ...


      h = v[1]; k = v[2];
      x = linspace(-5, 5, 300);
      plot2d(x, (x - h)^2 + k, a=-5, b=5, c=-5, d=10, color=red, thickness=2, ...
        title="Interaktif: y = (x - " + print(h, 2) + ")^2 + " + print(k, 2));
    endfunction
</pre>
\>grafikparabola([1.5, -2]):


![images/TugasAplikom4Salma25030630032-029.png](images/TugasAplikom4Salma25030630032-029.png)

Catatan Interaktif 10.2: Baris perintah slider untuk menggeser titik puncak (h, k) secara langsung:


Contoh 10.3: Fungsi interaktif pengatur gradien (m) dan konstanta (c) pada garis lurus y = m*x + c.


\>function grafikgaris(v) ...


      m = v[1]; c = v[2];
      x = linspace(-5, 5, 200);
      plot2d(x, m*x + c, a=-5, b=5, c=-10, d=10, color=green, thickness=2, ...
        title="Interaktif: y = " + print(m, 2) + "*x + " + print(c, 2));
    endfunction
</pre>
\>grafikgaris([1.5, 2]):


![images/TugasAplikom4Salma25030630032-030.png](images/TugasAplikom4Salma25030630032-030.png)

Analisis 10.1-10.3: Mekanisme interaktif pada EMT memisahkan fungsi penggambaran dengan vektor
parameter v sehingga perubahan parameter langsung memperbarui judul dan bentuk kurva seketika.


## 11. Menggambar Kurva Fungsi Parametrik

Kurva parametrik dinyatakan dalam bentuk x = x(t) dan y = y(t) dengan t sebagai parameter pada
interval [a, b]. Di EMT, kurva parametrik digambar dengan mendefinisikan vektor parameter t
terlebih dahulu lalu memanggil plot2d(x(t), y(t), ...).


Contoh 11.1: Menggambar lingkaran berjari-jari 3 dengan persamaan x = 3*cos(t) dan y = 3*sin(t).


\>t = linspace(0, 2\*pi, 300);

\>plot2d(3\*cos(t), 3\*sin(t), r=3.5, color=blue, thickness=2, ...  
\>     title="Lingkaran Parametrik Jari-jari 3"):


![images/TugasAplikom4Salma25030630032-031.png](images/TugasAplikom4Salma25030630032-031.png)

Analisis 11.1: Untuk t dari 0 hingga 2*pi, titik (3*cos(t), 3*sin(t)) menempuh satu putaran penuh
berlawanan arah jarum jam membentuk lingkaran berpusat di (0, 0) dengan jari-jari 3.


Contoh 11.2: Menggambar kurva Lissajous dengan x = sin(3*t) dan y = sin(4*t).


\>t = linspace(0, 2\*pi, 400);

\>plot2d(sin(3\*t), sin(4\*t), r=1.2, color=red, thickness=2, ...  
\>     title="Kurva Parametrik Lissajous (3:4)"):


![images/TugasAplikom4Salma25030630032-032.png](images/TugasAplikom4Salma25030630032-032.png)

Analisis 11.2: Perbandingan frekuensi 3:4 antara komponen horizontal dan vertikal menghasilkan
simpul-simpul gelombang tertutup yang simetris terhadap kedua sumbu koordinat.


Contoh 11.3: Menggambar kurva Spiral Archimedes x = t*cos(t) dan y = t*sin(t) untuk t in [0, 6*pi].


\>t = linspace(0, 6\*pi, 500);

\>plot2d(t\*cos(t), t\*sin(t), r=20, color=green, thickness=2, ...  
\>     title="Kurva Spiral Archimedes"):


![images/TugasAplikom4Salma25030630032-033.png](images/TugasAplikom4Salma25030630032-033.png)

Analisis 11.3: Jarak titik dari pusat koordinat bertambah secara linear seiring meningkatnya sudut t,
membentuk tiga putaran spiral yang melebar secara seragam.


Contoh 11.4: Menggambar kurva Sikloida x = t - sin(t) dan y = 1 - cos(t) pada interval [0, 4*pi].


\>t = linspace(0, 4\*pi, 400);

\>plot2d(t - sin(t), 1 - cos(t), a=0, b=13, c=0, d=3, color=rgb(0.6, 0.1, 0.7), thickness=2, ...  
\>     title="Kurva Sikloida (Lintasan Titik pada Roda)"):


![images/TugasAplikom4Salma25030630032-034.png](images/TugasAplikom4Salma25030630032-034.png)

Analisis 11.4: Kurva sikloida membentuk dua lengkungan identik yang menyentuh sumbu x setiap
kelipatan 2*pi dan mencapai ketinggian maksimum y = 2 pada kelipatan ganjil dari pi.


## 12. Menggambar Kurva Fungsi Implisit

Kurva fungsi implisit berbentuk F(x, y) = 0 (di mana y tidak dinyatakan secara eksplisit dalam x)
dapat digambar di EMT menggunakan parameter level=0 pada perintah plot2d("F(x, y)", level=0, ...).


Contoh 12.1: Menggambar persamaan elips x^2/9 + y^2/4 - 1 = 0 secara implisit.


\>plot2d("x^2/9 + y^2/4 - 1", level=0, r=4, color=blue, thickness=2, ...  
\>     title="Kurva Elips Implisit x^2/9 + y^2/4 = 1"):


![images/TugasAplikom4Salma25030630032-035.png](images/TugasAplikom4Salma25030630032-035.png)

Analisis 12.1: Elips berpusat di titik asal (0, 0) dengan sumbu semi-mayor horizontal a = 3
(memotong sumbu x di -3 dan 3) dan sumbu semi-minor vertikal b = 2 (memotong sumbu y di -2 dan 2).


Contoh 12.2: Menggambar kurva Folium of Descartes dengan persamaan x^3 + y^3 - 3*x*y = 0.


\>plot2d("x^3 + y^3 - 3\*x\*y", level=0, r=2.5, color=red, thickness=2, ...  
\>     title="Kurva Folium of Descartes: x^3 + y^3 - 3xy = 0"):


![images/TugasAplikom4Salma25030630032-036.png](images/TugasAplikom4Salma25030630032-036.png)

Analisis 12.2: Kurva membentuk simpul tertutup di kuadran pertama dengan titik potong diri di (0, 0),
simetris terhadap garis y = x, dan mendekati asimtot miring x + y + 1 = 0 di kuadran II dan IV.


Contoh 12.3: Menggambar keluarga kurva kontur (level curves) hiperbola x^2 - y^2 = c.


\>plot2d("x^2 - y^2", level=[-3, -1, 0, 1, 3], r=3, thickness=2, ...  
\>     title="Kurva Kontur Hiperbola x^2 - y^2 = c"):


![images/TugasAplikom4Salma25030630032-037.png](images/TugasAplikom4Salma25030630032-037.png)

Analisis 12.3: Untuk c = 0 terbentuk dua garis asimtot bersilangan y = x dan y = -x, sedangkan
untuk c &gt; 0 hiperbola membuka ke kiri-kanan dan untuk c &lt; 0 membuka ke atas-bawah.


## 13. Menggambar Kurva Fungsi Kompleks

Pada EMT, bilangan kompleks z = x + i*y direpresentasikan dengan satuan imajiner I. Kurva pada bidang
kompleks dapat digambar secara langsung dengan memasukkan vektor bilangan kompleks z ke dalam
perintah plot2d(z, ...), di mana sumbu mendatar menyatakan bagian real Re(z) dan sumbu tegak Im(z).


Contoh 13.1: Menggambar lingkaran satuan z = exp(I*t) pada bidang kompleks.


\>t = linspace(0, 2\*pi, 300);

\>z = exp(I\*t);

\>plot2d(z, r=1.5, color=blue, thickness=2, ...  
\>     title="Lingkaran Satuan pada Bidang Kompleks z = exp(i\*t)", xl="Re(z)", yl="Im(z)"):


![images/TugasAplikom4Salma25030630032-038.png](images/TugasAplikom4Salma25030630032-038.png)

Analisis 13.1: Berdasarkan rumus Euler exp(i*t) = cos(t) + i*sin(t), kurva membentuk lingkaran
berjari-jari 1 pada bidang kompleks dengan sumbu horizontal Re(z) dan sumbu vertikal Im(z).


Contoh 13.2: Menggambar pemetaan konformal w = z^2 + 0.4*z dari lingkaran satuan z = exp(I*t).


\>w = z^2 + 0.4\*z;

\>plot2d(w, r=2, color=red, thickness=2, ...  
\>     title="Pemetaan Kompleks w = z^2 + 0.4z", xl="Re(w)", yl="Im(w)"):


![images/TugasAplikom4Salma25030630032-039.png](images/TugasAplikom4Salma25030630032-039.png)

Analisis 13.2: Transformasi kuadratik kompleks mengubah lingkaran satuan menjadi kurva tertutup
berlekuk ganda (menyerupai limacon) pada bidang w.


Contoh 13.3: Menggambar kurva mawar kompleks (complex rose) z = cos(3*t)*exp(I*t).


\>zrose = cos(3\*t)\*exp(I\*t);

\>plot2d(zrose, r=1.2, color=green, thickness=2, ...  
\>     title="Kurva Mawar Kompleks z = cos(3t)\*exp(it)", xl="Re(z)", yl="Im(z)"):


![images/TugasAplikom4Salma25030630032-040.png](images/TugasAplikom4Salma25030630032-040.png)

Analisis 13.3: Perkalian faktor amplitudo cos(3*t) dengan rotasi kompleks exp(i*t) menghasilkan
kurva kelopak tiga daun yang simetris pada bidang kompleks.


## 14. Menggambar Daerah yang Dibatasi oleh Beberapa Kurva

Daerah di antara dua kurva atau daerah tertutup dapat diarsir dengan warna menggunakan parameter
"&gt;filled" dan "fillcolor=...". Caranya adalah menggabungkan koordinat batas kurva atas dari kiri
ke kanan dengan koordinat batas kurva bawah yang dibalik (fliplr) dari kanan ke kiri.


Contoh 14.1: Mengarsir daerah yang dibatasi oleh parabola y = x^2 dan garis y = x + 2.


\>x = linspace(-1, 2, 150);

\>yatas = x + 2;

\>ybawah = x^2;

\>plot2d([x, fliplr(x)], [yatas, fliplr(ybawah)], \>filled, fillcolor=lightblue, ...  
\>     a=-2, b=3, c=-1, d=5, title="Daerah Dibatasi y = x + 2 dan y = x^2");

\>plot2d(["x + 2", "x^2"], -2, 3, color=[blue, red], thickness=2, \>add):


![images/TugasAplikom4Salma25030630032-041.png](images/TugasAplikom4Salma25030630032-041.png)

Analisis 14.1: Kedua kurva berpotongan di x = -1 dan x = 2. Area berwarna biru muda menunjukkan
daerah tertutup yang terletak di bawah garis y = x + 2 dan di atas parabola y = x^2.


Contoh 14.2: Mengarsir daerah di antara dua kurva trigonometri y = sin(x) dan y = cos(x) pada [pi/4, 5*pi/4].


\>x2 = linspace(pi/4, 5\*pi/4, 150);

\>plot2d([x2, fliplr(x2)], [sin(x2), fliplr(cos(x2))], \>filled, fillcolor=lightgreen, ...  
\>     a=0, b=2\*pi, c=-1.5, d=1.5, title="Daerah Dibatasi sin(x) dan cos(x)");

\>plot2d(["sin(x)", "cos(x)"], 0, 2\*pi, color=[green, orange], thickness=2, \>add):


![images/TugasAplikom4Salma25030630032-042.png](images/TugasAplikom4Salma25030630032-042.png)

Analisis 14.2: Pada interval [pi/4, 5*pi/4], kurva sin(x) berada tepat di atas kurva cos(x),
membentuk daerah tertutup berbentuk lensa yang diarsir dengan warna hijau muda.


Contoh 14.3: Mengarsir daerah di bawah kurva lonceng Gauss y = exp(-x^2) pada interval [-1.5, 1.5].


\>x3 = linspace(-1.5, 1.5, 150);

\>plot2d([x3, fliplr(x3)], [exp(-x3^2), zeros(size(x3))], \>filled, fillcolor=yellow, ...  
\>     a=-3, b=3, c=-0.2, d=1.2, title="Luas Daerah di Bawah Kurva y = exp(-x^2)");

\>plot2d("exp(-x^2)", -3, 3, color=orange, thickness=2, \>add):


![images/TugasAplikom4Salma25030630032-043.png](images/TugasAplikom4Salma25030630032-043.png)

Analisis 14.3: Daerah yang diarsir merepresentasikan integral tentu dari fungsi Gaussian
exp(-x^2) terhadap sumbu x pada batas x = -1.5 hingga x = 1.5.


## 15. Menggambar Segi Banyak

Segi banyak (poligon) beraturan maupun tak beraturan dapat digambar pada EMT dengan mendefinisikan
vektor koordinat titik-titik sudut (x, y) secara berurutan, lalu mengulang kembali titik sudut
pertama di posisi paling akhir agar bangun tertutup sempurna.


Contoh 15.1: Menggambar Segi Lima Beraturan (Pentagon) dengan jari-jari lingkaran luar R = 2.


\>k5 = 0:5;

\>x5 = 2\*cos(2\*pi\*k5/5);

\>y5 = 2\*sin(2\*pi\*k5/5);

\>plot2d(x5, y5, \>filled, fillcolor=yellow, r=2.5, title="Segi Lima Beraturan (Pentagon)");

\>plot2d(x5, y5, color=orange, thickness=3, \>add);

\>plot2d(x5, y5, \>points, color=red, \>add):


![images/TugasAplikom4Salma25030630032-044.png](images/TugasAplikom4Salma25030630032-044.png)

Analisis 15.1: Indeks k5 dari 0 sampai 5 menghasilkan 5 titik sudut dengan selang sudut 72 derajat
(2*pi/5) dan menutup kembali pada titik awal (2, 0) untuk membentuk pentagon beraturan.


Contoh 15.2: Menggambar Segi Enam Beraturan (Heksagon).


\>k6 = 0:6;

\>x6 = cos(2\*pi\*k6/6); y6 = sin(2\*pi\*k6/6);

\>plot2d(x6, y6, \>filled, fillcolor=lightgreen, r=1.5, title="Segi Enam Beraturan (Heksagon)");

\>plot2d(x6, y6, color=green, thickness=3, \>add):


![images/TugasAplikom4Salma25030630032-045.png](images/TugasAplikom4Salma25030630032-045.png)

Analisis 15.2: Heksagon beraturan memiliki enam sisi sama panjang dengan sudut pusat 60 derajat
(pi/3 radian) di antara setiap pasangan titik sudut yang berdekatan.


Contoh 15.3: Menggambar Segi Delapan Beraturan (Oktagon) berwarna biru.


\>k8 = 0:8;

\>x8 = cos(2\*pi\*k8/8 + pi/8); y8 = sin(2\*pi\*k8/8 + pi/8);

\>plot2d(x8, y8, \>filled, fillcolor=lightblue, r=1.5, title="Segi Delapan Beraturan (Oktagon)");

\>plot2d(x8, y8, color=blue, thickness=3, \>add):


![images/TugasAplikom4Salma25030630032-046.png](images/TugasAplikom4Salma25030630032-046.png)

Analisis 15.3: Penambahan sudut fase pi/8 memutar posisi oktagon beraturan sehingga sisi atas
dan sisi bawahnya sejajar horizontal terhadap sumbu x.


Contoh 15.4: Menggambar Segi Banyak Tak Beraturan (Poligon Sembarang) dari koordinat titik sudut.


\>xpoly = [-3, -1, 2, 4, 1, -2, -3];

\>ypoly = [-1, 3, 2, -1, -3, -2, -1];

\>plot2d(xpoly, ypoly, \>filled, fillcolor=rgb(0.95, 0.85, 0.9), a=-4, b=5, c=-4, d=4, ...  
\>     title="Segi Enam Tak Beraturan (Poligon Sembarang)");

\>plot2d(xpoly, ypoly, color=rgb(0.6, 0.1, 0.7), thickness=2.5, \>add);

\>plot2d(xpoly, ypoly, \>points, color=red, \>add):


![images/TugasAplikom4Salma25030630032-047.png](images/TugasAplikom4Salma25030630032-047.png)

## 16. Latihan Soal dan Penyelesaian

Bagian ini memuat 10 soal latihan terpadu yang mencakup berbagai teknik penggambaran grafik 2D
pada Euler Math Toolbox beserta penyelesaian kode dan interpretasi hasil grafiknya.


Soal 1 (Ekspresi Langsung &amp; Titik Potong Sumbu):
Gambarkan grafik fungsi polinomial f(x) = x^3 - 4*x pada interval [-3, 3] dengan judul dan label sumbu.


Penyelesaian Soal 1:


\>plot2d("x^3 - 4\*x", a=-3, b=3, color=blue, thickness=2, ...  
\>     title="Latihan 1: Grafik f(x) = x^3 - 4x", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-048.png](images/TugasAplikom4Salma25030630032-048.png)

Interpretasi Soal 1:
Grafik membentuk kurva kubik simetris terhadap titik asal (0, 0) (fungsi ganjil). Kurva memotong
sumbu x di tiga titik yaitu (-2, 0), (0, 0), dan (2, 0), memiliki titik balik maksimum lokal di
sekitar (-1.15, 3.08) serta minimum lokal di sekitar (1.15, -3.08).


Soal 2 (Fungsi Numerik &amp; Fungsi Sepotong-sepotong):
Definisikan fungsi numerik f(x) yang bernilai -x untuk x &lt; 0 dan bernilai sqrt(x) untuk x &gt;= 0,
lalu gambarkan grafiknya pada interval [-4, 4].


Penyelesaian Soal 2:


\>function flatih2(x) ...


      if x < 0 then return -x;
      else return sqrt(x);
      endif;
    endfunction
</pre>
\>plot2d("flatih2", a=-4, b=4, color=red, thickness=2, ...  
\>     title="Latihan 2: Fungsi Sepotong-sepotong", xl="x", yl="f(x)"):


![images/TugasAplikom4Salma25030630032-049.png](images/TugasAplikom4Salma25030630032-049.png)

Interpretasi Soal 2:
Untuk domain x &lt; 0, grafik berupa garis lurus menurun dengan gradien -1 menuju titik sudut (0, 0).
Untuk x &gt;= 0, grafik berubah menjadi kurva setengah parabola terbuka ke kanan yang naik landai.


Soal 3 (Fungsi Simbolik dan Turunannya):
Definisikan fungsi simbolik g(x) = x^2 - 4*x + 3, tentukan turunan pertamanya secara simbolik,
lalu gambarkan kedua kurva tersebut dalam satu bidang koordinat pada interval [-1, 5].


Penyelesaian Soal 3:


\>function glatih3(x) &= x^2 - 4\*x + 3;

\>function dglatih3(x) &= diff(glatih3(x), x);

\>plot2d(["glatih3", "dglatih3"], a=-1, b=5, color=[blue, green], thickness=2, ...  
\>     title="Latihan 3: Fungsi Kuadrat dan Turunannya", xl="x", yl="y");

\>textbox(["Biru : g(x) = x^2 - 4x + 3", "Hijau: g'(x) = 2x - 4"], x=0.05, y=0.05):


![images/TugasAplikom4Salma25030630032-050.png](images/TugasAplikom4Salma25030630032-050.png)

Interpretasi Soal 3:
Parabola biru g(x) mencapai titik puncak minimum di (2, -1). Tepat pada absis x = 2 tersebut,
garis lurus hijau g'(x) = 2x - 4 memotong sumbu x (bernilai nol), yang membuktikan syarat stasioner.


Soal 4 (Beberapa Kurva &amp; Titik Potong):
Gambarkan kurva y = 4 - x^2 dan garis y = x + 2 pada interval [-3, 3], lalu tandai kedua titik
potongnya (-2, 0) dan (1, 3) menggunakan titik berwarna merah.


Penyelesaian Soal 4:


\>plot2d(["4 - x^2", "x + 2"], a=-3, b=3, color=[blue, green], thickness=2, ...  
\>     title="Latihan 4: Perpotongan Parabola dan Garis");

\>plot2d([-2, 1], [0, 3], \>points, color=red, \>add);

\>label("(-2, 0)", -2.4, 0.5);

\>label("(1, 3)", 1.1, 3.2):


![images/TugasAplikom4Salma25030630032-051.png](images/TugasAplikom4Salma25030630032-051.png)

Interpretasi Soal 4:
Parabola terbuka ke bawah y = 4 - x^2 berpotongan dengan garis lurus naik y = x + 2 tepat di dua
titik yang ditandai noktah merah, yaitu di (-2, 0) pada sumbu x dan di (1, 3) pada kuadran I.


Soal 5 (Keluarga Kurva / Family of Curves):
Gambarkan keluarga kurva linear y = m*x + 1 untuk lima nilai gradien m = [-2, -1, 0, 1, 2] pada
interval [-3, 3] dalam satu perintah plot2d.


Penyelesaian Soal 5:


\>mlatih = [-2; -1; 0; 1; 2];

\>xlatih = linspace(-3, 3, 200);

\>plot2d(xlatih, mlatih\*xlatih + 1, title="Latihan 5: Keluarga Garis y = mx + 1", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-052.png](images/TugasAplikom4Salma25030630032-052.png)

Interpretasi Soal 5:
Kelima garis lurus memiliki konstanta c = 1 yang sama sehingga seluruhnya berpotongan pada satu
titik pusat yang sama di sumbu y yaitu (0, 1), dengan kemiringan yang bervariasi dari turun ke naik.


Soal 6 (Kurva Parametrik Elips):
Gambarkan kurva parametrik elips dengan persamaan x(t) = 4*cos(t) dan y(t) = 2*sin(t) untuk
parameter t pada interval [0, 2*pi].


Penyelesaian Soal 6:


\>tlatih = linspace(0, 2\*pi, 300);

\>plot2d(4\*cos(tlatih), 2\*sin(tlatih), r=4.5, color=blue, thickness=2, ...  
\>     title="Latihan 6: Elips Parametrik x = 4cos(t), y = 2sin(t)", xl="x", yl="y"):


![images/TugasAplikom4Salma25030630032-053.png](images/TugasAplikom4Salma25030630032-053.png)

Interpretasi Soal 6:
Kurva membentuk elips horizontal berpusat di (0, 0) dengan sumbu semi-mayor mendatar sepanjang 4
satuan (memotong sumbu x di -4 dan 4) dan sumbu semi-minor tegak sepanjang 2 satuan (di -2 dan 2).


Soal 7 (Kurva Implisit Lingkaran Konsentris):
Gambarkan kurva kontur implisit x^2 + y^2 = c untuk nilai level c = [1, 4, 9] pada jendela r = 3.5.


Penyelesaian Soal 7:


\>plot2d("x^2 + y^2", level=[1, 4, 9], r=3.5, thickness=2, ...  
\>     title="Latihan 7: Lingkaran Konsentris x^2 + y^2 = c"):


![images/TugasAplikom4Salma25030630032-054.png](images/TugasAplikom4Salma25030630032-054.png)

Interpretasi Soal 7:
Dihasilkan tiga lingkaran sepusat (konsentris) di titik asal (0, 0) dengan jari-jari masing-masing
r = sqrt(1) = 1, r = sqrt(4) = 2, dan r = sqrt(9) = 3.


Soal 8 (Kurva Fungsi Kompleks Kardioida):
Gambarkan kurva kardioida pada bidang kompleks yang didefinisikan oleh z = (1 + cos(t))*exp(I*t)
untuk t dari 0 hingga 2*pi.


Penyelesaian Soal 8:


\>tkomp = linspace(0, 2\*pi, 400);

\>zlatih = (1 + cos(tkomp))\*exp(I\*tkomp);

\>plot2d(zlatih, r=2.2, color=red, thickness=2, ...  
\>     title="Latihan 8: Kurva Kardioida Kompleks", xl="Re(z)", yl="Im(z)"):


![images/TugasAplikom4Salma25030630032-055.png](images/TugasAplikom4Salma25030630032-055.png)

Interpretasi Soal 8:
Kurva membentuk bangun menyerupai hati (kardioida) yang simetris terhadap sumbu real mendatar,
memiliki titik lancip (cusp) di pusat (0, 0), dan mencapai titik terjauh di sumbu real positif (2, 0).


Soal 9 (Daerah yang Dibatasi Dua Kurva):
Arsir daerah tertutup yang dibatasi oleh kurva y = sqrt(x) dan garis y = x pada interval [0, 1].


Penyelesaian Soal 9:


\>xarsir = linspace(0, 1, 150);

\>plot2d([xarsir, fliplr(xarsir)], [sqrt(xarsir), fliplr(xarsir)], \>filled, fillcolor=lightblue, ...  
\>     a=-0.2, b=1.4, c=-0.2, d=1.4, title="Latihan 9: Daerah antara y = sqrt(x) dan y = x");

\>plot2d(["sqrt(x)", "x"], 0, 1.4, color=[blue, red], thickness=2, \>add):


![images/TugasAplikom4Salma25030630032-056.png](images/TugasAplikom4Salma25030630032-056.png)

Interpretasi Soal 9:
Pada interval [0, 1], nilai sqrt(x) lebih besar daripada x sehingga kurva akar berada di atas garis
y = x. Keduanya berpotongan di (0, 0) dan (1, 1) membentuk daerah arsiran biru muda seluas 1/6 satuan.


Soal 10 (Segi Banyak / Poligon Beraturan):
Gambarkan segi tujuh beraturan (heptagon) dengan jari-jari lingkaran luar R = 2 yang diarsir warna
hijau muda dan memiliki garis tepi berwarna hijau.


Penyelesaian Soal 10:


\>k7 = 0:7;

\>x7 = 2\*cos(2\*pi\*k7/7);

\>y7 = 2\*sin(2\*pi\*k7/7);

\>plot2d(x7, y7, \>filled, fillcolor=lightgreen, r=2.5, title="Latihan 10: Segi Tujuh Beraturan (Heptagon)");

\>plot2d(x7, y7, color=green, thickness=3, \>add);

\>plot2d(x7, y7, \>points, color=red, \>add):


![images/TugasAplikom4Salma25030630032-057.png](images/TugasAplikom4Salma25030630032-057.png)

Interpretasi Soal 10:
Bangun datar tertutup memiliki 7 sisi sama panjang dengan sudut pusat 360/7 derajat (sekitar 51,43
derajat) pada setiap segmennya, dan titik sudut pertamanya berada di koordinat (2, 0).
Analisis 15.4: Vektor koordinat (xpoly, ypoly) menghubungkan enam titik sudut sembarang secara
berurutan dan kembali ke titik (-3, -1) untuk membentuk poligon tertutup yang diarsir.


