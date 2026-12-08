# VISUALISASI DAN KOMPUTASI KALKULUS DENGAN EMT
Nama : Salma Fitri Bakhitoh


NIM  : 25030630032


Euler Math Toolbox (EMT) menggabungkan mesin komputasi numerik matriks
berkecepatan tinggi, sistem aljabar komputer (CAS) Maxima untuk
manipulasi simbolik eksak, serta perangkat grafik 2D dan 3D. Dalam
kajian Kalkulus, EMT memudahkan analisis perilaku fungsi, evaluasi
limit sepihak maupun tak hingga, pencarian turunan pertama dan tingkat
tinggi, visualisasi jumlah Riemann dan integral tentu, uji
kekonvergenan barisan dan deret, hingga analisis permukaan dan
ekstremum fungsi multivariabel.


=========================================================================================


## 1. FUNGSI (ALJABAR, TRIGONOMETRI, EKSPONENSIAL, LOGARITMA, DAN

KOMPOSISI FUNGSI)
=========================================================================================
Fungsi f dari himpunan A (domain) ke himpunan B (kodomain) adalah
aturan yang memasangkan setiap elemen x di A dengan tepat satu elemen
y = f(x) di B. Secara garis besar, fungsi elementer dibagi menjadi
fungsi aljabar (polinomial, rasional, akar) dan fungsi transenden
(trigonometri, eksponensial, logaritma), yang dapat digabungkan
melalui operasi komposisi (f o g)(x) = f(g(x)).


Contoh 1.1 (Fungsi Aljabar Polinomial dan Rasional): Menggambar kurva
polinomial kubik f(x) = x^3 - 3*x dan fungsi rasional g(x) =
(2*x)/(x^2 + 1).


\>plot2d(["x^3 - 3\*x", "(2\*x)/(x^2 + 1)"], a=-3, b=3, c=-4, d=4, color=[blue, red], thickness=2, ...  
\>     title="Contoh 1.1: Fungsi Aljabar Polinomial & Rasional", xl="x", yl="y");

\>textbox(["Biru : f(x) = x^3 - 3x (Polinomial)", "Merah: g(x) = 2x/(x^2 + 1) (Rasional)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-001.png](images/TugasAplikom6Salma25030630032-001.png)

Analisis 1.1: Keduanya merupakan fungsi ganjil sehingga simetris putar 180 derajat terhadap
titik asal (0, 0). Polinomial f(x) tumbuh tanpa batas menuju +/- tak hingga, sedangkan fungsi
rasional g(x) terbatas pada rentang [-1, 1] dengan asimtot datar y = 0.


Contoh 1.2 (Fungsi Trigonometri):
Membandingkan fungsi sinus y = sin(x), kosinus y = cos(x), dan fungsi gelombang teredam.


\>plot2d(["sin(x)", "cos(x)", "sin(2\*x)\*cos(x)"], a=-2\*pi, b=2\*pi, c=-1.8, d=1.8, ...  
\>     color=[blue, green, red], thickness=2, title="Contoh 1.2: Perbandingan Fungsi Trigonometri", xl="x", yl="y");

\>textbox(["Biru : sin(x)", "Hijau: cos(x)", "Merah: sin(2x)\*cos(x)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-002.png](images/TugasAplikom6Salma25030630032-002.png)

Analisis 1.2: Fungsi sin(x) dan cos(x) bersifat periodik dengan periode dasar 2*pi dan
amplitudo 1. Kurva cos(x) merupakan pergeseran fase kurva sin(x) ke kiri sejauh pi/2 radian.


Contoh 1.3 (Fungsi Eksponensial dan Logaritma sebagai Saling Invers):
Menggambar f(x) = exp(x), g(x) = ln(x), dan garis pencerminan identitas y = x.


\>plot2d("exp(x)", a=-3, b=4, c=-3, d=4, color=blue, thickness=2, ...  
\>     title="Contoh 1.3: Fungsi Eksponensial exp(x) dan Inversnya ln(x)", xl="x", yl="y");

\>plot2d("ln(x)", a=0.05, b=4, color=red, thickness=2, \>add);

\>plot2d("x", a=-3, b=4, color=gray, style="--", \>add);

\>textbox(["Biru : y = exp(x)", "Merah: y = ln(x)", "Garis putus: y = x"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-003.png](images/TugasAplikom6Salma25030630032-003.png)

Analisis 1.3: Kurva y = exp(x) memiliki domain seluruh bilangan real dan range (0, tak hingga)
dengan asimtot datar y = 0. Sebaliknya, y = ln(x) memiliki domain (0, tak hingga) dengan
asimtot tegak x = 0, dan keduanya simetris terhadap garis y = x.


Contoh 1.4 (Komposisi Fungsi dan Sifat Simetri Genap-Ganjil):
Mendefinisikan f(x) = exp(-x^2) dan g(x) = cos(2*x) secara simbolik, lalu membentuk
komposisi (f o g)(x) dan perkalian f(x)*g(x).


\>function f1(x) &= exp(-x^2);

\>function g1(x) &= cos(2\*x);

\>function komp1(x) &= f1(g1(x))


    
                                       2
                                  - cos (2 x)
                                 E
    

\>plot2d(["f1", "komp1"], a=-3, b=3, c=0, d=1.2, color=[blue, red], thickness=2, ...  
\>     title="Contoh 1.4: Komposisi Fungsi (f o g)(x) = exp(-cos^2(2x))", xl="x", yl="y");

\>textbox(["Biru : f(x) = exp(-x^2)", "Merah: (f o g)(x) = exp(-cos^2(2x))"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-004.png](images/TugasAplikom6Salma25030630032-004.png)

Analisis 1.4: Komposisi dengan fungsi periodik cos(2*x) mengubah kurva lonceng Gaussian
yang semula hanya memiliki satu puncak menjadi gelombang periodik dengan nilai antara 1/e dan 1.


=========================================================================================


## 2. LIMIT FUNGSI (LIMIT KIRI, LIMIT KANAN, LIMIT TAK HINGGA, DAN VISUALISASI LIMIT)

=========================================================================================
Limit fungsi f(x) saat x mendekati c ditulis lim_{x-&gt;c} f(x) = L, yang bermakna nilai f(x)
dapat dibuat sedekat mungkin ke L dengan mengambil x cukup dekat ke c (tetapi x != c).
Limit dua arah ada jika dan hanya jika limit kiri sama dengan limit kanan:
lim_{x-&gt;c-} f(x) = lim_{x-&gt;c+} f(x) = L.


Contoh 2.1 (Limit Sepihak pada Fungsi Sepotong-sepotong / Lompatan Diskontinuitas):
Menyelidiki fungsi f(x) = x + 1 untuk x &lt; 2 dan f(x) = 5 - x untuk x &gt;= 2 di sekitar x = 2.


\>function flim1(x) ...


      if x < 2 then return x + 1;
      else return 5 - x;
      endif;
    endfunction
</pre>
\>plot2d("flim1", a=-1, b=5, c=0, d=5, color=blue, thickness=2, ...  
\>     title="Contoh 2.1: Limit Kiri & Limit Kanan di x = 2", xl="x", yl="f(x)");

\>plot2d([2], [3], \>points, style="o", color=red, \>add);

\>label("Limit Kiri = Limit Kanan = 3", 2.15, 3.1):


![images/TugasAplikom6Salma25030630032-005.png](images/TugasAplikom6Salma25030630032-005.png)

Analisis 2.1: Dari arah kiri (x -&gt; 2-), nilai x + 1 mendekati 3. Dari arah kanan (x -&gt; 2+),
nilai 5 - x juga mendekati 3. Karena limit kiri sama dengan limit kanan dan sama dengan f(2) = 3,
fungsi ini kontinu di x = 2 meskipun memiliki sudut tajam.


Contoh 2.2 (Fungsi dengan Diskontinuitas Lompat / Jump Discontinuity):
Menyelidiki fungsi flim2(x) = x^2 untuk x &lt; 1 dan flim2(x) = x + 2 untuk x &gt;= 1.


\>function flim2(x) ...


      if x < 1 then return x^2;
      else return x + 2;
      endif;
    endfunction
</pre>
\>plot2d("x^2", a=-1.5, b=0.99, c=-0.5, d=5, color=blue, thickness=2, ...  
\>     title="Contoh 2.2: Diskontinuitas Lompat di x = 1", xl="x", yl="y");

\>plot2d("x + 2", a=1, b=3, color=red, thickness=2, \>add);

\>plot2d([1], [1], \>points, style="o", color=blue, \>add);

\>plot2d([1], [3], \>points, style="\*", color=red, \>add);

\>textbox(["Limit kiri (x-\>1-) = 1", "Limit kanan (x-\>1+) = 3", "Limit di x = 1 TIDAK ADA"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-006.png](images/TugasAplikom6Salma25030630032-006.png)

Analisis 2.2: Karena nilai limit kiri (1) tidak sama dengan limit kanan (3), maka limit
dua arah lim_{x-&gt;1} f(x) tidak ada dan terjadi loncatan vertikal sebesar 2 satuan.


Contoh 2.3 (Evaluasi Simbolik Limit Dasar Trigonometri &amp; Eksponensial di Maxima):
Menghitung lim_{x-&gt;0} sin(x)/x, lim_{x-&gt;0} (1 - cos(x))/x^2, dan lim_{x-&gt;inf} (1 + 1/x)^x.


\>&limit(sin(x)/x, x, 0)


    
                                      1
    

\>&limit((1 - cos(x))/x^2, x, 0)


    
                                      1
                                      -
                                      2
    

\>&limit((1 + 1/x)^x, x, inf)


    
                                      E
    

\>plot2d("sin(x)/x", a=-12, b=12, c=-0.4, d=1.2, color=blue, thickness=2, ...  
\>     title="Contoh 2.3: Visualisasi Limit Fundamental lim\_{x-\>0} sin(x)/x = 1", xl="x", yl="y");

\>plot2d([0], [1], \>points, style="o", color=red, \>add):


![images/TugasAplikom6Salma25030630032-007.png](images/TugasAplikom6Salma25030630032-007.png)

Analisis 2.3: Meskipun bentuk 0/0 terdefinisi tak tentu secara aljabar di x = 0, secara
geometris dan simbolik kurva sin(x)/x mulus mendekati ketinggian 1 dari kedua arah.


Contoh 2.4 (Limit di Tak Hingga dan Asimtot Datar serta Tegak):
Menganalisis perilaku fungsi rasional f(x) = (3*x^2 - 2)/(x^2 - 1) saat x -&gt; +/- inf dan x -&gt; +/- 1.


\>&limit((3\*x^2 - 2)/(x^2 - 1), x, inf)


    
                                      3
    

\>&limit((3\*x^2 - 2)/(x^2 - 1), x, 1, plus)


    
                                     inf
    

\>&limit((3\*x^2 - 2)/(x^2 - 1), x, 1, minus)


    
                                     minf
    

\>plot2d("(3\*x^2 - 2)/(x^2 - 1)", a=-4, b=4, c=-6, d=8, color=blue, thickness=2, ...  
\>     title="Contoh 2.4: Asimtot Datar y = 3 dan Asimtot Tegak x = +/- 1", xl="x", yl="y");

\>plot2d("3", a=-4, b=4, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-008.png](images/TugasAplikom6Salma25030630032-008.png)

Analisis 2.4: Saat x membesar tanpa batas ke +/- tak hingga, kurva mendekati garis asimtot
datar y = 3, sedangkan di sekitar x = -1 dan x = 1 nilai fungsi divergen menuju +/- tak hingga.


=========================================================================================


## 3. TURUNAN FUNGSI (DEFINISI, VISUALISASI, SIFAT-SIFAT, DAN APLIKASI)

=========================================================================================
Turunan pertama fungsi f(x) didefinisikan sebagai limit kuosien selisih:
f'(x) = lim_{h-&gt;0} (f(x + h) - f(x))/h, yang secara geometris menyatakan gradien garis
singgung kurva y = f(x) di titik (x, f(x)) serta laju perubahan sesaat.


Contoh 3.1 (Visualisasi Garis Sekan Menuju Garis Singgung):
Menggambar kurva f(x) = 0.5*x^2 + 1 beserta garis singgungnya di titik (1, 1.5) yang bergradien 1.


\>plot2d("0.5\*x^2 + 1", a=-1, b=3, c=0, d=6, color=blue, thickness=2, ...  
\>     title="Contoh 3.1: Garis Singgung Kurva f(x) = 0.5x^2 + 1 di x = 1", xl="x", yl="y");

\>plot2d("1\*(x - 1) + 1.5", a=-1, b=3, color=red, thickness=2, \>add);

\>plot2d([1], [1.5], \>points, style="o", color=black, \>add);

\>label("Titik Singgung (1, 1.5), m = f'(1) = 1", 1.1, 1.4):


![images/TugasAplikom6Salma25030630032-009.png](images/TugasAplikom6Salma25030630032-009.png)

Analisis 3.1: Garis lurus merah y = x + 0.5 menyentuh parabola biru tepat di satu titik
(1, 1.5) dengan kemiringan yang sama persis dengan turunan pertama f'(1) = 1.


Contoh 3.2 (Turunan Fungsi Aljabar, Trigonometri, Eksponensial, dan Logaritma):
Menghitung turunan berbagai fungsi elementer secara simbolik dengan Maxima.


\>&diff(x^4 - 5\*x^2 + 3\*x - 7, x)


    
                                  3
                               4 x  - 10 x + 3
    

\>&diff(sin(3\*x)\*exp(-2\*x), x)


    
                       - 2 x               - 2 x
                    3 E      cos(3 x) - 2 E      sin(3 x)
    

\>&diff(ln(x^2 + 1), x)


    
                                     2 x
                                    ------
                                     2
                                    x  + 1
    

\>function ftur2(x) &= sin(3\*x)\*exp(-2\*x);

\>function dftur2(x) &= diff(ftur2(x), x);

\>plot2d(["ftur2", "dftur2"], a=0, b=3, c=-1.5, d=3.2, color=[blue, red], thickness=2, ...  
\>     title="Contoh 3.2: Fungsi f(x) = sin(3x)exp(-2x) dan Turunannya", xl="x", yl="y");

\>textbox(["Biru : f(x)", "Merah: f'(x)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-010.png](images/TugasAplikom6Salma25030630032-010.png)

Analisis 3.2: Setiap kali kurva biru f(x) mencapai titik puncak lokal atau lembah lokal,
kurva merah f'(x) memotong sumbu mendatar y = 0 (syarat stasioner f'(x) = 0).


Contoh 3.3 (Aturan Rantai dan Turunan Tingkat Tinggi):
Menghitung turunan pertama dan turunan kedua dari fungsi komposisi h(x) = exp(-x^2/2).


\>function htur3(x) &= exp(-x^2/2);

\>function dhtur3(x) &= diff(htur3(x), x);

\>function d2htur3(x) &= diff(htur3(x), x, 2);

\>plot2d(["htur3", "dhtur3", "d2htur3"], a=-3.5, b=3.5, c=-1.2, d=1.2, ...  
\>     color=[blue, green, red], thickness=2, title="Contoh 3.3: Kurva Lonceng, Turunan 1 & Turunan 2", xl="x", yl="y");

\>textbox(["Biru : h(x) = exp(-x^2/2)", "Hijau: h'(x)", "Merah: h''(x)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-011.png](images/TugasAplikom6Salma25030630032-011.png)

Analisis 3.3: Turunan kedua h''(x) bernilai negatif di sekitar x = 0 (cekung ke bawah)
dan memotong sumbu x di x = -1 dan x = 1 yang merupakan titik belok (inflection points) kurva.


Contoh 3.4 (Aplikasi Turunan: Optimasi Luas Maksimum Persegi Panjang di Bawah Parabola):
Menentukan ukuran persegi panjang dengan dua sudut di sumbu x dan dua sudut lainnya di parabola y = 12 - x^2.


\>function luas4(x) &= 2\*x\*(12 - x^2);

\>&solve(diff(luas4(x), x) = 0, x)


    
                               [x = - 2, x = 2]
    

\>plot2d("luas4", a=0, b=3.5, c=0, d=36, color=blue, thickness=2, ...  
\>     title="Contoh 3.4: Fungsi Luas L(x) = 2x(12 - x^2) & Titik Maksimum", xl="x", yl="Luas L(x)");

\>plot2d([2], [32], \>points, style="o", color=red, \>add);

\>label("Maksimum Lokal (2, 32)", 1.5, 33.5):


![images/TugasAplikom6Salma25030630032-012.png](images/TugasAplikom6Salma25030630032-012.png)

Analisis 3.4: Dengan menyelesaikan L'(x) = 24 - 6*x^2 = 0 diperoleh x = 2 satuan, sehingga
luas maksimum persegi panjang yang dapat dibentuk adalah L(2) = 32 satuan luas.


=========================================================================================


## 4. INTEGRAL TAK TENTU (ANTIDERIVATIF, SIFAT-SIFAT, DAN RUMUS-RUMUS DASAR)

=========================================================================================
Fungsi F(x) disebut antiderivatif dari f(x) pada suatu interval apabila F'(x) = f(x).
Himpunan semua antiderivatif dari f(x) disebut integral tak tentu, ditulis:
integral f(x) dx = F(x) + C, dengan C konstanta integrasi sembarang.


Contoh 4.1 (Keluarga Kurva Antiderivatif / Keluarga Kurva Integral):
Menggambar keluarga antiderivatif dari f(x) = 3*x^2 - 3, yaitu F(x) = x^3 - 3*x + C untuk C = -2, 0, 2.


\>xint1 = linspace(-2.2, 2.2, 200);

\>Cint1 = [-2; 0; 2];

\>plot2d(xint1, xint1^3 - 3\*xint1 + Cint1, thickness=2, ...  
\>     title="Contoh 4.1: Keluarga Kurva Antiderivatif F(x) = x^3 - 3x + C", xl="x", yl="F(x)"):


![images/TugasAplikom6Salma25030630032-013.png](images/TugasAplikom6Salma25030630032-013.png)

Analisis 4.1: Ketiga kurva merupakan translasi vertikal satu sama lain sepanjang sumbu y.
Pada setiap absis x yang sama, kemiringan garis singgung ketiga kurva identik karena
semuanya memiliki turunan yang sama yaitu f(x) = 3*x^2 - 3.


Contoh 4.2 (Rumus-Rumus Dasar Integral Tak Tentu Fungsi Aljabar &amp; Transenden):
Mengevaluasi integral tak tentu untuk polinomial, trigonometri, eksponensial, dan rasional.


\>&integrate(4\*x^3 - 6\*x + 5, x)


    
                                4      2
                               x  - 3 x  + 5 x
    

\>&integrate(cos(2\*x) + sin(x), x)


    
                              sin(2 x)
                              -------- - cos(x)
                                 2
    

\>&integrate(exp(3\*x) + 1/x, x)


    
                                          3 x
                                         E
                                log(x) + ----
                                          3
    

\>&integrate(1/(x^2 + 1), x)


    
                                   atan(x)
    

Analisis 4.2: Maxima memberikan bentuk antiderivatif eksak: integral(1/x) menghasilkan log(x)
dan integral(1/(x^2 + 1)) menghasilkan fungsi invers tangen atan(x).


Contoh 4.3 (Teknik Integrasi Substitusi dan Integrasi Parsial):
Menyelesaikan integral berbentuk f(g(x))*g'(x) (substitusi) serta u*dv (parsial).


\>&integrate(2\*x\*exp(x^2), x)


    
                                       2
                                      x
                                     E
    

\>&integrate(x\*cos(x), x)


    
                              x sin(x) + cos(x)
    

\>&integrate(x^2\*exp(-x), x)


    
                                2             - x
                            (- x  - 2 x - 2) E
    

\>function fsub3(x) &= 2\*x\*exp(x^2);

\>function Fsub3(x) &= integrate(fsub3(x), x);

\>plot2d(["fsub3", "Fsub3"], a=-1.5, b=1.5, c=-3, d=8, color=[blue, red], thickness=2, ...  
\>     title="Contoh 4.3: Integran f(x) = 2x\*exp(x^2) dan Antiderivatifnya exp(x^2)", xl="x", yl="y");

\>textbox(["Biru : f(x) = 2x\*exp(x^2)", "Merah: F(x) = exp(x^2)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-014.png](images/TugasAplikom6Salma25030630032-014.png)

Analisis 4.3: Antiderivatif F(x) = exp(x^2) selalu bernilai positif dan mencapai minimum 1 di
x = 0, tempat di mana integran biru f(x) = 2*x*exp(x^2) berubah tanda dari negatif ke positif.


=========================================================================================


## 5. INTEGRAL TENTU (DEFINISI RIEMANN, VISUALISASI LUAS, SIFAT, DAN APLIKASI)

=========================================================================================
Integral tentu fungsi f(x) pada interval [a, b] didefinisikan sebagai limit jumlah Riemann:
integral_a^b f(x) dx = lim_{n-&gt;inf} sum_{i=1}^n f(x_i*) Delta_x, yang menurut Teorema Dasar
Kalkulus II bernilai F(b) - F(a) dengan F'(x) = f(x).


Contoh 5.1 (Visualisasi Daerah Luas di Bawah Kurva &amp; Teorema Dasar Kalkulus):
Menghitung dan mengarsir daerah di bawah kurva f(x) = sin(x) + 1.5 pada interval [0, 2*pi].


\>&integrate(sin(x) + 1.5, x, 0, 2\*pi)


    
                                     3 pi
    

\>xluas1 = linspace(0, 2\*pi, 200);

\>plot2d([xluas1, fliplr(xluas1)], [sin(xluas1) + 1.5, 0\*xluas1], \>filled, fillcolor=lightblue, ...  
\>     a=-0.3, b=6.6, c=0, d=3, title="Contoh 5.1: Luas Daerah di Bawah y = sin(x) + 1.5 [0, 2pi]", xl="x", yl="y");

\>plot2d("sin(x) + 1.5", a=0, b=2\*pi, color=blue, thickness=2, \>add);

\>label("Luas Eksak = 3\*pi = 9.4248", 1.8, 1.0):


![images/TugasAplikom6Salma25030630032-015.png](images/TugasAplikom6Salma25030630032-015.png)

Analisis 5.1: Integral dari sin(x) pada satu periode penuh [0, 2*pi] saling meniadakan (bernilai 0),
sehingga luas total daerah arsiran tepat sama dengan luas persegi panjang 1.5 * 2*pi = 3*pi.


Contoh 5.2 (Visualisasi Aproksimasi Persegi Panjang Riemann):
Menampilkan aproksimasi luas kurva y = x^2 + 0.5 pada [0, 2] menggunakan 8 persegi panjang titik tengah.


\>nriem = 8;

\>hriem = 2/nriem;

\>xmid = (0.5:1:nriem-0.5)\*hriem;

\>ymid = xmid^2 + 0.5;

\>plot2d("x^2 + 0.5", a=-0.2, b=2.2, c=0, d=5, color=blue, thickness=2, ...  
\>     title="Contoh 5.2: Aproksimasi Jumlah Riemann Tengah (n = 8)", xl="x", yl="y");

\>for k=1 to nriem; ...  
\>  
<pre class="udf">      xleft = (k - 1)*hriem; xright = k*hriem; ...
      plot2d([xleft, xright, xright, xleft], [0, 0, ymid[k], ymid[k]], >filled, fillcolor=yellow, >add); ...
    end;
</pre>
\>plot2d("x^2 + 0.5", a=-0.2, b=2.2, color=blue, thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-016.png](images/TugasAplikom6Salma25030630032-016.png)

    "end" missing!
    Error in:
    ... ", a=-0.2, b=2.2, color=blue, thickness=2, &gt;add): ...
                                                         ^

Analisis 5.2: Kedelapan batang persegi panjang mempartisi interval [0, 2] dengan lebar 0.25.
Selisih antara jumlah luas batang (3.65625) dan luas eksak (11/3 = 3.66667) sangat kecil.


Contoh 5.3 (Aplikasi Integral Tentu: Luas Daerah Antara Dua Kurva):
Menghitung luas daerah tertutup yang dibatasi oleh parabola y = 4 - x^2 dan garis y = x + 2.


\>&solve(4 - x^2 = x + 2, x)


    
                               [x = 1, x = - 2]
    

\>&integrate((4 - x^2) - (x + 2), x, -2, 1)


    
                                      9
                                      -
                                      2
    

\>xdua = linspace(-2, 1, 150);

\>plot2d([xdua, fliplr(xdua)], [4 - xdua^2, fliplr(xdua + 2)], \>filled, fillcolor=lightgreen, ...  
\>     a=-3, b=2.5, c=-1, d=5, title="Contoh 5.3: Daerah Antara y = 4 - x^2 dan y = x + 2", xl="x", yl="y");

\>plot2d(["4 - x^2", "x + 2"], a=-3, b=2.5, color=[blue, red], thickness=2, \>add);

\>label("Luas Daerah = 9/2 = 4.5", -1.2, 2.3):


![images/TugasAplikom6Salma25030630032-017.png](images/TugasAplikom6Salma25030630032-017.png)

Analisis 5.3: Kedua kurva berpotongan di x = -2 dan x = 1. Pada selang [-2, 1], kurva parabola
berada di atas garis lurus sehingga integral selisihnya menghasilkan luas eksak 4.5 satuan.


Contoh 5.4 (Aplikasi Integral Tentu: Volume Benda Putar Metode Cakram):
Menghitung volume benda putar jika daerah di bawah y = sqrt(x) pada [0, 4] diputar mengelilingi sumbu x.


\>&pi \* integrate((sqrt(x))^2, x, 0, 4)


    
                                     8 pi
    

\>plot3d("sqrt(x)", a=0, b=4, rotate=1, n=50, \>spectral, ...  
\>     title="Contoh 5.4: Benda Putar y = sqrt(x) pada [0, 4] (Volume = 8\*pi)"):


![images/TugasAplikom6Salma25030630032-018.png](images/TugasAplikom6Salma25030630032-018.png)

Analisis 5.4: Menggunakan rumus cakram V = pi * integral_0^4 (sqrt(x))^2 dx = pi * [x^2/2]_0^4,
diperoleh volume ruang paraboloida putar sebesar 8*pi satuan volume.


=========================================================================================


## 6. BARISAN DAN DERET (LIMIT BARISAN, DERET BERHINGGA/TAK HINGGA, KEKONVERGENAN)

=========================================================================================
Barisan bilangan real {a_n} adalah fungsi dari himpunan bilangan asli N ke R. Barisan dikatakan
konvergen ke L jika lim_{n-&gt;inf} a_n = L. Deret tak hingga sum_{n=1}^inf a_n konvergen ke S
apabila barisan jumlah parsial S_N = sum_{n=1}^N a_n konvergen ke S.


Contoh 6.1 (Visualisasi Limit Barisan Konvergen):
Memvisualisasikan 30 suku pertama barisan a_n = (2*n + 1)/(n + 2) yang konvergen menuju L = 2.


\>nbar1 = 1:30;

\>abar1 = (2\*nbar1 + 1)/(nbar1 + 2);

\>plot2d(nbar1, abar1, \>points, style="o", color=blue, a=0, b=31, c=0.5, d=2.3, ...  
\>     title="Contoh 6.1: Kekonvergenan Barisan a\_n = (2n + 1)/(n + 2) -\> 2", xl="Indeks n", yl="Suku a\_n");

\>plot2d("2", a=0, b=31, color=red, style="--", \>add);

\>label("Limit Barisan L = 2", 18, 1.9):


![images/TugasAplikom6Salma25030630032-019.png](images/TugasAplikom6Salma25030630032-019.png)

Analisis 6.1: Suku-suku barisan naik secara monoton dari a_1 = 1 dan semakin merapat mendekati
garis asimtot horizontal merah y = 2 tanpa pernah melampauinya.


Contoh 6.2 (Barisan Osilasi Teredam yang Konvergen ke Nol):
Menggambar 40 suku pertama barisan b_n = ((-1)^n * cos(n/3))/sqrt(n).


\>nbar2 = 1:40;

\>bbar2 = ((-1)^nbar2 \* cos(nbar2/3))/sqrt(nbar2);

\>plot2d(nbar2, bbar2, \>points, style="\*", color=blue, a=0, b=41, c=-1.2, d=1.2, ...  
\>     title="Contoh 6.2: Barisan Osilasi Teredam b\_n -\> 0", xl="Indeks n", yl="Suku b\_n");

\>plot2d("0", a=0, b=41, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-020.png](images/TugasAplikom6Salma25030630032-020.png)

Analisis 6.2: Meskipun tanda suku berganti-ganti positif dan negatif secara berosilasi, faktor
pembagi sqrt(n) menekan amplitudo osilasi sehingga barisan konvergen menuju 0.


Contoh 6.3 (Deret Geometri Tak Hingga dan Barisan Jumlah Parsial):
Menghitung jumlah deret geometri sum_{n=0}^inf (1/2)^n dan memplot jumlah parsial S_N.


\>&simpsum:true;

\>&sum((1/2)^n, n, 0, inf)


    
                                      2
    

\>nder3 = 0:15;

\>Sder3 = cumsum((1/2)^nder3);

\>plot2d(nder3, Sder3, \>points, style="o", color=blue, a=-0.5, b=16, c=0.8, d=2.2, ...  
\>     title="Contoh 6.3: Jumlah Parsial Deret Geometri sum (1/2)^n -\> 2", xl="N", yl="Jumlah Parsial S\_N");

\>plot2d("2", a=-0.5, b=16, color=red, style="--", \>add);

\>label("Jumlah Tak Hingga S = 1/(1 - 1/2) = 2", 5, 1.85):


![images/TugasAplikom6Salma25030630032-021.png](images/TugasAplikom6Salma25030630032-021.png)

Analisis 6.3: Karena rasio |r| = 1/2 &lt; 1, deret geometri konvergen cepat; pada suku ke-10 saja
jumlah parsial S_10 = 1.9990 telah mendekati nilai batas eksak S = 2.


Contoh 6.4 (Deret Pangkat / Deret Taylor untuk Fungsi exp(x) dan sin(x)):
Membandingkan fungsi eksak sin(x) dengan hampiran polinomial Taylor orde 1, 3, dan 5.


\>plot2d(["sin(x)", "x", "x - x^3/6", "x - x^3/6 + x^5/120"], a=-3.5, b=3.5, c=-2.5, d=2.5, ...  
\>     color=[black, red, green, blue], thickness=2, title="Contoh 6.4: Hampiran Deret Taylor untuk sin(x)", xl="x", yl="y");

\>textbox(["Hitam: sin(x) eksak", "Merah: Orde 1 (x)", "Hijau: Orde 3", "Biru : Orde 5"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-022.png](images/TugasAplikom6Salma25030630032-022.png)

Analisis 6.4: Semakin banyak suku deret Taylor yang disertakan, semakin lebar interval di
sekitar x = 0 di mana kurva polinomial berimpit rapat dengan kurva transenden sin(x).


=========================================================================================


## 7. FUNGSI MULTIVARIABEL (DEFINISI, GRAFIK 3D, TURUNAN PARSIAL, INTEGRAL LIPAT)

=========================================================================================
Fungsi dua variabel z = f(x, y) memetakan pasangan terurut (x, y) pada bidang R^2 ke suatu
nilai bilangan real z di R. Visualisasinya membentuk permukaan di ruang tiga dimensi (R^3).


Contoh 7.1 (Grafik Permukaan 3D dan Kurva Kontur Fungsi Dua Variabel):
Memvisualisasikan permukaan z = x*exp(-(x^2 + y^2)) beserta garis kontur ketinggiannya.


\>plot3d("x\*exp(-(x^2 + y^2))", r=2.5, n=60, \>spectral, \>contour, ...  
\>     title="Contoh 7.1: Permukaan 3D & Kontur z = x\*exp(-(x^2 + y^2))"):


![images/TugasAplikom6Salma25030630032-023.png](images/TugasAplikom6Salma25030630032-023.png)

Analisis 7.1: Permukaan menampilkan bukit maksimum di kuadran kanan (x &gt; 0) dan lembah
minimum simetris di kuadran kiri (x &lt; 0), dengan kurva kontur tertutup mengelilingi ekstremum.


Contoh 7.2 (Turunan Parsial dan Bidang Singgung pada Permukaan):
Menghitung turunan parsial pertama dan kedua secara simbolik untuk f(x, y) = x^3 - 3*x*y^2 + y^2.


\>function fmul2(x, y) &= x^3 - 3\*x\*y^2 + y^2;

\>&diff(fmul2(x, y), x)


    
                                    2      2
                                 3 x  - 3 y
    

\>&diff(fmul2(x, y), y)


    
                                 2 y - 6 x y
    

\>&diff(fmul2(x, y), x, 2) + diff(fmul2(x, y), y, 2)


    
                                      2
    

\>plot3d("fmul2", r=1.5, n=50, \>hue, title="Contoh 7.2: Permukaan Polinomial Dua Variabel"):


![images/TugasAplikom6Salma25030630032-024.png](images/TugasAplikom6Salma25030630032-024.png)

Analisis 7.2: Turunan parsial terhadap x memperlakukan y sebagai konstanta, sedangkan turunan
parsial terhadap y memperlakukan x sebagai konstanta.


Contoh 7.3 (Integral Lipat Dua untuk Volume di Bawah Permukaan):
Menghitung integral lipat dua integral_0^2 integral_0^3 (x^2 + 2*y) dy dx dan menggambarnya.


\>&integrate(integrate(x^2 + 2\*y, y, 0, 3), x, 0, 2)


    
                                      26
    

\>plot3d("x^2 + 2\*y", a=0, b=2, c=0, d=3, n=40, \>spectral, ...  
\>     title="Contoh 7.3: Volume di Bawah z = x^2 + 2y pada [0,2]x[0,3] (V = 26)"):


![images/TugasAplikom6Salma25030630032-025.png](images/TugasAplikom6Salma25030630032-025.png)

Analisis 7.3: Integral lipat dua menghitung volume ruang di bawah permukaan miring z = x^2 + 2*y
di atas daerah persegi panjang [0, 2] x [0, 3], menghasilkan nilai eksak 26 satuan volume.


Contoh 7.4 (Aplikasi Multivariabel: Titik Kritis &amp; Uji Turunan Kedua):
Mencari titik kritis fungsi f(x, y) = x^2 + y^2 - 4*x + 2*y + 6 dengan menyelesaikan grad(f) = 0.


\>function fopt4(x, y) &= x^2 + y^2 - 4\*x + 2\*y + 6;

\>&solve([diff(fopt4(x, y), x) = 0, diff(fopt4(x, y), y) = 0], [x, y])


    
                              [[x = 2, y = - 1]]
    

\>plot3d("fopt4", a=-1, b=5, c=-4, d=2, n=50, \>spectral, ...  
\>     title="Contoh 7.4: Minimum Global Multivariabel di (2, -1, 1)"):


![images/TugasAplikom6Salma25030630032-026.png](images/TugasAplikom6Salma25030630032-026.png)

Analisis 7.4: Dengan menyelesaikan sistem f_x = 2*x - 4 = 0 dan f_y = 2*y + 2 = 0 diperoleh
titik kritis tunggal (2, -1) dengan nilai minimum global z = f(2, -1) = 1.


=========================================================================================


## 8. LATIHAN SOAL TERPADU KALKULUS (35 SOAL, PENYELESAIAN, DAN INTERPRETASI)

=========================================================================================
Bagian ini memuat 35 soal latihan komprehensif (5 soal untuk setiap topik utama Kalkulus 1-7)
lengkap dengan penyelesaian kode EMT dan interpretasi grafis maupun analitisnya.


---

Soal 1 (Fungsi Polinomial Derajat Empat):
Gambarkan grafik fungsi polinomial f(x) = x^4 - 4*x^2 + 2 pada interval [-2.5, 2.5].
Penyelesaian Soal 1:


\>plot2d("x^4 - 4\*x^2 + 2", a=-2.5, b=2.5, c=-3, d=6, color=blue, thickness=2, ...  
\>     title="Latihan 1: Polinomial Kuartik f(x) = x^4 - 4x^2 + 2", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-027.png](images/TugasAplikom6Salma25030630032-027.png)

Interpretasi Soal 1:
Kurva berbentuk huruf W yang simetris terhadap sumbu y (fungsi genap), memiliki dua titik
minimum lokal di (-sqrt(2), -2) dan (sqrt(2), -2) serta satu puncak maksimum lokal di (0, 2).


Soal 2 (Fungsi Rasional dengan Asimtot Miring):
Gambarkan fungsi rasional g(x) = (x^2 + 1)/x beserta garis asimtot miringnya y = x pada [-4, 4].
Penyelesaian Soal 2:


\>plot2d("(x^2 + 1)/x", a=-4, b=4, c=-6, d=6, color=blue, thickness=2, ...  
\>     title="Latihan 2: Fungsi Rasional (x^2 + 1)/x & Asimtot Miring y = x", xl="x", yl="y");

\>plot2d("x", a=-4, b=4, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-028.png](images/TugasAplikom6Salma25030630032-028.png)

Interpretasi Soal 2:
Kurva terbagi menjadi dua cabang hiperbola pada kuadran I dan III dengan asimtot tegak di
sumbu y (x = 0) dan mendekati garis miring y = x saat |x| membesar.


Soal 3 (Fungsi Trigonometri Teredam Eksponensial):
Gambarkan fungsi f(x) = 3*exp(-0.4*x)*sin(3*x) beserta kurva selubung atasnya 3*exp(-0.4*x) pada [0, 8].
Penyelesaian Soal 3:


\>plot2d(["3\*exp(-0.4\*x)\*sin(3\*x)", "3\*exp(-0.4\*x)", "-3\*exp(-0.4\*x)"], a=0, b=8, c=-3.2, d=3.2, ...  
\>     color=[blue, red, red], thickness=2, title="Latihan 3: Osilasi Teredam & Kurva Selubung", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-029.png](images/TugasAplikom6Salma25030630032-029.png)

Interpretasi Soal 3:
Gelombang sinus berosilasi dengan periode konstan 2*pi/3 sementara puncak dan lembahnya tepat
menyentuh sepasang kurva selubung eksponensial merah yang menyempit menuju nol.


Soal 4 (Pergeseran dan Penskalaan Fungsi Logaritma):
Gambarkan kurva y = ln(x), y = ln(x - 2), dan y = 2*ln(x) pada interval [0.1, 6].
Penyelesaian Soal 4:


\>plot2d("ln(x)", a=0.1, b=6, c=-3, d=4, color=blue, thickness=2, ...  
\>     title="Latihan 4: Transformasi Grafik Fungsi Logaritma", xl="x", yl="y");

\>plot2d("ln(x - 2)", a=2.05, b=6, color=red, thickness=2, \>add);

\>plot2d("2\*ln(x)", a=0.1, b=6, color=green, thickness=2, \>add);

\>textbox(["Biru : ln(x)", "Merah: ln(x - 2)", "Hijau: 2\*ln(x)"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-030.png](images/TugasAplikom6Salma25030630032-030.png)

Interpretasi Soal 4:
Kurva ln(x - 2) bergeser ke kanan sejauh 2 satuan dengan asimtot tegak berpindah ke x = 2,
sedangkan kurva 2*ln(x) mengalami peregangan vertikal sebesar dua kali lipat.


Soal 5 (Komposisi Fungsi Akar dan Trigonometri):
Definisikan f(x) = sqrt(x) dan g(x) = 1 + sin(x), lalu gambarkan (f o g)(x) pada [-2*pi, 2*pi].
Penyelesaian Soal 5:


\>function f5(x) &= sqrt(x);

\>function g5(x) &= 1 + sin(x);

\>function fg5(x) &= f5(g5(x));

\>plot2d("fg5", a=-2\*pi, b=2\*pi, c=0, d=1.6, color=blue, thickness=2, ...  
\>     title="Latihan 5: Komposisi Fungsi sqrt(1 + sin(x))", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-031.png](images/TugasAplikom6Salma25030630032-031.png)

Interpretasi Soal 5:
Karena 1 + sin(x) selalu berada pada rentang [0, 2], fungsi komposisi terdefinisi untuk
seluruh bilangan real dengan nilai minimum 0 di x = -pi/2, 3*pi/2 dan maksimum sqrt(2).


---

Soal 6 (Limit Sepihak Fungsi Nilai Mutlak):
Evaluasi dan visualisasikan limit kiri dan limit kanan fungsi f(x) = |x - 3|/(x - 3) di x = 3.
Penyelesaian Soal 6:


\>&limit(abs(x - 3)/(x - 3), x, 3, minus)


    
                                     - 1
    

\>&limit(abs(x - 3)/(x - 3), x, 3, plus)


    
                                      1
    

\>plot2d("-1", a=0, b=2.98, c=-2, d=2, color=blue, thickness=2, ...  
\>     title="Latihan 6: Fungsi Signum Terdigeser |x - 3|/(x - 3)", xl="x", yl="y");

\>plot2d("1", a=3.02, b=6, color=red, thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-032.png](images/TugasAplikom6Salma25030630032-032.png)

Interpretasi Soal 6:
Limit dari kiri bernilai -1 sedangkan limit dari kanan bernilai +1. Karena keduanya berbeda,
limit dua arah di x = 3 tidak ada dan membentuk fungsi tangga melompat setinggi 2 satuan.


Soal 7 (Limit Bentuk Tak Tentu Aljabar 0/0):
Hitung limit lim_{x-&gt;2} (x^3 - 8)/(x^2 - 4) secara simbolik dan visualisasikan kurvanya.
Penyelesaian Soal 7:


\>&limit((x^3 - 8)/(x^2 - 4), x, 2)


    
                                      3
    

\>plot2d("(x^3 - 8)/(x^2 - 4)", a=-1, b=4, c=0, d=6, color=blue, thickness=2, ...  
\>     title="Latihan 7: Limit lim\_{x-\>2} (x^3 - 8)/(x^2 - 4) = 3", xl="x", yl="y");

\>plot2d([2], [3], \>points, style="o", color=red, \>add):


![images/TugasAplikom6Salma25030630032-033.png](images/TugasAplikom6Salma25030630032-033.png)

Interpretasi Soal 7:
Setelah faktor pembuat nol (x - 2) disederhanakan menjadi (x^2 + 2*x + 4)/(x + 2), kurva
mulus melewati titik lubang (2, 3) sehingga nilai limitnya tepat sama dengan 3.


Soal 8 (Limit Trigonometri Bentuk Tak Tentu):
Hitung lim_{x-&gt;0} tan(3*x)/sin(5*x) secara simbolik dan plot kurvanya di sekitar x = 0.
Penyelesaian Soal 8:


\>&limit(tan(3\*x)/sin(5\*x), x, 0)


    
                                      3
                                      -
                                      5
    

\>plot2d("tan(3\*x)/sin(5\*x)", a=-0.4, b=0.4, c=0.4, d=1.2, color=blue, thickness=2, ...  
\>     title="Latihan 8: Limit lim\_{x-\>0} tan(3x)/sin(5x) = 3/5", xl="x", yl="y");

\>plot2d([0], [0.6], \>points, style="o", color=red, \>add):


![images/TugasAplikom6Salma25030630032-034.png](images/TugasAplikom6Salma25030630032-034.png)

Interpretasi Soal 8:
Sesuai sifat limit trigonometri dasar, rasio tan(3*x)/sin(5*x) mendekati perbandingan
koefisien sudutnya yaitu 3/5 = 0.6 saat x mendekati nol dari kiri maupun kanan.


Soal 9 (Limit di Tak Hingga Fungsi Rasional Berpangkat Sama):
Tentukan lim_{x-&gt;inf} (5*x^3 - 2*x + 1)/(2*x^3 + 7*x^2) dan tampilkan asimtot datarnya.
Penyelesaian Soal 9:


\>&limit((5\*x^3 - 2\*x + 1)/(2\*x^3 + 7\*x^2), x, inf)


    
                                      5
                                      -
                                      2
    

\>plot2d("(5\*x^3 - 2\*x + 1)/(2\*x^3 + 7\*x^2)", a=1, b=25, c=1, d=3, color=blue, thickness=2, ...  
\>     title="Latihan 9: Konvergensi Menuju Asimtot Datar y = 2.5", xl="x", yl="y");

\>plot2d("2.5", a=1, b=25, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-035.png](images/TugasAplikom6Salma25030630032-035.png)

Interpretasi Soal 9:
Karena derajat pembilang dan penyebut sama-sama 3, nilai limit di tak hingga ditentukan oleh
rasio koefisien pangkat tertinggi yaitu 5/2 = 2.5.


Soal 10 (Limit Tak Hingga Selisih Bentuk Akar):
Hitung lim_{x-&gt;inf} (sqrt(x^2 + 6*x) - x) secara simbolik dan plot grafiknya untuk x &gt; 0.
Penyelesaian Soal 10:


\>&limit(sqrt(x^2 + 6\*x) - x, x, inf)


    
                                      3
    

\>plot2d("sqrt(x^2 + 6\*x) - x", a=0, b=30, c=0, d=3.5, color=blue, thickness=2, ...  
\>     title="Latihan 10: Limit Bentuk Akar lim\_{x-\>inf} (sqrt(x^2 + 6x) - x) = 3", xl="x", yl="y");

\>plot2d("3", a=0, b=30, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-036.png](images/TugasAplikom6Salma25030630032-036.png)

Interpretasi Soal 10:
Melalui perkalian sekawan diperoleh bentuk 6*x/(sqrt(x^2 + 6*x) + x) yang mendekati 6/2 = 3
saat x menuju tak hingga, terlihat dari kurva yang merapat ke garis merah y = 3.


---

Soal 11 (Garis Singgung dan Garis Normal Kurva):
Tentukan persamaan garis singgung dan garis normal kurva y = x^3 - 2*x + 1 di titik (1, 0), lalu gambarkan.
Penyelesaian Soal 11:


\>function f11(x) &= x^3 - 2\*x + 1;

\>m11 &= subst(1, x, diff(f11(x), x))


    
                                      1
    

\>plot2d("f11", a=-1, b=2.5, c=-2, d=4, color=blue, thickness=2, ...  
\>     title="Latihan 11: Garis Singgung & Normal di (1, 0)", xl="x", yl="y");

\>plot2d("1\*(x - 1)", a=-1, b=2.5, color=red, thickness=2, \>add);

\>plot2d("-1\*(x - 1)", a=-1, b=2.5, color=green, thickness=2, \>add);

\>plot2d([1], [0], \>points, style="o", color=black, \>add):


![images/TugasAplikom6Salma25030630032-037.png](images/TugasAplikom6Salma25030630032-037.png)

Interpretasi Soal 11:
Gradien garis singgung di x = 1 adalah f'(1) = 3(1)^2 - 2 = 1 (garis merah y = x - 1),
sedangkan garis normal yang tegak lurus dengannya memiliki gradien -1 (garis hijau y = -x + 1).


Soal 12 (Turunan Fungsi Logaritma dan Eksponensial Gabungan):
Hitung turunan pertama f(x) = x^2 * ln(x) untuk x &gt; 0 dan gambarkan keduanya.
Penyelesaian Soal 12:


\>function f12(x) &= x^2 \* ln(x);

\>function df12(x) &= diff(f12(x), x);

\>plot2d(["f12", "df12"], a=0.05, b=2.5, c=-1, d=6, color=[blue, red], thickness=2, ...  
\>     title="Latihan 12: f(x) = x^2 ln(x) dan Turunannya", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-038.png](images/TugasAplikom6Salma25030630032-038.png)

Interpretasi Soal 12:
Menggunakan aturan perkalian diperoleh f'(x) = 2*x*ln(x) + x. Kurva biru f(x) mencapai titik
minimum lokal di x = exp(-0.5) = 0.6065 tempat kurva merah f'(x) memotong sumbu x.


Soal 13 (Titik Ekstrem Lokal dan Titik Belok Polinomial):
Tentukan titik kritis dan titik belok fungsi f(x) = x^3 - 6*x^2 + 9*x + 1, lalu visualisasikan.
Penyelesaian Soal 13:


\>function f13(x) &= x^3 - 6\*x^2 + 9\*x + 1;

\>&solve(diff(f13(x), x) = 0, x)


    
                                [x = 3, x = 1]
    

\>&solve(diff(f13(x), x, 2) = 0, x)


    
                                   [x = 2]
    

\>plot2d("f13", a=-0.5, b=4.5, c=-1, d=6, color=blue, thickness=2, ...  
\>     title="Latihan 13: Ekstrem Lokal (1,5), (3,1) & Titik Belok (2,3)", xl="x", yl="y");

\>plot2d([1, 2, 3], [5, 3, 1], \>points, style="o", color=red, \>add):


![images/TugasAplikom6Salma25030630032-039.png](images/TugasAplikom6Salma25030630032-039.png)

Interpretasi Soal 13:
Kurva mencapai maksimum lokal di (1, 5), minimum lokal di (3, 1), dan berubah kecekungan
tepat di titik belok (2, 3) di mana turunan keduanya f''(2) = 0.


Soal 14 (Turunan Fungsi Trigonometri Invers):
Hitung turunan dari f(x) = atan(2*x) dan gambarkan fungsi beserta turunannya pada [-3, 3].
Penyelesaian Soal 14:


\>function f14(x) &= atan(2\*x);

\>function df14(x) &= diff(f14(x), x);

\>plot2d(["f14", "df14"], a=-3, b=3, c=-1.8, d=2.2, color=[blue, red], thickness=2, ...  
\>     title="Latihan 14: f(x) = atan(2x) dan Turunannya 2/(4x^2 + 1)", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-040.png](images/TugasAplikom6Salma25030630032-040.png)

Interpretasi Soal 14:
Fungsi f(x) = atan(2*x) naik monoton dari -pi/2 menuju pi/2 sehingga turunannya (kurva merah)
selalu bernilai positif dengan puncak laju kenaikan maksimum 2 di x = 0.


Soal 15 (Aplikasi Optimasi: Volume Kotak Tanpa Tutup Maksimum):
Selembar karton berukuran 12 x 12 cm dipotong persegi bersisi x di keempat sudutnya lalu
dilipat menjadi kotak tanpa tutup. Tentukan x agar volume V(x) = x*(12 - 2*x)^2 maksimum.
Penyelesaian Soal 15:


\>function V15(x) &= x\*(12 - 2\*x)^2;

\>&solve(diff(V15(x), x) = 0, x)


    
                                [x = 2, x = 6]
    

\>plot2d("V15", a=0, b=6, c=0, d=140, color=blue, thickness=2, ...  
\>     title="Latihan 15: Optimasi Volume Kotak V(x) = x(12 - 2x)^2", xl="Potongan x (cm)", yl="Volume (cm^3)");

\>plot2d([2], [128], \>points, style="o", color=red, \>add);

\>label("Maksimum (2, 128)", 2.15, 126):


![images/TugasAplikom6Salma25030630032-041.png](images/TugasAplikom6Salma25030630032-041.png)

Interpretasi Soal 15:
Pada domain fisik 0 &lt; x &lt; 6, titik kritis terjadi di x = 2 cm yang menghasilkan volume kotak
maksimum sebesar V(2) = 2 * 8^2 = 128 cm^3.


---

Soal 16 (Integral Tak Tentu Fungsi Polinomial dan Akar):
Hitung integral tak tentu dari f(x) = 6*x^2 - 4*sqrt(x) + 3/x^2 secara simbolik.
Penyelesaian Soal 16:


\>&integrate(6\*x^2 - 4\*sqrt(x) + 3/x^2, x)


    
                                        3/2
                                 3   8 x      3
                              2 x  - ------ - -
                                       3      x
    

Interpretasi Soal 16:
Menggunakan aturan pangkat integral x^n dx = x^(n+1)/(n+1) + C diperoleh antiderivatif eksak
2*x^3 - (8/3)*x^(3/2) - 3/x + C untuk x &gt; 0.


Soal 17 (Integral Tak Tentu Fungsi Trigonometri Berpangkat):
Hitung integral tak tentu dari sin(x)^2 dan cos(x)^3 secara simbolik.
Penyelesaian Soal 17:


\>&integrate(sin(x)^2, x)


    
                                     sin(2 x)
                                 x - --------
                                        2
                                 ------------
                                      2
    

\>&integrate(cos(x)^3, x)


    
                                           3
                                        sin (x)
                               sin(x) - -------
                                           3
    

Interpretasi Soal 17:
Identitas sudut ganda mengubah sin^2(x) menjadi (1 - cos(2x))/2 sehingga terintegrasi menjadi
x/2 - sin(2x)/4 + C, sedangkan cos^3(x) menghasilkan sin(x) - sin^3(x)/3 + C.


Soal 18 (Integral Substitusi Bentuk Pecahan):
Hitung integral tak tentu dari f(x) = (4*x)/(2*x^2 + 5) dan visualisasikan integran serta hasilnya.
Penyelesaian Soal 18:


\>function f18(x) &= (4\*x)/(2\*x^2 + 5);

\>function F18(x) &= integrate(f18(x), x);

\>plot2d(["f18", "F18"], a=-3, b=3, c=-1.5, d=3.5, color=[blue, red], thickness=2, ...  
\>     title="Latihan 18: Integran 4x/(2x^2 + 5) & Antiderivatif ln(2x^2 + 5)", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-042.png](images/TugasAplikom6Salma25030630032-042.png)

Interpretasi Soal 18:
Karena pembilang 4*x merupakan turunan persis dari penyebut 2*x^2 + 5, integralnya menghasilkan
fungsi logaritma natural F(x) = ln(2*x^2 + 5) + C yang simetris genap.


Soal 19 (Integral Parsial Fungsi Logaritma Natural):
Tentukan integral tak tentu dari f(x) = ln(x) untuk x &gt; 0 dan gambarkan kedua kurva.
Penyelesaian Soal 19:


\>function f19(x) &= ln(x);

\>function F19(x) &= integrate(f19(x), x);

\>plot2d(["f19", "F19"], a=0.05, b=4, c=-2.5, d=3, color=[blue, red], thickness=2, ...  
\>     title="Latihan 19: f(x) = ln(x) dan Antiderivatif x\*ln(x) - x", xl="x", yl="y"):


![images/TugasAplikom6Salma25030630032-043.png](images/TugasAplikom6Salma25030630032-043.png)

Interpretasi Soal 19:
Dengan memilih u = ln(x) dan dv = dx pada rumus integrasi parsial diperoleh F(x) = x*ln(x) - x + C
yang memiliki titik minimum global di x = 1 (tepat saat ln(1) = 0).


Soal 20 (Masalah Nilai Awal / Menentukan Konstanta C):
Diketahui gradien kurva f'(x) = 3*x^2 - 2*x + 1 dan kurva melalui titik (2, 7). Tentukan f(x).
Penyelesaian Soal 20:


\>&integrate(3\*x^2 - 2\*x + 1, x)


    
                                  3    2
                                 x  - x  + x
    

\>C20 &= 7 - subst(2, x, integrate(3\*x^2 - 2\*x + 1, x))


    
                                      1
    

\>function f20(x) &= integrate(3\*x^2 - 2\*x + 1, x) + 1


    
                                3    2
                               x  - x  + x + 1
    

\>plot2d("f20", a=-1, b=3, c=-2, d=16, color=blue, thickness=2, ...  
\>     title="Latihan 20: Kurva Khusus f(x) = x^3 - x^2 + x + 1 Melalui (2, 7)", xl="x", yl="y");

\>plot2d([2], [7], \>points, style="o", color=red, \>add):


![images/TugasAplikom6Salma25030630032-044.png](images/TugasAplikom6Salma25030630032-044.png)

Interpretasi Soal 20:
Substitusi titik syarat awal (2, 7) menentukan nilai konstanta integrasi tunggal C = 1,
sehingga diperoleh kurva solusi unik f(x) = x^3 - x^2 + x + 1.


---

Soal 21 (Integral Tentu Fungsi Eksponensial):
Hitung nilai eksak integral_0^2 exp(-x) dx dan arsir daerah luasnya.
Penyelesaian Soal 21:


\>&integrate(exp(-x), x, 0, 2)


    
                                        - 2
                                   1 - E
    

\>xl21 = linspace(0, 2, 150);

\>plot2d([xl21, fliplr(xl21)], [exp(-xl21), 0\*xl21], \>filled, fillcolor=lightblue, ...  
\>     a=-0.2, b=2.5, c=0, d=1.2, title="Latihan 21: Luas di Bawah y = exp(-x) pada [0, 2]", xl="x", yl="y");

\>plot2d("exp(-x)", a=0, b=2.5, color=blue, thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-045.png](images/TugasAplikom6Salma25030630032-045.png)

Interpretasi Soal 21:
Luas daerah di bawah kurva peluruhan eksponensial pada selang [0, 2] bernilai eksak
1 - exp(-2) atau sekitar 0.8647 satuan luas.


Soal 22 (Luas Bertanda / Net Signed Area Fungsi Sinus):
Evaluasi integral_0^pi sin(x) dx dan integral_0^(2*pi) sin(x) dx serta jelaskan perbedaannya.
Penyelesaian Soal 22:


\>&integrate(sin(x), x, 0, pi)


    
                                      2
    

\>&integrate(sin(x), x, 0, 2\*pi)


    
                                      0
    

\>xl22a = linspace(0, pi, 100);

\>xl22b = linspace(pi, 2\*pi, 100);

\>plot2d([xl22a, fliplr(xl22a)], [sin(xl22a), 0\*xl22a], \>filled, fillcolor=lightgreen, ...  
\>     a=0, b=2\*pi, c=-1.2, d=1.2, title="Latihan 22: Luas Positif [0, pi] vs Luas Negatif [pi, 2pi]", xl="x", yl="y");

\>plot2d([xl22b, fliplr(xl22b)], [sin(xl22b), 0\*xl22b], \>filled, fillcolor=red, \>add);

\>plot2d("sin(x)", a=0, b=2\*pi, color=blue, thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-046.png](images/TugasAplikom6Salma25030630032-046.png)

Interpretasi Soal 22:
Lengkungan hijau di atas sumbu x memiliki luas +2, sedangkan lengkungan merah di bawah sumbu x
bernilai -2 sehingga total integral tentu pada [0, 2*pi] saling meniadakan menjadi nol.


Soal 23 (Luas Daerah Antara Dua Kurva Trigonometri):
Hitung luas daerah tertutup yang dibatasi oleh y = cos(x) dan y = sin(x) pada [pi/4, 5*pi/4].
Penyelesaian Soal 23:


\>&integrate(sin(x) - cos(x), x, pi/4, 5\*pi/4)


    
                                      3/2
                                     2
    

\>xl23 = linspace(pi/4, 5\*pi/4, 150);

\>plot2d([xl23, fliplr(xl23)], [sin(xl23), fliplr(cos(xl23))], \>filled, fillcolor=yellow, ...  
\>     a=0, b=4.5, c=-1.2, d=1.2, title="Latihan 23: Daerah Antara sin(x) dan cos(x) [pi/4, 5pi/4]", xl="x", yl="y");

\>plot2d(["sin(x)", "cos(x)"], a=0, b=4.5, color=[blue, red], thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-047.png](images/TugasAplikom6Salma25030630032-047.png)

Interpretasi Soal 23:
Pada selang [pi/4, 5*pi/4], kurva sin(x) berada di atas cos(x) dan membentuk simpul tertutup
dengan luas eksak 2*sqrt(2) atau sekitar 2.8284 satuan luas.


Soal 24 (Nilai Rata-Rata Fungsi pada Suatu Interval):
Tentukan nilai rata-rata fungsi f(x) = x^2 + 1 pada interval [0, 3].
Penyelesaian Soal 24:


\>frata24 &= (1/(3 - 0)) \* integrate(x^2 + 1, x, 0, 3)


    
                                      4
    

\>plot2d("x^2 + 1", a=0, b=3, c=0, d=11, color=blue, thickness=2, ...  
\>     title="Latihan 24: Nilai Rata-Rata Fungsi f\_avg = 4 pada [0, 3]", xl="x", yl="y");

\>plot2d("4", a=0, b=3, color=red, style="--", thickness=2, \>add):


![images/TugasAplikom6Salma25030630032-048.png](images/TugasAplikom6Salma25030630032-048.png)

Interpretasi Soal 24:
Luas di bawah parabola y = x^2 + 1 pada [0, 3] adalah 12 satuan, yang setara dengan luas
persegi panjang beralas 3 dan tinggi rata-rata konstan y = 4.


Soal 25 (Volume Benda Putar Kerucut Terpancung):
Hitung volume benda putar jika garis y = 0.5*x + 1 pada [0, 4] diputar mengelilingi sumbu x.
Penyelesaian Soal 25:


\>&pi \* integrate((0.5\*x + 1)^2, x, 0, 4)


    
                                    52 pi
                                    -----
                                      3
    

\>plot3d("0.5\*x + 1", a=0, b=4, rotate=1, n=50, \>hue, ...  
\>     title="Latihan 25: Benda Putar Kerucut Terpancung (V = 52\*pi/3)"):


![images/TugasAplikom6Salma25030630032-049.png](images/TugasAplikom6Salma25030630032-049.png)

Interpretasi Soal 25:
Pemutaran segmen garis miring menghasilkan kerucut terpancung (frustum) dengan jari-jari
kecil r = 1, jari-jari besar R = 3, tinggi 4, dan volume eksak 52*pi/3 satuan volume.


---

Soal 26 (Limit Barisan Eksponensial Rasional):
Selidiki kekonvergenan barisan a_n = (1 + 2/n)^n untuk n = 1 sampai 40.
Penyelesaian Soal 26:


\>&limit((1 + 2/n)^n, n, inf)


    
                                       2
                                      E
    

\>nb26 = 1:40;

\>ab26 = (1 + 2/nb26)^nb26;

\>plot2d(nb26, ab26, \>points, style="o", color=blue, a=0, b=41, c=2.5, d=8, ...  
\>     title="Latihan 26: Kekonvergenan Barisan (1 + 2/n)^n -\> exp(2)", xl="n", yl="a\_n");

\>plot2d("exp(2)", a=0, b=41, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-050.png](images/TugasAplikom6Salma25030630032-050.png)

Interpretasi Soal 26:
Barisan naik monoton dan mendekati bilangan Euler berpangkat dua exp(2) atau sekitar 7.3891
sebagai batas atas asimtotiknya.


Soal 27 (Uji Deret-p Konvergen):
Hitung jumlah tak hingga deret Basel sum_{n=1}^inf 1/n^2 dan plot jumlah parsialnya hingga N = 25.
Penyelesaian Soal 27:


\>&sum(1/n^2, n, 1, inf)


    
                                       2
                                     pi
                                     ---
                                      6
    

\>nd27 = 1:25;

\>Sd27 = cumsum(1/nd27^2);

\>plot2d(nd27, Sd27, \>points, style="o", color=blue, a=0, b=26, c=0.9, d=1.8, ...  
\>     title="Latihan 27: Konvergensi Deret-p sum 1/n^2 -\> pi^2/6", xl="N", yl="Jumlah Parsial S\_N");

\>plot2d("pi^2/6", a=0, b=26, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-051.png](images/TugasAplikom6Salma25030630032-051.png)

Interpretasi Soal 27:
Karena pangkat p = 2 &gt; 1, deret-p ini konvergen menuju nilai eksak pi^2/6 atau sekitar 1.6449.


Soal 28 (Deret Teleskopik):
Hitung jumlah deret teleskopik sum_{n=1}^inf 1/(n*(n + 1)) dan visualisasikan jumlah parsialnya.
Penyelesaian Soal 28:


\>&sum(1/(n\*(n + 1)), n, 1, inf)


    
                                 inf
                                 ====
                                 \       1
                                  &gt;    ------
                                 /      2
                                 ====  n  + n
                                 n = 1
    

\>nd28 = 1:20;

\>Sd28 = cumsum(1/(nd28\*(nd28 + 1)));

\>plot2d(nd28, Sd28, \>points, style="o", color=blue, a=0, b=21, c=0.4, d=1.1, ...  
\>     title="Latihan 28: Deret Teleskopik sum 1/(n(n+1)) -\> 1", xl="N", yl="Jumlah Parsial S\_N");

\>plot2d("1", a=0, b=21, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-052.png](images/TugasAplikom6Salma25030630032-052.png)

Interpretasi Soal 28:
Melalui dekomposisi pecahan parsial 1/n - 1/(n+1), suku-suku tengah saling meniadakan
sehingga jumlah parsial ke-N tepat sama dengan 1 - 1/(N+1) yang menuju 1.


Soal 29 (Deret Geometri Berganti Tanda):
Hitung jumlah deret geometri selang-seling sum_{n=0}^inf (-1/3)^n dan plot osilasi jumlah parsialnya.
Penyelesaian Soal 29:


\>&sum((-1/3)^n, n, 0, inf)


    
                                      3
                                      -
                                      4
    

\>nd29 = 0:14;

\>Sd29 = cumsum((-1/3)^nd29);

\>plot2d(nd29, Sd29, \>points, style="\*", color=blue, a=-0.5, b=15, c=0.6, d=1.05, ...  
\>     title="Latihan 29: Deret Geometri Berganti Tanda sum (-1/3)^n -\> 3/4", xl="N", yl="Jumlah Parsial S\_N");

\>plot2d("0.75", a=-0.5, b=15, color=red, style="--", \>add):


![images/TugasAplikom6Salma25030630032-053.png](images/TugasAplikom6Salma25030630032-053.png)

Interpretasi Soal 29:
Jumlah parsial berosilasi naik dan turun di sekitar garis batas y = 0.75 (3/4) dengan simpangan
yang menyusut eksponensial sebesar faktor 1/3 pada setiap langkah.


Soal 30 (Polinomial Taylor untuk Fungsi Kosinus):
Bandingkan kurva cos(x) dengan hampiran Taylor derajat 2 (1 - x^2/2) dan derajat 4 (1 - x^2/2 + x^4/24).
Penyelesaian Soal 30:


\>plot2d(["cos(x)", "1 - x^2/2", "1 - x^2/2 + x^4/24"], a=-3, b=3, c=-1.5, d=1.5, ...  
\>     color=[black, red, blue], thickness=2, title="Latihan 30: Hampiran Deret Taylor untuk cos(x)", xl="x", yl="y");

\>textbox(["Hitam: cos(x) eksak", "Merah: Orde 2", "Biru : Orde 4"], x=0.05, y=0.05):


![images/TugasAplikom6Salma25030630032-054.png](images/TugasAplikom6Salma25030630032-054.png)

Interpretasi Soal 30:
Polinomial Taylor derajat 4 mempertahankan kelengkungan kurva kosinus dengan sangat akurat
di seluruh selang [-2, 2] sebelum mulai menyimpang di tepi interval.


---

Soal 31 (Grafik Permukaan 3D Gelombang Simetris):
Gambarkan permukaan fungsi dua variabel z = cos(x)*cos(y) pada [-pi, pi] x [-pi, pi] dengan kontur.
Penyelesaian Soal 31:


\>plot3d("cos(x)\*cos(y)", a=-pi, b=pi, c=-pi, d=pi, n=60, \>spectral, \>contour, ...  
\>     title="Latihan 31: Permukaan 3D & Kontur z = cos(x)\*cos(y)"):


![images/TugasAplikom6Salma25030630032-055.png](images/TugasAplikom6Salma25030630032-055.png)

Interpretasi Soal 31:
Permukaan membentuk pola papan catur puncak (+1) dan lembah (-1) yang teratur, dengan puncak
pusat berada di (0, 0, 1) dan empat lembah di (+/- pi, 0) serta (0, +/- pi).


Soal 32 (Turunan Parsial dan Titik Pelana / Saddle Point):
Analisis titik kritis fungsi f(x, y) = x^2 - y^2 + 2*x + 4*y menggunakan turunan parsial simbolik.
Penyelesaian Soal 32:


\>function f32(x, y) &= x^2 - y^2 + 2\*x + 4\*y;

\>&solve([diff(f32(x, y), x) = 0, diff(f32(x, y), y) = 0], [x, y])


    
                              [[x = - 1, y = 2]]
    

\>plot3d("f32", a=-4, b=2, c=-1, d=5, n=50, \>hue, ...  
\>     title="Latihan 32: Permukaan dengan Titik Pelana di (-1, 2, 3)"):


![images/TugasAplikom6Salma25030630032-056.png](images/TugasAplikom6Salma25030630032-056.png)

Interpretasi Soal 32:
Turunan parsial kedua f_xx = 2 dan f_yy = -2 memiliki tanda berlawanan (determinan Hessian -4 &lt; 0),
sehingga titik kritis (-1, 2, 3) merupakan titik pelana (saddle point).


Soal 33 (Vektor Gradien dan Arah Kenaikan Tercuram):
Hitung komponen gradien df/dx dan df/dy dari f(x, y) = ln(x^2 + y^2 + 1) dan gambarkan permukaannya.
Penyelesaian Soal 33:


\>function f33(x, y) &= ln(x^2 + y^2 + 1);

\>&diff(f33(x, y), x)


    
                                     2 x
                                 -----------
                                  2    2
                                 y  + x  + 1
    

\>&diff(f33(x, y), y)


    
                                     2 y
                                 -----------
                                  2    2
                                 y  + x  + 1
    

\>plot3d("f33", r=3, n=50, \>spectral, ...  
\>     title="Latihan 33: Permukaan Corong Logaritmik z = ln(x^2 + y^2 + 1)"):


![images/TugasAplikom6Salma25030630032-057.png](images/TugasAplikom6Salma25030630032-057.png)

Interpretasi Soal 33:
Vektor gradien grad(f) = [2*x/(x^2 + y^2 + 1), 2*y/(x^2 + y^2 + 1)] selalu mengarah radial
keluar menjauhi titik minimum pusat (0, 0, 0).


Soal 34 (Integral Lipat Dua pada Daerah Persegi Panjang):
Evaluasi integral lipat dua integral_0^pi integral_0^pi sin(x)*sin(y) dy dx dan plot permukaannya.
Penyelesaian Soal 34:


\>&integrate(integrate(sin(x)\*sin(y), y, 0, pi), x, 0, pi)


    
                                      4
    

\>plot3d("sin(x)\*sin(y)", a=0, b=pi, c=0, d=pi, n=50, \>spectral, ...  
\>     title="Latihan 34: Volume Kubah z = sin(x)\*sin(y) pada [0, pi]^2 (V = 4)"):


![images/TugasAplikom6Salma25030630032-058.png](images/TugasAplikom6Salma25030630032-058.png)

Interpretasi Soal 34:
Karena integran dapat dipisahkan menjadi perkalian sin(x)*sin(y), integral lipat dua bernilai
(integral_0^pi sin(x) dx) * (integral_0^pi sin(y) dy) = 2 * 2 = 4 satuan volume.


Soal 35 (Integral Lipat Dua untuk Luas/Volume di Bawah Bidang Miring):
Hitung integral_0^2 integral_0^2 (6 - x - y) dy dx dan gambarkan bidang miring tersebut.
Penyelesaian Soal 35:


\>&integrate(integrate(6 - x - y, y, 0, 2), x, 0, 2)


    
                                      16
    

\>plot3d("6 - x - y", a=0, b=2, c=0, d=2, n=30, color=lightblue, ...  
\>     title="Latihan 35: Volume Prisma Terpancung z = 6 - x - y (V = 16)"):


![images/TugasAplikom6Salma25030630032-059.png](images/TugasAplikom6Salma25030630032-059.png)

Interpretasi Soal 35:
Bidang miring z = 6 - x - y berada sepenuhnya di atas persegi alas [0, 2] x [0, 2] dengan
ketinggian rata-rata 4, membentuk prisma terpancung bervolume 4 * 4 = 16 satuan volume.


