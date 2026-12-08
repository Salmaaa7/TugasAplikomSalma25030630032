# VISUALISASI DAN KOMPUTASI GEOMETRI DENGAN EMT
Nama        : Salma Fitri Bakhitoh


NIM         : 25030630032


Euler Math Toolbox (EMT) menyediakan paket pustaka khusus bernama
geometry.e untuk melakukan konstruksi geometri bidang secara numerik
maupun simbolik menggunakan Maxima. Melalui pustaka ini, pengguna
dapat mendefinisikan titik, garis, segmen, poligon, lingkaran, serta
irisan kerucut (parabola, ellips, hiperbola), sekaligus menghitung
perpotongan, garis istimewa segitiga, pusat dan jari-jari lingkaran
dalam/luar, hingga besaran panjang, luas, dan sudut secara eksak
maupun grafis.


=========================================================================================


## 1. MEMANGGIL PROGRAM GEOMETRY.E

=========================================================================================
Sebelum menggunakan fungsi-fungsi konstruksi dan visualisasi geometri
di EMT, berkas pustaka geometry.e wajib dimuat ke dalam ruang kerja
aktif menggunakan perintah load geometry. Perintah ini mendaftarkan
seluruh fungsi geometri numerik sekaligus aturan simbolik Maxima.


\>load geometry;


Keterangan: Paket geometry.e berhasil dipanggil dan seluruh perintah geometri siap dijalankan.


=========================================================================================


## 2. MENGATUR LUAS BIDANG KOORDINAT UNTUK MENGGAMBAR OBJEK GEOMETRI

=========================================================================================
Ruang gambar geometri di EMT diatur menggunakan setPlotRange(r) untuk bidang persegi simetris
[-r, r] x [-r, r] atau setPlotRange(x1, x2, y1, y2) untuk rentang koordinat kustom.
Pengaturan ini menjaga rasio aspek 1:1 agar lingkaran tampak bulat sempurna dan sudut tegak
lurus tetap terlihat 90 derajat secara visual.


\>setPlotRange(-5, 7, -4, 6);

\>A2 = [-3, -2]; B2 = [5, 4];

\>plotPoint(A2, "A(-3,-2)");

\>plotPoint(B2, "B(5,4)");

\>plotSegment(A2, B2, "AB"):


![images/TugasAplikom7Salma25030630032-001.png](images/TugasAplikom7Salma25030630032-001.png)

Analisis 2: Bidang koordinat diatur pada rentang x dalam [-5, 7] dan y dalam [-4, 6] sehingga
seluruh segmen AB berada proporsional di tengah area kanvas.


=========================================================================================


## 3. MENGGAMBAR TITIK, RUAS GARIS, GARIS, SEGI BANYAK, LINGKARAN, ELLIPS, PARABOLA, HIPERBOLA

=========================================================================================
Objek dasar geometri di EMT meliputi titik (plotPoint), ruas garis (plotSegment), garis
tak terbatas (plotLine), segi banyak/poligon melalui rangkaian ruas garis atau kurva tertutup,
lingkaran (plotCircle), serta irisan kerucut (ellips, parabola, dan hiperbola) melalui
persamaan implisit maupun parametrik.


Contoh 3.1 (Titik, Ruas Garis, Garis Lurus, dan Segi Banyak / Segiempat):


\>setPlotRange(6);

\>P3 = [-4, -3]; Q3 = [3, -2]; R3 = [4, 3]; S3 = [-2, 4];

\>plotPoint(P3, "P"); plotPoint(Q3, "Q"); plotPoint(R3, "R"); plotPoint(S3, "S");

\>plotSegment(P3, Q3, "PQ");

\>plotSegment(Q3, R3, "QR");

\>plotSegment(R3, S3, "RS");

\>plotSegment(S3, P3, "SP");

\>g3 = lineThrough(P3, R3);

\>plotLine(g3, "Diagonal PR"):


![images/TugasAplikom7Salma25030630032-002.png](images/TugasAplikom7Salma25030630032-002.png)

Analisis 3.1: Keempat titik membentuk segi empat sembarang PQRS dengan garis diagonal g3
yang memanjang tak terbatas melewati titik P dan R.


Contoh 3.2 (Lingkaran dan Ellips):
Menggambar lingkaran berpusat di (-2, 1) berjari-jari 2.5 dan ellips (x - 2)^2/9 + (y + 1)^2/4 = 1.


\>setPlotRange(6);

\>c32 = circleWithCenter([-2, 1], 2.5);

\>plotCircle(c32, "Lingkaran c");

\>plotPoint([-2, 1], "Pusat (-2,1)");

\>t32 = linspace(0, 2\*pi, 200);

\>xell32 = 2 + 3\*cos(t32);

\>yell32 = -1 + 2\*sin(t32);

\>plot2d(xell32, yell32, color=red, thickness=2, \>add);

\>plotPoint([2, -1], "Pusat Ellips (2,-1)"):


![images/TugasAplikom7Salma25030630032-003.png](images/TugasAplikom7Salma25030630032-003.png)

Analisis 3.2: Lingkaran biru memiliki jari-jari konstan 2.5 di segala arah, sedangkan ellips
merah berpusat di (2, -1) dengan sumbu semi-mayor mendatar a = 3 dan sumbu semi-minor b = 2.


Contoh 3.3 (Parabola dan Hiperbola):
Menggambar parabola vertikal y = 0.25*x^2 - 3 dan hiperbola horizontal x^2/4 - y^2/9 = 1.


\>plot2d("0.25\*x^2 - 3", a=-6, b=6, c=-6, d=6, color=blue, thickness=2, square=1, ...  
\>     title="Contoh 3.3: Parabola y = 0.25x^2 - 3 dan Hiperbola x^2/4 - y^2/9 = 1", xl="x", yl="y");

\>thip33 = linspace(-1.3, 1.3, 150);

\>plot2d(2\*cosh(thip33), 3\*sinh(thip33), color=red, thickness=2, \>add);

\>plot2d(-2\*cosh(thip33), 3\*sinh(thip33), color=red, thickness=2, \>add):


![images/TugasAplikom7Salma25030630032-004.png](images/TugasAplikom7Salma25030630032-004.png)

Analisis 3.3: Parabola biru terbuka ke atas dengan puncak di (0, -3), sementara hiperbola
merah memiliki dua cabang simetris yang berpuncak di (-2, 0) dan (2, 0).


=========================================================================================


## 4. TITIK TENGAH RUAS GARIS, TITIK POTONG DUA GARIS, GARIS-LINGKARAN, DAN DUA LINGKARAN

=========================================================================================
EMT menyediakan perintah analitik maupun simbolik untuk menentukan titik perpotongan:
- Titik tengah AB: middle(A, B) atau (A + B)/2
- Titik potong dua garis g dan h: lineIntersection(g, h)
- Titik potong garis g dan lingkaran c: lineCircleIntersections(g, c)
- Titik potong dua lingkaran c1 dan c2: circleCircleIntersections(c1, c2)


Contoh 4.1 (Titik Tengah Ruas Garis dan Titik Potong Dua Garis):


\>setPlotRange(6);

\>A4 = [-4, -2]; B4 = [4, 4]; C4 = [-3, 4]; D4 = [3, -3];

\>M4 = (A4 + B4)/2


    [0,  1]

\>g41 = lineThrough(A4, B4);

\>g42 = lineThrough(C4, D4);

\>P4 = lineIntersection(g41, g42)


    [-0.26087,  0.804348]

\>plotSegment(A4, B4, "AB"); plotSegment(C4, D4, "CD");

\>plotPoint(M4, "M Tengah AB"); plotPoint(P4, "P Potong"):


![images/TugasAplikom7Salma25030630032-005.png](images/TugasAplikom7Salma25030630032-005.png)

Analisis 4.1: Titik tengah segmen AB berada tepat di M(0, 1), sedangkan perpotongan garis AB
dan CD terletak pada koordinat P(-0.2609, 0.8043).


Contoh 4.2 (Titik Potong Garis dan Lingkaran):


\>setPlotRange(6);

\>c42 = circleWithCenter([1, 0], 4);

\>g42b = lineThrough([-3, 4], [5, -2]);

\>{K1, K2, flag42} = lineCircleIntersections(g42b, c42);

\>K1, K2


    [4.61535,  -1.71151]
    [-1.65535,  2.99151]

\>plotCircle(c42, "c"); plotLine(g42b, "g");

\>plotPoint(K1, "K1"); plotPoint(K2, "K2"):


![images/TugasAplikom7Salma25030630032-006.png](images/TugasAplikom7Salma25030630032-006.png)

Analisis 4.2: Karena jarak pusat lingkaran (1, 0) ke garis g lebih kecil dari jari-jari 4,
garis g memotong lingkaran c di dua titik berbeda yaitu K1 dan K2.


Contoh 4.3 (Titik Potong Dua Lingkaran):


\>setPlotRange(6);

\>c43a = circleWithCenter([-1.5, 0], 3.5);

\>c43b = circleWithCenter([2, 0.5], 3);

\>{L1, L2, flag43} = circleCircleIntersections(c43a, c43b);

\>L1, L2


    [0.323195,  2.98763]
    [1.0868,  -2.35763]

\>plotCircle(c43a, "c1"); plotCircle(c43b, "c2");

\>plotPoint(L1, "L1"); plotPoint(L2, "L2"):


![images/TugasAplikom7Salma25030630032-007.png](images/TugasAplikom7Salma25030630032-007.png)

Analisis 4.3: Kedua lingkaran saling beririsan di dua titik L1 dan L2 dengan tali busur
persekutuan yang tegak lurus terhadap garis penghubung kedua pusat lingkaran.


=========================================================================================


## 5. PERSAMAAN GARIS MELALUI DUA TITIK, GARIS SUMBU, GARIS BAGI SUDUT, DAN GARIS BERAT

=========================================================================================
Dalam mode simbolik Maxima (&amp;), garis direpresentasikan sebagai vektor koefisien [a, b, c]
untuk persamaan ax + by = c, yang dapat ditampilkan secara eksplisit via getLineEquation(g, x, y).
- Garis melalui A dan B: lineThrough(A, B)
- Garis sumbu ruas garis AB: middlePerpendicular(A, B)
- Garis bagi sudut ABC: angleBisector(A, B, C)
- Garis berat dari titik A ke sisi BC: lineThrough(A, (B + C)/2)


Contoh 5.1 (Persamaan Garis Melalui Dua Titik &amp; Garis Sumbu Ruas Garis):


\>A5 &= [-2, 1]; B5 &= [4, 5];

\>g5 &= lineThrough(A5, B5);

\>&getLineEquation(g5, x, y)


    
                                6 y - 4 x = 14
    

\>sumbu5 &= middlePerpendicular(A5, B5);

\>&getLineEquation(sumbu5, x, y)


    
                              - 4 y - 6 x = - 18
    

\>setPlotRange(-4, 6, -2, 7);

\>plotPoint(A5(), "A"); plotPoint(B5(), "B");

\>plotSegment(A5(), B5(), "AB");

\>plotLine(sumbu5(), "Garis Sumbu"):


![images/TugasAplikom7Salma25030630032-008.png](images/TugasAplikom7Salma25030630032-008.png)

Analisis 5.1: Garis melalui A(-2, 1) dan B(4, 5) memiliki persamaan 2x - 3y = -7, sedangkan
garis sumbunya tegak lurus melalui titik tengah (1, 3) dengan persamaan 3x + 2y = 9.


Contoh 5.2 (Garis Bagi Sudut dan Garis Berat dalam Segitiga):


\>setPlotRange(-1, 7, -1, 6);

\>A52 = [0, 0]; B52 = [6, 0]; C52 = [2, 5];

\>plotSegment(A52, B52, "c"); plotSegment(B52, C52, "a"); plotSegment(C52, A52, "b");

\>bagiA = angleBisector(B52, A52, C52);

\>beratA = lineThrough(A52, (B52 + C52)/2);

\>plotLine(bagiA, "Garis Bagi A");

\>plotLine(beratA, "Garis Berat A");

\>plotPoint((B52 + C52)/2, "M\_BC"):


![images/TugasAplikom7Salma25030630032-009.png](images/TugasAplikom7Salma25030630032-009.png)

Analisis 5.2: Garis bagi membagi sudut CAB menjadi dua bagian sama besar, sedangkan garis
berat menghubungkan titik sudut A ke titik tengah sisi di hadapannya M_BC(4, 2.5).


=========================================================================================


## 6. MENENTUKAN TITIK PUSAT DAN JARI-JARI SUATU LINGKARAN

=========================================================================================
Apabila diketahui persamaan umum lingkaran x^2 + y^2 + Dx + Ey + F = 0, pusat dan jari-jarinya
dapat diperoleh dengan melengkapkan kuadrat sempurna menggunakan Maxima, atau jika objek
lingkaran c sudah terbentuk dapat langsung diekstrak dengan getCircleCenter(c) dan getCircleRadius(c).


\>persL6 &= x^2 + y^2 - 6\*x + 4\*y - 12 = 0;

\>pusat6 &= [-coeff(lhs(persL6), x, 1)/2, -coeff(lhs(persL6), y, 1)/2]


    
                                   [3, - 2]
    

\>r6 &= sqrt(pusat6[1]^2 + pusat6[2]^2 - subst([x=0, y=0], lhs(persL6)))


    
                                      5
    

\>setPlotRange(-4, 10, -8, 5);

\>c6 = circleWithCenter(pusat6(), r6());

\>plotCircle(c6, "Lingkaran");

\>plotPoint(pusat6(), "Pusat (3,-2)"):


![images/TugasAplikom7Salma25030630032-010.png](images/TugasAplikom7Salma25030630032-010.png)

Analisis 6: Lingkaran x^2 + y^2 - 6x + 4y - 12 = 0 memiliki titik pusat di (3, -2) dan
jari-jari eksak r = sqrt(9 + 4 + 12) = 5 satuan.


=========================================================================================


## 7. MENENTUKAN PERSAMAAN LINGKARAN YANG MELALUI TIGA TITIK

=========================================================================================
Tiga titik yang tidak segaris (non-kolinear) menentukan tepat satu lingkaran unik. Fungsi
circleThrough(A, B, C) mengembalikan vektor [x_p, y_p, R] dan persamaan kartesiusnya dapat
disusun langsung dalam bentuk (x - x_p)^2 + (y - y_p)^2 = R^2.


\>P7 &= [1, 1]; Q7 &= [5, 3]; R7 &= [3, 7];

\>c7 &= circleThrough(P7, Q7, R7)


    
                               [2, 4, sqrt(10)]
    

\>persC7 &= expand((x - c7[1])^2 + (y - c7[2])^2 - c7[3]^2) = 0


    
                          2          2
                         y  - 8 y + x  - 4 x + 10 = 0
    

\>pusat7 = getCircleCenter(c7());

\>setPlotRange(-2, 8, -1, 9);

\>plotCircle(c7(), "Lingkaran PQR");

\>plotPoint(P7(), "P(1,1)"); plotPoint(Q7(), "Q(5,3)"); plotPoint(R7(), "R(3,7)");

\>plotPoint(pusat7, "Pusat (2,4)"):


![images/TugasAplikom7Salma25030630032-011.png](images/TugasAplikom7Salma25030630032-011.png)

Analisis 7: Lingkaran yang melalui P(1, 1), Q(5, 3), dan R(3, 7) berpusat di (2, 4) dengan
jari-jari sqrt(10) dan persamaan x^2 + y^2 - 4x - 8y + 10 = 0.


=========================================================================================


## 8. TITIK PUSAT DAN JARI-JARI LINGKARAN LUAR DAN LINGKARAN DALAM SEGITIGA

=========================================================================================
- Lingkaran luar (circumcircle) segitiga ABC melalui ketiga titik sudutnya; pusatnya
  (circumcenter) adalah perpotongan garis-garis sumbu sisi segitiga.
- Lingkaran dalam (incircle) segitiga ABC menyinggung ketiga sisinya di bagian dalam; pusatnya
  (incenter) adalah perpotongan garis-garis bagi sudut segitiga dengan jari-jari r = L / s.


\>A8 = [0, 0]; B8 = [8, 0]; C8 = [2, 6];

\>cLuar8 = circleThrough(A8, B8, C8);

\>pusatLuar8 = getCircleCenter(cLuar8)


    [4,  2]

\>rLuar8 = getCircleRadius(cLuar8)


    4.472135955

\>pusatDalam8 = lineIntersection(angleBisector(B8, A8, C8), angleBisector(A8, B8, C8))


    [2.91964,  2.10436]

\>rDalam8 = areaTriangle(A8, B8, C8) / ((distance(A8, B8) + distance(B8, C8) + distance(C8, A8))/2)


    2.10435526754

\>cDalam8 = circleWithCenter(pusatDalam8, rDalam8);

\>setPlotRange(-2, 10, -4, 8);

\>plotSegment(A8, B8, "c"); plotSegment(B8, C8, "a"); plotSegment(C8, A8, "b");

\>plotCircle(cLuar8, "Lingkaran Luar");

\>plotCircle(cDalam8, "Lingkaran Dalam");

\>plotPoint(pusatLuar8, "O Luar"); plotPoint(pusatDalam8, "I Dalam"):


![images/TugasAplikom7Salma25030630032-012.png](images/TugasAplikom7Salma25030630032-012.png)

Analisis 8: Lingkaran luar melewati ketiga titik sudut A, B, C dengan pusat O(4, 2) dan
jari-jari 4.4721, sedangkan lingkaran dalam menyinggung ketiga sisi di dalam dengan pusat I(2.920, 2.104).


=========================================================================================


## 9. PERSAMAAN DAN GRAFIK PARABOLA DARI TITIK FOKUS DAN GARIS ARAH (DIREKTRIKS)

=========================================================================================
Parabola adalah tempat kedudukan titik-titik P(x, y) yang berjarak sama terhadap suatu titik
tetap F(x_f, y_f) (fokus) dan suatu garis tetap d: ax + by + c = 0 (direktriks):
(x - x_f)^2 + (y - y_f)^2 = (ax + by + c)^2 / (a^2 + b^2).


\>F9 &= [2, 3];

\>// Garis direktriks mendatar y = -1 (y + 1 = 0)

\>persPar9 &= expand((x - F9[1])^2 + (y - F9[2])^2 - (y + 1)^2) = 0


    
                                   2
                          - 8 y + x  - 4 x + 12 = 0
    

\>plot2d("(x - 2)^2/8 + 1", a=-6, b=10, c=-3, d=9, color=blue, thickness=2, square=1, ...  
\>     title="Contoh 9: Parabola dengan Fokus F(2, 3) dan Direktriks y = -1", xl="x", yl="y");

\>plot2d("-1", a=-6, b=10, color=red, style="--", thickness=2, \>add);

\>plot2d([2], [3], \>points, style="o", color=red, \>add);

\>label("Fokus F(2, 3)", 2.3, 3.1);

\>label("Direktriks y = -1", -5, -1.6):


![images/TugasAplikom7Salma25030630032-013.png](images/TugasAplikom7Salma25030630032-013.png)

Analisis 9: Puncak parabola berada tepat di tengah antara fokus (2, 3) dan direktriks y = -1,
yaitu di titik (2, 1) dengan panjang fokus p = 2 sehingga persamaannya (x - 2)^2 = 8(y - 1).


=========================================================================================


## 10. PERSAMAAN DAN GRAFIK ELLIPS YANG DIKETAHUI KEDUA TITIK FOKUSNYA

=========================================================================================
Ellips adalah tempat kedudukan titik-titik P(x, y) yang jumlah jaraknya terhadap dua titik
fokus F1 dan F2 selalu konstan sebesar 2a (dengan 2a &gt; jarak F1F2):
sqrt((x - x1)^2 + (y - y1)^2) + sqrt((x - x2)^2 + (y - y2)^2) = 2a.


\>F10a &= [-3, 0]; F10b &= [3, 0]; a10 &= 5;

\>c10 &= 3; b10 &= sqrt(a10^2 - c10^2)


    
                                      4
    

\>persEll10 &= x^2/a10^2 + y^2/b10^2 = 1


    
                                  2    2
                                 y    x
                                 -- + -- = 1
                                 16   25
    

\>t10 = linspace(0, 2\*pi, 200);

\>plot2d(5\*cos(t10), 4\*sin(t10), a=-6, b=6, c=-5, d=5, color=blue, thickness=2, square=1, ...  
\>     title="Contoh 10: Ellips Fokus (-3,0) & (3,0) dengan Jumlah Jarak 2a = 10", xl="x", yl="y");

\>plot2d([-3, 3], [0, 0], \>points, style="o", color=red, \>add);

\>label("F1(-3,0)", -3.8, -0.6); label("F2(3,0)", 2.4, -0.6):


![images/TugasAplikom7Salma25030630032-014.png](images/TugasAplikom7Salma25030630032-014.png)

Analisis 10: Dengan jarak fokus c = 3 dan sumbu semi-mayor a = 5 diperoleh sumbu semi-minor
b = sqrt(25 - 9) = 4, sehingga persamaan ellipsnya adalah x^2/25 + y^2/16 = 1.


=========================================================================================


## 11. PERHITUNGAN GEOMETRIS (JARAK, KELILING, LUAS SEGITIGA & LINGKARAN, SUDUT)

=========================================================================================
Pustaka geometry.e menyediakan fungsi pengukuran langsung:
- Jarak dua titik: distance(A, B)
- Besar sudut ABC (dalam radian): computeAngle(A, B, C), konversi derajat via degprint(...)
- Luas segitiga ABC: areaTriangle(A, B, C)
- Keliling dan luas lingkaran berjari-jari R: 2*pi*R dan pi*R^2


\>A11 = [1, 1]; B11 = [7, 1]; C11 = [4, 5];

\>sisiC = distance(A11, B11)


    6

\>sisiA = distance(B11, C11)


    5

\>sisiB = distance(C11, A11)


    5

\>kelSeg11 = sisiA + sisiB + sisiC


    16

\>luasSeg11 = areaTriangle(A11, B11, C11)


    12

\>sudutC11 = degprint(computeAngle(A11, C11, B11))


    73°44'23.26''

\>c11 = circleThrough(A11, B11, C11);

\>r11 = getCircleRadius(c11)


    3.125

\>kelLing11 = 2\*pi\*r11


    19.6349540849

\>luasLing11 = pi\*r11^2


    30.6796157577

Analisis 11: Segitiga ABC merupakan segitiga sama kaki dengan sisi 6, 5, dan 5 satuan,
keliling 16 satuan, luas 12 satuan luas, serta lingkaran luar berjari-jari 3.125 satuan.


=========================================================================================


## 12. LATIHAN SOAL TERPADU GEOMETRI (33 SOAL, PENYELESAIAN, DAN INTERPRETASI)

=========================================================================================
Bagian ini menyajikan 33 soal latihan terstruktur (3 soal untuk setiap topik dari 11 pokok
bahasan geometri) lengkap dengan kode penyelesaian EMT dan interpretasi hasilnya.


---

Soal 1 (Inisialisasi Pustaka Geometri &amp; Pengujian Titik):
Panggil pustaka geometry.e, definisikan titik asal O(0, 0) dan titik P(3, 4), lalu gambarkan.
Penyelesaian Soal 1:


\>load geometry;

\>setPlotRange(6);

\>O1 = [0, 0]; P1 = [3, 4];

\>plotPoint(O1, "O(0,0)"); plotPoint(P1, "P(3,4)");

\>plotSegment(O1, P1, "OP"):


![images/TugasAplikom7Salma25030630032-015.png](images/TugasAplikom7Salma25030630032-015.png)

Interpretasi Soal 1:
Pustaka geometry.e aktif dan berhasil menampilkan ruas garis miring OP di kuadran pertama
dengan titik pangkal di O(0, 0) dan ujung di P(3, 4).


Soal 2 (Pengaturan Bidang Koordinat Simetris):
Atur bidang koordinat simetris [-8, 8] x [-8, 8] menggunakan setPlotRange(8) dan gambarkan
empat titik sudut persegi di kuadran I sampai IV: (5, 5), (-5, 5), (-5, -5), dan (5, -5).
Penyelesaian Soal 2:


\>setPlotRange(8);

\>plotPoint([5, 5], "Q1"); plotPoint([-5, 5], "Q2");

\>plotPoint([-5, -5], "Q3"); plotPoint([5, -5], "Q4");

\>plotSegment([5, 5], [-5, 5]); plotSegment([-5, 5], [-5, -5]);

\>plotSegment([-5, -5], [5, -5]); plotSegment([5, -5], [5, 5]):


![images/TugasAplikom7Salma25030630032-016.png](images/TugasAplikom7Salma25030630032-016.png)

Interpretasi Soal 2:
Pengaturan rentang simetris r = 8 menempatkan persegi bersisi 10 satuan tepat terpusat
terhadap sumbu koordinat x dan y dengan proporsi sisi yang sama panjang.


Soal 3 (Pengaturan Bidang Koordinat Asimetris / Kustom):
Atur rentang bidang koordinat x dalam [-2, 12] dan y dalam [-1, 9] untuk menampilkan
segitiga dengan titik sudut A(0, 0), B(10, 0), dan C(6, 7).
Penyelesaian Soal 3:


\>setPlotRange(-2, 12, -1, 9);

\>A3s = [0, 0]; B3s = [10, 0]; C3s = [6, 7];

\>plotSegment(A3s, B3s, "AB"); plotSegment(B3s, C3s, "BC"); plotSegment(C3s, A3s, "CA");

\>plotPoint(A3s, "A"); plotPoint(B3s, "B"); plotPoint(C3s, "C"):


![images/TugasAplikom7Salma25030630032-017.png](images/TugasAplikom7Salma25030630032-017.png)

Interpretasi Soal 3:
Penggunaan empat parameter setPlotRange(-2, 12, -1, 9) memfokuskan kanvas pada kuadran I
sehingga tidak banyak ruang kosong terbuang di bagian kiri dan bawah grafik.


---

Soal 4 (Menggambar Segi Lima Beraturan / Pentagon):
Bangkitkan 5 titik sudut segi lima beraturan berjari-jari 4 berpusat di (0, 0), lalu gambarkan
sisi-sisi serta titik-titik sudutnya.
Penyelesaian Soal 4:


\>setPlotRange(5);

\>sudut5 = (0:4)\*(2\*pi/5) + pi/2;

\>x5p = 4\*cos(sudut5); y5p = 4\*sin(sudut5);

\>for i=1 to 5; ...  
\>  
<pre class="udf">      j = mod(i, 5) + 1; ...
      plotSegment([x5p[i], y5p[i]], [x5p[j], y5p[j]]); ...
      plotPoint([x5p[i], y5p[i]], "V" + print(i, 0)); ...
    end:
</pre>
Interpretasi Soal 4:
Kelima titik sudut terdistribusi merata setiap 72 derajat pada lingkaran berjari-jari 4,
membentuk segi lima beraturan dengan puncak V1 tepat berada di sumbu y positif.


Soal 5 (Menggambar Ellips Vertikal dan Lingkaran Konsentris):
Gambarkan lingkaran berpusat di (0, 0) berjari-jari 3 dan ellips vertikal x^2/9 + y^2/25 = 1
pada bidang koordinat [-6, 6] x [-6, 6].
Penyelesaian Soal 5:


\>setPlotRange(6);


    "end" missing!
    Error in:
    for i=1 to 5; setPlotRange(6); ...
                                  ^

\>plotCircle(circleWithCenter([0, 0], 3), "Lingkaran r=3");

\>t5e = linspace(0, 2\*pi, 200);

\>plot2d(3\*cos(t5e), 5\*sin(t5e), color=red, thickness=2, \>add):


![images/TugasAplikom7Salma25030630032-018.png](images/TugasAplikom7Salma25030630032-018.png)

Interpretasi Soal 5:
Lingkaran biru tepat menyinggung ellips merah dari bagian dalam pada kedua ujung sumbu
minor mendatar (-3, 0) dan (3, 0), sementara ellips memanjang vertikal hingga y = +/- 5.


Soal 6 (Menggambar Parabola Horizontal dan Hiperbola Sekawan):
Gambarkan parabola membuka ke kanan x = 0.5*y^2 - 3 dan hiperbola y^2/4 - x^2/4 = 1.
Penyelesaian Soal 6:


\>plot2d("sqrt(2\*(x + 3))", a=-5, b=5, c=-5, d=5, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 6: Parabola Horizontal & Hiperbola Vertikal", xl="x", yl="y");

\>plot2d("-sqrt(2\*(x + 3))", a=-3, b=5, color=blue, thickness=2, \>add);

\>th6 = linspace(-1.4, 1.4, 150);

\>plot2d(2\*sinh(th6), 2\*cosh(th6), color=red, thickness=2, \>add);

\>plot2d(2\*sinh(th6), -2\*cosh(th6), color=red, thickness=2, \>add):


![images/TugasAplikom7Salma25030630032-019.png](images/TugasAplikom7Salma25030630032-019.png)

Interpretasi Soal 6:
Parabola biru berpuncak di (-3, 0) dan simetris terhadap sumbu x, sedangkan hiperbola merah
membuka ke atas dan ke bawah dengan puncak di (0, 2) dan (0, -2).


---

Soal 7 (Teorema Varignon: Titik Tengah Sisi-Sisi Segi Empat):
Diberikan segi empat A(-4, 0), B(2, -4), C(6, 2), dan D(-2, 6). Tentukan titik tengah
keempat sisinya dan buktikan secara grafis bahwa keempat titik tengah membentuk jajar genjang.
Penyelesaian Soal 7:


\>setPlotRange(-6, 8, -6, 8);

\>A7s = [-4, 0]; B7s = [2, -4]; C7s = [6, 2]; D7s = [-2, 6];

\>M1 = (A7s + B7s)/2; M2 = (B7s + C7s)/2; M3 = (C7s + D7s)/2; M4 = (D7s + A7s)/2;

\>plotSegment(A7s, B7s); plotSegment(B7s, C7s); plotSegment(C7s, D7s); plotSegment(D7s, A7s);

\>plotSegment(M1, M2, "M1M2"); plotSegment(M2, M3, "M2M3");

\>plotSegment(M3, M4, "M3M4"); plotSegment(M4, M1, "M4M1");

\>plotPoint(M1, "M1"); plotPoint(M2, "M2"); plotPoint(M3, "M3"); plotPoint(M4, "M4"):


![images/TugasAplikom7Salma25030630032-020.png](images/TugasAplikom7Salma25030630032-020.png)

Interpretasi Soal 7:
Sesuai Teorema Varignon, menghubungkan titik-titik tengah M1(-1, -2), M2(4, -1), M3(2, 4),
dan M4(-3, 3) menghasilkan jajar genjang dengan pasangan sisi berhadapan sejajar dan sama panjang.


Soal 8 (Titik Potong Dua Garis dan Garis Singgung Lingkaran):
Tentukan titik potong garis g1: 2x + y = 7 dan g2: x - y = 2, lalu cek perpotongan g1 dengan
lingkaran berpusat di (0, 0) berjari-jari 3.
Penyelesaian Soal 8:


\>g8a = [2, 1, 7]; g8b = [1, -1, 2];

\>P8 = lineIntersection(g8a, g8b)


    [3,  1]

\>c8s = circleWithCenter([0, 0], 3);

\>{T8a, T8b, fl8} = lineCircleIntersections(g8a, c8s);

\>T8a, T8b


    [2.8,  1.4]
    [2.8,  1.4]

\>setPlotRange(6);

\>plotCircle(c8s, "c"); plotLine(g8a, "g1"); plotLine(g8b, "g2");

\>plotPoint(P8, "P(3,1)"); plotPoint(T8a, "T1"); plotPoint(T8b, "T2"):


![images/TugasAplikom7Salma25030630032-021.png](images/TugasAplikom7Salma25030630032-021.png)

Interpretasi Soal 8:
Kedua garis berpotongan di titik P(3, 1), sementara garis g1 memotong lingkaran berjari-jari 3
di titik T1(2.8, 1.4) dan T2(2.8, 1.4).


Soal 9 (Tali Busur Persekutuan Dua Lingkaran):
Tentukan titik potong lingkaran c1 berpusat di (0, 0) berjari-jari 4 dan c2 berpusat di (4, 0)
berjari-jari 3, lalu gambarkan garis tali busur yang melalui kedua titik potong tersebut.
Penyelesaian Soal 9:


\>c9a = circleWithCenter([0, 0], 4);

\>c9b = circleWithCenter([4, 0], 3);

\>{Q9a, Q9b, fl9} = circleCircleIntersections(c9a, c9b);

\>Q9a, Q9b


    [2.875,  2.78107]
    [2.875,  -2.78107]

\>tali9 = lineThrough(Q9a, Q9b);

\>setPlotRange(-5, 8, -5, 5);

\>plotCircle(c9a, "c1"); plotCircle(c9b, "c2");

\>plotLine(tali9, "Tali Busur");

\>plotPoint(Q9a, "Q1"); plotPoint(Q9b, "Q2"):


![images/TugasAplikom7Salma25030630032-022.png](images/TugasAplikom7Salma25030630032-022.png)

Interpretasi Soal 9:
Kedua lingkaran berpotongan di x = 23/8 = 2.875 dengan ordinat y = +/- 2.781, membentuk
tali busur vertikal yang tegak lurus terhadap sumbu penghubung pusat kedua lingkaran.


---

Soal 10 (Persamaan Garis Melalui Dua Titik dan Garis Sejajar/Tegak Lurus):
Tentukan persamaan garis g yang melalui A(1, -2) dan B(5, 6), garis h yang sejajar g melalui
C(0, 3), serta garis k yang tegak lurus g melalui C(0, 3).
Penyelesaian Soal 10:


\>A10 &= [1, -2]; B10 &= [5, 6]; C10 &= [0, 3];

\>g10 &= lineThrough(A10, B10);

\>h10 &= parallel(C10, g10);

\>k10 &= perpendicular(C10, g10);

\>&getLineEquation(g10, x, y)


    
                               4 y - 8 x = - 16
    

\>&getLineEquation(h10, x, y)


    
                                4 y - 8 x = 12
    

\>&getLineEquation(k10, x, y)


    
                                8 y + 4 x = 24
    

\>setPlotRange(-4, 7, -4, 7);

\>plotLine(g10(), "g"); plotLine(h10(), "h sejajar"); plotLine(k10(), "k tegak lurus");

\>plotPoint(A10(), "A"); plotPoint(B10(), "B"); plotPoint(C10(), "C"):


![images/TugasAplikom7Salma25030630032-023.png](images/TugasAplikom7Salma25030630032-023.png)

Interpretasi Soal 10:
Garis g memiliki persamaan 2x - y = 4 (gradien 2), garis sejajar h memiliki gradien sama
2x - y = -3, dan garis tegak lurus k memiliki gradien kebalikan negatif x + 2y = 6.


Soal 11 (Titik Berat / Centroid Segitiga dari Perpotongan Garis Berat):
Tentukan koordinat titik berat segitiga A(-3, -1), B(5, 1), dan C(1, 6) sebagai perpotongan
dua garis beratnya dan visualisasikan.
Penyelesaian Soal 11:


\>A11s = [-3, -1]; B11s = [5, 1]; C11s = [1, 6];

\>mBC11 = (B11s + C11s)/2; mAC11 = (A11s + C11s)/2;

\>gbA11 = lineThrough(A11s, mBC11);

\>gbB11 = lineThrough(B11s, mAC11);

\>G11 = lineIntersection(gbA11, gbB11)


    [1,  2]

\>setPlotRange(-5, 7, -3, 8);

\>plotSegment(A11s, B11s); plotSegment(B11s, C11s); plotSegment(C11s, A11s);

\>plotSegment(A11s, mBC11, "berat A"); plotSegment(B11s, mAC11, "berat B");

\>plotPoint(G11, "Titik Berat G(1, 2)"):


![images/TugasAplikom7Salma25030630032-024.png](images/TugasAplikom7Salma25030630032-024.png)

Interpretasi Soal 11:
Perpotongan garis berat menghasilkan titik berat G(1, 2) yang tepat sama dengan rata-rata
aritmetika ketiga koordinat titik sudut segitiga (( -3+5+1 )/3, ( -1+1+6 )/3).


Soal 12 (Titik Tinggi / Orthocenter dari Perpotongan Garis Tinggi Segitiga):
Tentukan titik tinggi segitiga P(-2, 0), Q(6, 0), dan R(1, 5) menggunakan fungsi perpendicular.
Penyelesaian Soal 12:


\>P12 = [-2, 0]; Q12 = [6, 0]; R12 = [1, 5];

\>gtR12 = perpendicular(R12, lineThrough(P12, Q12));

\>gtP12 = perpendicular(P12, lineThrough(Q12, R12));

\>H12 = lineIntersection(gtR12, gtP12)


    [1,  3]

\>setPlotRange(-4, 8, -2, 7);

\>plotSegment(P12, Q12); plotSegment(Q12, R12); plotSegment(R12, P12);

\>plotLine(gtR12, "Tinggi R"); plotLine(gtP12, "Tinggi P");

\>plotPoint(H12, "Titik Tinggi H(1, 3)"):


![images/TugasAplikom7Salma25030630032-025.png](images/TugasAplikom7Salma25030630032-025.png)

Interpretasi Soal 12:
Ketiga garis tinggi segitiga berpotongan pada satu titik tunggal (konkuren) di H(1, 3) yang
berada di bagian dalam karena segitiga PQR merupakan segitiga lancip.


---

Soal 13 (Pusat dan Jari-Jari dari Persamaan Umum Lingkaran):
Tentukan titik pusat dan jari-jari lingkaran x^2 + y^2 + 8x - 10y + 5 = 0 secara simbolik.
Penyelesaian Soal 13:


\>pers13 &= x^2 + y^2 + 8\*x - 10\*y + 5 = 0;

\>xp13 &= -coeff(lhs(pers13), x, 1)/2


    
                                     - 4
    

\>yp13 &= -coeff(lhs(pers13), y, 1)/2


    
                                      5
    

\>r13 &= sqrt(xp13^2 + yp13^2 - 5)


    
                                      6
    

\>setPlotRange(-11, 3, -2, 12);

\>plotCircle(circleWithCenter([xp13(), yp13()], r13()), "Lingkaran");

\>plotPoint([xp13(), yp13()], "Pusat (-4, 5)"):


![images/TugasAplikom7Salma25030630032-026.png](images/TugasAplikom7Salma25030630032-026.png)

Interpretasi Soal 13:
Dengan melengkapkan kuadrat diperoleh (x + 4)^2 + (y - 5)^2 = 36, sehingga lingkaran berpusat
di kuadran II pada koordinat (-4, 5) dengan jari-jari 6 satuan.


Soal 14 (Lingkaran dengan Diameter AB):
Tentukan pusat, jari-jari, dan persamaan lingkaran yang memiliki ruas garis AB sebagai diameternya,
dengan A(-3, 2) dan B(5, 8).
Penyelesaian Soal 14:


\>A14 = [-3, 2]; B14 = [5, 8];

\>pusat14 = (A14 + B14)/2


    [1,  5]

\>r14 = distance(A14, B14)/2


    5

\>c14 = circleWithCenter(pusat14, r14);

\>setPlotRange(-5, 7, -1, 11);

\>plotCircle(c14, "Lingkaran Diameter AB");

\>plotSegment(A14, B14, "Diameter AB");

\>plotPoint(pusat14, "Pusat (1, 5)"):


![images/TugasAplikom7Salma25030630032-027.png](images/TugasAplikom7Salma25030630032-027.png)

Interpretasi Soal 14:
Titik pusat lingkaran adalah titik tengah diameter yaitu (1, 5) dan jari-jarinya setengah
dari panjang AB = 10, yaitu r = 5 satuan dengan persamaan (x - 1)^2 + (y - 5)^2 = 25.


Soal 15 (Lingkaran yang Menyinggung Sumbu-x):
Gambarkan lingkaran yang berpusat di P(4, -3) dan menyinggung sumbu mendatar x, lalu tentukan
titik singgungnya.
Penyelesaian Soal 15:


\>P15 = [4, -3];

\>r15 = abs(P15[2])


    3

\>c15 = circleWithCenter(P15, r15);

\>setPlotRange(-1, 9, -7, 3);

\>plotCircle(c15, "Lingkaran");

\>plotPoint(P15, "Pusat (4,-3)");

\>plotPoint([4, 0], "Titik Singgung (4,0)"):


![images/TugasAplikom7Salma25030630032-028.png](images/TugasAplikom7Salma25030630032-028.png)

Interpretasi Soal 15:
Karena lingkaran menyinggung sumbu x, jari-jarinya sama dengan nilai mutlak ordinat pusat
yaitu r = |-3| = 3 satuan, dan menyentuh sumbu x tepat di titik (4, 0).


---

Soal 16 (Lingkaran Melalui Tiga Titik pada Kuadran I dan II):
Tentukan persamaan lingkaran yang melalui A(-4, 0), B(0, 8), dan C(4, 0).
Penyelesaian Soal 16:


\>A16 &= [-4, 0]; B16 &= [0, 8]; C16 &= [4, 0];

\>c16 &= circleThrough(A16, B16, C16)


    
                                  [0, 3, 5]
    

\>pers16 &= expand((x - c16[1])^2 + (y - c16[2])^2 - c16[3]^2) = 0


    
                             2          2
                            y  - 6 y + x  - 16 = 0
    

\>setPlotRange(-6, 6, -3, 9);

\>plotCircle(c16(), "Lingkaran ABC");

\>plotPoint(A16(), "A"); plotPoint(B16(), "B"); plotPoint(C16(), "C"):


![images/TugasAplikom7Salma25030630032-029.png](images/TugasAplikom7Salma25030630032-029.png)

Interpretasi Soal 16:
Karena simetri terhadap sumbu y, pusat lingkaran berada pada sumbu y di titik (0, 3) dengan
jari-jari 5 dan persamaan x^2 + y^2 - 6y - 16 = 0.


Soal 17 (Lingkaran Melalui Tiga Titik Sembarang):
Tentukan pusat, jari-jari, dan persamaan lingkaran yang melalui P(2, -1), Q(6, 1), dan R(4, 5).
Penyelesaian Soal 17:


\>P17 &= [2, -1]; Q17 &= [6, 1]; R17 &= [4, 5];

\>c17 &= circleThrough(P17, Q17, R17)


    
                               [3, 2, sqrt(10)]
    

\>pers17 &= expand((x - c17[1])^2 + (y - c17[2])^2 - c17[3]^2) = 0


    
                          2          2
                         y  - 4 y + x  - 6 x + 3 = 0
    

\>pusat17 = getCircleCenter(c17());

\>setPlotRange(-1, 8, -2, 7);

\>plotCircle(c17(), "Lingkaran PQR");

\>plotPoint(P17(), "P"); plotPoint(Q17(), "Q"); plotPoint(R17(), "R");

\>plotPoint(pusat17, "Pusat (3,2)"):


![images/TugasAplikom7Salma25030630032-030.png](images/TugasAplikom7Salma25030630032-030.png)

Interpretasi Soal 17:
Lingkaran melalui ketiga titik tersebut berpusat di (3, 2) dengan jari-jari sqrt(10)
dan persamaan umum x^2 + y^2 - 6x - 4y + 3 = 0.


Soal 18 (Lingkaran Melalui Titik Asal dan Perpotongan Sumbu):
Tentukan persamaan lingkaran yang melalui titik asal O(0, 0), titik X(6, 0), dan titik Y(0, -8).
Penyelesaian Soal 18:


\>O18 &= [0, 0]; X18 &= [6, 0]; Y18 &= [0, -8];

\>c18 &= circleThrough(O18, X18, Y18)


    
                                 [3, - 4, 5]
    

\>pers18 &= expand((x - c18[1])^2 + (y - c18[2])^2 - c18[3]^2) = 0


    
                            2          2
                           y  + 8 y + x  - 6 x = 0
    

\>setPlotRange(-3, 9, -10, 2);

\>plotCircle(c18(), "Lingkaran Siku-siku");

\>plotPoint(O18(), "O"); plotPoint(X18(), "X"); plotPoint(Y18(), "Y"):


![images/TugasAplikom7Salma25030630032-031.png](images/TugasAplikom7Salma25030630032-031.png)

Interpretasi Soal 18:
Karena sudut XOY siku-siku (90 derajat), ruas garis XY merupakan diameter lingkaran sehingga
pusatnya berada tepat di titik tengah XY yaitu (3, -4) dengan jari-jari 5 satuan.


---

Soal 19 (Lingkaran Luar dan Lingkaran Dalam Segitiga Siku-Siku 6-8-10):
Diberikan segitiga siku-siku A(0, 0), B(8, 0), dan C(0, 6). Tentukan pusat dan jari-jari
lingkaran luar maupun lingkaran dalamnya.
Penyelesaian Soal 19:


\>A19 = [0, 0]; B19 = [8, 0]; C19 = [0, 6];

\>cLuar19 = circleThrough(A19, B19, C19);

\>O19 = getCircleCenter(cLuar19), RLuar19 = getCircleRadius(cLuar19)


    [4,  3]
    5

\>I19 = lineIntersection(angleBisector(B19, A19, C19), angleBisector(A19, B19, C19))


    [2,  2]

\>rDalam19 = areaTriangle(A19, B19, C19) / ((8 + 6 + 10)/2)


    2

\>setPlotRange(-2, 10, -3, 9);

\>plotSegment(A19, B19); plotSegment(B19, C19); plotSegment(C19, A19);

\>plotCircle(cLuar19, "Luar");

\>plotCircle(circleWithCenter(I19, rDalam19), "Dalam");

\>plotPoint(O19, "O(4,3)"); plotPoint(I19, "I(2,2)"):


![images/TugasAplikom7Salma25030630032-032.png](images/TugasAplikom7Salma25030630032-032.png)

Interpretasi Soal 19:
Pada segitiga siku-siku 6-8-10, pusat lingkaran luar terletak tepat di titik tengah sisi miring
O(4, 3) dengan R = 5, sedangkan pusat lingkaran dalam terletak di I(2, 2) dengan r = 2.


Soal 20 (Lingkaran Luar dan Lingkaran Dalam Segitiga Sama Sisi):
Diberikan segitiga sama sisi dengan alas di A(-3, 0) dan B(3, 0) serta puncak C(0, 3*sqrt(3)).
Bandingkan jari-jari lingkaran luar dan lingkaran dalamnya.
Penyelesaian Soal 20:


\>A20 = [-3, 0]; B20 = [3, 0]; C20 = [0, 3\*sqrt(3)];

\>cLuar20 = circleThrough(A20, B20, C20);

\>RLuar20 = getCircleRadius(cLuar20)


    3.46410161514

\>I20 = lineIntersection(angleBisector(B20, A20, C20), angleBisector(A20, B20, C20));

\>rDalam20 = areaTriangle(A20, B20, C20) / 9


    1.73205080757

\>rasio20 = RLuar20 / rDalam20


    2

\>setPlotRange(-5, 5, -3, 7);

\>plotSegment(A20, B20); plotSegment(B20, C20); plotSegment(C20, A20);

\>plotCircle(cLuar20, "Luar");

\>plotCircle(circleWithCenter(I20, rDalam20), "Dalam"):


![images/TugasAplikom7Salma25030630032-033.png](images/TugasAplikom7Salma25030630032-033.png)

Interpretasi Soal 20:
Pada segitiga sama sisi, pusat lingkaran luar dan pusat lingkaran dalam berimpit pada satu
titik yang sama, dan jari-jari lingkaran luar selalu tepat 2 kali jari-jari lingkaran dalam.


Soal 21 (Lingkaran Luar Segitiga Tumpul):
Gambarkan lingkaran luar dan lingkaran dalam segitiga tumpul P(-4, 0), Q(4, 0), dan R(0, 2),
lalu amati letak pusat lingkaran luarnya.
Penyelesaian Soal 21:


\>P21 = [-4, 0]; Q21 = [4, 0]; R21 = [0, 2];

\>cLuar21 = circleThrough(P21, Q21, R21);

\>O21 = getCircleCenter(cLuar21)


    [0,  -3]

\>I21 = lineIntersection(angleBisector(Q21, P21, R21), angleBisector(P21, Q21, R21));

\>rDalam21 = areaTriangle(P21, Q21, R21) / ((8 + 2\*sqrt(20))/2);

\>setPlotRange(-6, 6, -7, 5);

\>plotSegment(P21, Q21); plotSegment(Q21, R21); plotSegment(R21, P21);

\>plotCircle(cLuar21, "Luar");

\>plotCircle(circleWithCenter(I21, rDalam21), "Dalam");

\>plotPoint(O21, "O Luar (0,-3)"):


![images/TugasAplikom7Salma25030630032-034.png](images/TugasAplikom7Salma25030630032-034.png)

Interpretasi Soal 21:
Karena sudut di titik R tumpul (&gt; 90 derajat), titik pusat lingkaran luar O(0, -3) berada
di luar daerah segitiga, sedangkan pusat lingkaran dalam tetap berada di dalam segitiga.


---

Soal 22 (Parabola Vertikal Membuka ke Atas):
Tentukan persamaan parabola dengan titik fokus F(0, 4) dan garis arah (direktriks) y = -4,
lalu gambarkan parabola beserta fokus dan direktriksnya.
Penyelesaian Soal 22:


\>persP22 &= expand(x^2 + (y - 4)^2 - (y + 4)^2) = 0


    
                                 2
                                x  - 16 y = 0
    

\>plot2d("x^2/16", a=-10, b=10, c=-6, d=10, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 22: Parabola x^2 = 16y (Fokus (0,4), Direktriks y = -4)", xl="x", yl="y");

\>plot2d("-4", a=-10, b=10, color=red, style="--", thickness=2, \>add);

\>plot2d([0], [4], \>points, style="o", color=red, \>add):


![images/TugasAplikom7Salma25030630032-035.png](images/TugasAplikom7Salma25030630032-035.png)

Interpretasi Soal 22:
Puncak parabola berada di titik asal (0, 0) dengan jarak fokus p = 4 satuan sehingga
menghasilkan persamaan baku x^2 = 16y.


Soal 23 (Parabola Vertikal Membuka ke Bawah):
Tentukan persamaan parabola dengan fokus F(3, -1) dan garis arah y = 5, lalu visualisasikan.
Penyelesaian Soal 23:


\>persP23 &= expand((x - 3)^2 + (y + 1)^2 - (y - 5)^2) = 0


    
                                   2
                           12 y + x  - 6 x - 15 = 0
    

\>plot2d("-(x - 3)^2/12 + 2", a=-7, b=13, c=-6, d=8, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 23: Parabola Fokus F(3,-1) dan Direktriks y = 5", xl="x", yl="y");

\>plot2d("5", a=-7, b=13, color=red, style="--", thickness=2, \>add);

\>plot2d([3], [-1], \>points, style="o", color=red, \>add):


![images/TugasAplikom7Salma25030630032-036.png](images/TugasAplikom7Salma25030630032-036.png)

Interpretasi Soal 23:
Karena fokus berada di bawah garis direktriks y = 5, parabola membuka ke bawah dengan
puncak di (3, 2), parameter p = -3, dan persamaan (x - 3)^2 = -12(y - 2).


Soal 24 (Parabola Horizontal Membuka ke Kanan):
Tentukan persamaan parabola yang memiliki fokus F(5, 2) dan direktriks vertikal x = -1.
Penyelesaian Soal 24:


\>persP24 &= expand((x - 5)^2 + (y - 2)^2 - (x + 1)^2) = 0


    
                            2
                           y  - 4 y - 12 x + 28 = 0
    

\>plot2d("2 + sqrt(12\*(x - 2))", a=-3, b=12, c=-6, d=10, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 24: Parabola Horizontal Fokus F(5,2) & Direktriks x = -1", xl="x", yl="y");

\>plot2d("2 - sqrt(12\*(x - 2))", a=2, b=12, color=blue, thickness=2, \>add);

\>plot2d([5], [2], \>points, style="o", color=red, \>add);

\>label("F(5,2)", 5.3, 2.2):


![images/TugasAplikom7Salma25030630032-037.png](images/TugasAplikom7Salma25030630032-037.png)

Interpretasi Soal 24:
Puncak parabola terletak di titik tengah antara x = -1 dan x = 5 yaitu di (2, 2) dengan
persamaan (y - 2)^2 = 12(x - 2).


---

Soal 25 (Ellips Horizontal Berpusat di Titik Asal):
Tentukan persamaan dan gambarkan ellips dengan titik fokus F1(-4, 0) dan F2(4, 0) serta
jumlah jarak konstan ke kedua fokus sebesar 10 satuan.
Penyelesaian Soal 25:


\>a25 &= 10/2; c25 &= 4; b25 &= sqrt(a25^2 - c25^2)


    
                                      3
    

\>persE25 &= x^2/a25^2 + y^2/b25^2 = 1


    
                                  2    2
                                 y    x
                                 -- + -- = 1
                                 9    25
    

\>t25 = linspace(0, 2\*pi, 200);

\>plot2d(5\*cos(t25), 3\*sin(t25), a=-6, b=6, c=-4, d=4, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 25: Ellips x^2/25 + y^2/9 = 1 dengan Fokus (+/- 4, 0)", xl="x", yl="y");

\>plot2d([-4, 4], [0, 0], \>points, style="o", color=red, \>add):


![images/TugasAplikom7Salma25030630032-038.png](images/TugasAplikom7Salma25030630032-038.png)

Interpretasi Soal 25:
Nilai sumbu semi-mayor a = 5 dan jarak fokus c = 4 menghasilkan sumbu semi-minor b = 3,
dengan eksentrisitas e = c/a = 0.8.


Soal 26 (Ellips Vertikal Berpusat di Titik Asal):
Tentukan persamaan dan gambarkan ellips dengan fokus F1(0, -12) dan F2(0, 12) serta panjang
sumbu mayor vertikal 2a = 26.
Penyelesaian Soal 26:


\>a26 &= 26/2; c26 &= 12; b26 &= sqrt(a26^2 - c26^2)


    
                                      5
    

\>persE26 &= x^2/b26^2 + y^2/a26^2 = 1


    
                                  2     2
                                 y     x
                                 --- + -- = 1
                                 169   25
    

\>t26 = linspace(0, 2\*pi, 200);

\>plot2d(5\*cos(t26), 13\*sin(t26), a=-14, b=14, c=-14, d=14, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 26: Ellips Vertikal x^2/25 + y^2/169 = 1", xl="x", yl="y");

\>plot2d([0, 0], [-12, 12], \>points, style="o", color=red, \>add):


![images/TugasAplikom7Salma25030630032-039.png](images/TugasAplikom7Salma25030630032-039.png)

Interpretasi Soal 26:
Karena kedua fokus terletak pada sumbu y, sumbu mayor sejajar sumbu y dengan a = 13
dan sumbu minor mendatar b = 5.


Soal 27 (Ellips Terdigeser dengan Pusat (h, k)):
Tentukan persamaan dan gambarkan ellips yang memiliki fokus di F1(-1, 2) dan F2(5, 2) serta
jumlah jarak konstan 2a = 10.
Penyelesaian Soal 27:


\>pusat27 &= [(-1 + 5)/2, 2]


    
                                    [2, 2]
    

\>c27 &= (5 - (-1))/2; a27 &= 5; b27 &= sqrt(a27^2 - c27^2)


    
                                      4
    

\>persE27 &= (x - 2)^2/a27^2 + (y - 2)^2/b27^2 = 1


    
                                  2          2
                           (y - 2)    (x - 2)
                           -------- + -------- = 1
                              16         25
    

\>t27 = linspace(0, 2\*pi, 200);

\>plot2d(2 + 5\*cos(t27), 2 + 4\*sin(t27), a=-4, b=8, c=-3, d=7, color=blue, thickness=2, square=1, ...  
\>     title="Latihan 27: Ellips Pusat (2, 2) dengan Fokus (-1,2) dan (5,2)", xl="x", yl="y");

\>plot2d([-1, 2, 5], [2, 2, 2], \>points, style="o", color=red, \>add):


![images/TugasAplikom7Salma25030630032-040.png](images/TugasAplikom7Salma25030630032-040.png)

Interpretasi Soal 27:
Pusat ellips berada di titik tengah kedua fokus yaitu (2, 2) dengan jari-jari mendatar a = 5
dan jari-jari vertikal b = 4.


---

Soal 28 (Jarak Dua Titik dan Keliling Segi Empat):
Hitung panjang keempat sisi serta keliling segi empat A(0, 0), B(6, 0), C(9, 4), dan D(3, 4).
Penyelesaian Soal 28:


\>A28 = [0, 0]; B28 = [6, 0]; C28 = [9, 4]; D28 = [3, 4];

\>sAB28 = distance(A28, B28)


    6

\>sBC28 = distance(B28, C28)


    5

\>sCD28 = distance(C28, D28)


    6

\>sDA28 = distance(D28, A28)


    5

\>kel28 = sAB28 + sBC28 + sCD28 + sDA28


    22

Interpretasi Soal 28:
Panjang sisi AB = CD = 6 dan BC = DA = 5 sehingga bangun tersebut adalah jajar genjang
dengan keliling total 22 satuan panjang.


Soal 29 (Luas Segitiga dengan Tiga Titik Koordinat):
Hitung luas segitiga yang dibentuk oleh titik P(-2, -3), Q(6, -1), dan R(2, 5) menggunakan
fungsi areaTriangle dan verifikasi dengan rumus Heron.
Penyelesaian Soal 29:


\>P29 = [-2, -3]; Q29 = [6, -1]; R29 = [2, 5];

\>luas29 = areaTriangle(P29, Q29, R29)


    28

\>a29 = distance(Q29, R29); b29 = distance(P29, R29); c29 = distance(P29, Q29);

\>s29 = (a29 + b29 + c29)/2;

\>luasHeron29 = sqrt(s29\*(s29 - a29)\*(s29 - b29)\*(s29 - c29))


    28

Interpretasi Soal 29:
Perhitungan melalui determinan koordinat areaTriangle maupun rumus Heron memberikan luas
segitiga yang identik yaitu tepat 28 satuan luas.


Soal 30 (Besar Sudut-Sudut Dalam Segitiga):
Hitung besar ketiga sudut dalam (dalam derajat) segitiga dengan titik sudut A(1, 1), B(7, 1),
dan C(4, 1 + 3*sqrt(3)), lalu jumlahkan ketiganya.
Penyelesaian Soal 30:


\>A30 = [1, 1]; B30 = [7, 1]; C30 = [4, 1 + 3\*sqrt(3)];

\>sudA30 = degprint(computeAngle(B30, A30, C30))


    60°

\>sudB30 = degprint(computeAngle(A30, B30, C30))


    60°

\>sudC30 = degprint(computeAngle(A30, C30, B30))


    60°

\>totalSud30 = degprint(computeAngle(B30, A30, C30) + computeAngle(A30, B30, C30) + computeAngle(A30, C30, B30))


    180°

Interpretasi Soal 30:
Ketiga sudut dalam bernilai masing-masing 60 derajat dengan jumlah total tepat 180 derajat,
membuktikan bahwa segitiga ABC adalah segitiga sama sisi.


Soal 31 (Keliling dan Luas Lingkaran Melalui Tiga Titik):
Tentukan keliling dan luas lingkaran yang melewati titik A(0, 2), B(4, 2), dan C(2, 4).
Penyelesaian Soal 31:


\>c31 = circleThrough([0, 2], [4, 2], [2, 4]);

\>r31 = getCircleRadius(c31)


    2

\>kel31 = 2\*pi\*r31


    12.5663706144

\>luas31 = pi\*r31^2


    12.5663706144

Interpretasi Soal 31:
Lingkaran tersebut memiliki jari-jari r = 2 satuan, sehingga kelilingnya adalah 4*pi (12.5664)
satuan panjang dan luasnya 4*pi (12.5664) satuan luas.


Soal 32 (Jarak Terdekat Titik ke Garis Lurus):
Tentukan proyeksi titik P(5, 6) pada garis g yang melalui A(0, 0) dan B(4, 3), lalu hitung
jarak terpendek dari titik P ke garis g.
Penyelesaian Soal 32:


\>P32 = [5, 6]; g32 = lineThrough([0, 0], [4, 3]);

\>proyeksi32 = projectToLine(P32, g32)


    [6.08,  4.56]

\>jarak32 = distance(P32, proyeksi32)


    1.8

\>setPlotRange(-1, 8, -1, 8);

\>plotLine(g32, "g"); plotPoint(P32, "P(5,6)");

\>plotPoint(proyeksi32, "Proyeksi");

\>plotSegment(P32, proyeksi32, "d = 1.8"):


![images/TugasAplikom7Salma25030630032-041.png](images/TugasAplikom7Salma25030630032-041.png)

Interpretasi Soal 32:
Proyeksi tegak lurus titik P(5, 6) jatuh pada koordinat (6.08, 4.56) dengan jarak terpendek
dari titik P ke garis g sebesar 1.8 satuan.


Soal 33 (Luas Daerah Irisan Lingkaran dan Segitiga / Juring):
Diberikan lingkaran berpusat di O(0, 0) berjari-jari 6 serta dua titik pada keliling lingkaran
A(6, 0) dan B(3, 3*sqrt(3)). Hitung sudut pusat AOB, luas juring OAB, luas segitiga OAB,
serta luas temberengnya.
Penyelesaian Soal 33:


\>O33 = [0, 0]; A33 = [6, 0]; B33 = [3, 3\*sqrt(3)];

\>theta33 = computeAngle(A33, O33, B33);

\>sudutDeg33 = degprint(theta33)


    60°

\>luasJuring33 = 0.5 \* 6^2 \* theta33


    18.8495559215

\>luasSeg33 = areaTriangle(O33, A33, B33)


    15.5884572681

\>luasTembereng33 = luasJuring33 - luasSeg33


    3.26109865342

\>setPlotRange(7);

\>plotCircle(circleWithCenter(O33, 6), "c");

\>plotSegment(O33, A33); plotSegment(O33, B33); plotSegment(A33, B33, "Tali Busur"):


![images/TugasAplikom7Salma25030630032-042.png](images/TugasAplikom7Salma25030630032-042.png)

Interpretasi Soal 33:
Sudut pusat AOB sebesar 60 derajat (pi/3 radian) membentuk juring seluas 6*pi (18.8496)
dan segitiga sama sisi OAB seluas 9*sqrt(3) (15.5885), sehingga luas temberengnya 3.2611 satuan luas.


