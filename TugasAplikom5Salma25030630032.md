# PENGGAMBARAN GRAFIK 3D DENGAN EULER MATH TOOLBOX (EMT)


NIM  : 25030630032 


Penggambaran grafik tiga dimensi (3D) pada Euler Math Toolbox (EMT)
digunakan untuk memvisualisasikan permukaan fungsi dua variabel z =
f(x, y), kurva ruang parametrik, permukaan implisit F(x, y, z) = 0,
awan titik di ruang, hingga benda putar. Melalui proyeksi perspektif
3D, karakteristik permukaan seperti titik puncak, titik pelana (saddle
point), kurva ketinggian (kontur), simetri spasial, serta orientasi
sudut pandang dapat diamati secara komprehensif.


## 1. Menggambar Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi

Langsung Fungsi dua variabel z = f(x, y) dapat langsung digambar
menggunakan perintah plot3d("ekspresi", a, b, c, d) atau
plot3d("ekspresi", r=...) untuk domain simetris [-r, r] x [-r, r].
Ekspresi dituliskan langsung di dalam tanda kutip ganda tanpa
pendefinisian fungsi sebelumnya.


Contoh 1.1: Menggambar permukaan paraboloida eliptik z = x^2 + y^2
pada domain r = 2.


\>plot3d("x^2 + y^2", r=2, title="Paraboloida Eliptik z = x^2 + y^2"):


![images/TugasAplikom5Salma25030630032-001.png](images/TugasAplikom5Salma25030630032-001.png)

Analisis 1.1: Permukaan berbentuk mangkuk melengkung ke atas dengan titik minimum global di
titik asal (0, 0, 0) dan simetris memutar terhadap sumbu z.


Contoh 1.2: Menggambar permukaan pelana (hyperbolic paraboloid) z = x^2 - y^2 pada r = 2.


\>plot3d("x^2 - y^2", r=2, title="Permukaan Pelana z = x^2 - y^2"):


![images/TugasAplikom5Salma25030630032-002.png](images/TugasAplikom5Salma25030630032-002.png)

Analisis 1.2: Permukaan melengkung ke atas sepanjang arah sumbu x dan melengkung ke bawah
sepanjang arah sumbu y, membentuk titik pelana (saddle point) di (0, 0, 0).


Contoh 1.3: Menggambar permukaan gelombang puncak Gaussian z = 3*exp(-(x^2 + y^2)/2) pada r = 3.


\>plot3d("3\*exp(-(x^2 + y^2)/2)", r=3, title="Permukaan Puncak Gaussian"):


![images/TugasAplikom5Salma25030630032-003.png](images/TugasAplikom5Salma25030630032-003.png)

Analisis 1.3: Permukaan membentuk bukit simetris dengan puncak maksimum z = 3 di (0, 0) dan
melandai secara eksponensial mendekati bidang datar z = 0 ke segala arah.


## 2. Menggambar Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi

Rumus fungsi dua variabel dalam x dan y dapat disimpan ke dalam variabel string menggunakan
operator ":=", lalu variabel tersebut dipanggil ke dalam plot3d untuk berbagai pengaturan
rentang domain maupun sudut pandang.


Contoh 2.1: Menyimpan ekspresi gelombang sinusoidal perkalian ke variabel fxy1 dan menggambarnya.


\>fxy1 := "sin(x)\*cos(y)";

\>plot3d(fxy1, a=-pi, b=pi, c=-pi, d=pi, title="Permukaan z = sin(x)\*cos(y)"):


![images/TugasAplikom5Salma25030630032-004.png](images/TugasAplikom5Salma25030630032-004.png)

Analisis 2.1: Permukaan menampilkan pola bukit dan lembah bergelombang secara periodik yang
teratur pada interval [-pi, pi] x [-pi, pi] dengan nilai z berada pada rentang [-1, 1].


Contoh 2.2: Menyimpan ekspresi fungsi gelombang melingkar (sinc 2D) ke variabel fxy2.


\>fxy2 := "sin(sqrt(x^2 + y^2 + 0.01))/sqrt(x^2 + y^2 + 0.01)";

\>plot3d(fxy2, r=8, n=60, title="Gelombang Riak Melingkar (Sinc 2D)"):


![images/TugasAplikom5Salma25030630032-005.png](images/TugasAplikom5Salma25030630032-005.png)

Analisis 2.2: Penambahan konstanta kecil 0.01 mencegah pembagian dengan nol di pusat koordinat,
menghasilkan puncak utama di (0, 0, 1) yang dikelilingi cincin gelombang konsentris yang meredam.


Contoh 2.3: Menyimpan ekspresi fungsi rasional dua variabel ke variabel fxy3.


\>fxy3 := "(x\*y)/(x^2 + y^2 + 1)";

\>plot3d(fxy3, r=3, title="Permukaan Rasional z = xy/(x^2 + y^2 + 1)"):


![images/TugasAplikom5Salma25030630032-006.png](images/TugasAplikom5Salma25030630032-006.png)

Analisis 2.3: Permukaan bernilai positif pada kuadran I dan III (saat x dan y bertanda sama)
serta bernilai negatif pada kuadran II dan IV, dengan nilai z mendekati 0 di kejauhan.


## 3. Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan sebagai Fungsi Numerik

Fungsi numerik dua variabel didefinisikan menggunakan "function nama(x, y) := ..." atau blok
"function ... endfunction", lalu nama fungsinya dipanggil di dalam tanda kutip pada plot3d.


Contoh 3.1: Definisi fungsi numerik sebaris fnum3(x, y) = x^3 - 3*x*y^2 (Monkey Saddle).


\>function fnum3(x, y) := x^3 - 3\*x\*y^2

\>plot3d("fnum3", r=1.5, title="Permukaan Monkey Saddle: z = x^3 - 3xy^2"):


![images/TugasAplikom5Salma25030630032-007.png](images/TugasAplikom5Salma25030630032-007.png)

Analisis 3.1: Permukaan memiliki tiga lembah penurunan dan tiga punggung kenaikan yang bertemu
di titik asal (0, 0, 0), sehingga menyerupai pelana dengan tiga lekukan.


Contoh 3.2: Definisi fungsi numerik multi-baris dengan struktur percabangan pada bidang xy.


\>function fpotong3(x, y) ...


      r2 = x^2 + y^2;
      if r2 <= 4 then return 4 - r2;
      else return 0;
      endif;
    endfunction
</pre>
\>plot3d("fpotong3", r=3.5, n=60, title="Kubah Paraboloida Terpotong"):


![images/TugasAplikom5Salma25030630032-008.png](images/TugasAplikom5Salma25030630032-008.png)

Analisis 3.2: Di dalam lingkaran berjari-jari 2 (x^2 + y^2 &lt;= 4) permukaan membentuk kubah
melengkung dengan puncak z = 4, sedangkan di luar lingkaran tersebut permukaan datar pada z = 0.


Contoh 3.3: Definisi fungsi numerik gelombang eksponensial teredam gnum3(x, y).


\>function gnum3(x, y) := exp(-0.2\*(x^2 + y^2))\*cos(2\*x)

\>plot3d("gnum3", r=4, n=60, title="Gelombang Teredam Dua Variabel"):


![images/TugasAplikom5Salma25030630032-009.png](images/TugasAplikom5Salma25030630032-009.png)

Analisis 3.3: Osilasi kosinus hanya terjadi sepanjang arah sumbu x, sementara amplitudonya
menyusut secara simetris ke segala arah menjauhi pusat koordinat (0, 0).


## 4. Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan sebagai Fungsi Simbolik

Fungsi simbolik dua variabel didefinisikan dengan operator "&amp;=" menggunakan Maxima, sehingga
dapat diturunkan secara parsial terhadap x maupun y sebelum divisualisasikan ke dalam plot3d.


Contoh 4.1: Mendefinisikan fungsi simbolik fsym3(x, y) = x^2*y - y^3 dan menggambarnya.


\>function fsym3(x, y) &= x^2\*y - y^3


    
                                   2      3
                                  x  y - y
    

\>plot3d("fsym3", r=2, title="Fungsi Simbolik f(x, y) = x^2\*y - y^3"):


![images/TugasAplikom5Salma25030630032-010.png](images/TugasAplikom5Salma25030630032-010.png)

Analisis 4.1: Fungsi simbolik terdefinisi secara eksak di Maxima dan langsung dipetakan oleh
mesin numerik plot3d membentuk permukaan kubik bergelombang di sekitar titik asal.


Contoh 4.2: Menghitung turunan parsial pertama terhadap x secara simbolik dan menggambarnya.


\>function dfx3(x, y) &= diff(fsym3(x, y), x)


    
                                    2 x y
    

\>plot3d("dfx3", r=2, title="Turunan Parsial Terhadap x: df/dx = 2xy"):


![images/TugasAplikom5Salma25030630032-011.png](images/TugasAplikom5Salma25030630032-011.png)

Analisis 4.2: Turunan parsial terhadap x menghasilkan permukaan hiperboloida z = 2*x*y yang
bernilai nol sepanjang garis sumbu x (y = 0) dan sumbu y (x = 0).


Contoh 4.3: Menghitung turunan parsial pertama terhadap y secara simbolik dan menggambarnya.


\>function dfy3(x, y) &= diff(fsym3(x, y), y)


    
                                   2      2
                                  x  - 3 y
    

\>plot3d("dfy3", r=2, title="Turunan Parsial Terhadap y: df/dy = x^2 - 3y^2"):


![images/TugasAplikom5Salma25030630032-012.png](images/TugasAplikom5Salma25030630032-012.png)

Analisis 4.3: Turunan parsial terhadap y menghasilkan permukaan pelana z = x^2 - 3*y^2 dengan
garis potong nol (z = 0) sepanjang dua garis diagonal x = +/- sqrt(3)*y.


## 5. Menggambar Data x, y, z pada Ruang Tiga Dimensi (3D)

Permukaan 3D dapat dibentuk langsung dari matriks data koordinat X, Y, dan Z menggunakan perintah
plot3d(X, Y, Z), di mana X dan Y biasanya dibangkitkan dari vektor baris dan vektor kolom.


Contoh 5.1: Membentuk grid data matriks (X, Y, Z) untuk permukaan kerucut terbalik.


\>x = linspace(-3, 3, 40);

\>y = linspace(-3, 3, 40)';

\>Z = sqrt(x^2 + y^2);

\>plot3d(x, y, Z, title="Permukaan Kerucut dari Data Matriks X, Y, Z"):


![images/TugasAplikom5Salma25030630032-013.png](images/TugasAplikom5Salma25030630032-013.png)

Analisis 5.1: Melalui operasi penyiaran matriks antara vektor baris x dan vektor kolom y,
terbentuk matriks jarak Z berukuran 40x40 yang menghasilkan permukaan kerucut tegak.


Contoh 5.2: Membentuk permukaan gelombang silindris Z = sin(x) + cos(y) dari data grid.


\>x = linspace(-pi, pi, 50);

\>y = linspace(-pi, pi, 50)';

\>Z2 = sin(x) + cos(y);

\>plot3d(x, y, Z2, title="Permukaan Data Grid Z = sin(x) + cos(y)"):


![images/TugasAplikom5Salma25030630032-014.png](images/TugasAplikom5Salma25030630032-014.png)

Analisis 5.2: Penjumlahan gelombang arah x dan arah y menghasilkan susunan puncak maksimum
bernilai 2 dan lembah minimum bernilai -2 secara berulang pada bidang koordinat.


Contoh 5.3: Menggambar permukaan dari matriks data acak yang diperhalus (simulasi topografi).


\>x = linspace(0, 10, 30);

\>y = linspace(0, 10, 30)';

\>Z3 = 2\*sin(0.6\*x)\*cos(0.6\*y) + 0.5\*sin(1.2\*x + y);

\>plot3d(x, y, Z3, \>spectral, title="Simulasi Topografi Medan dari Matriks Data"):


![images/TugasAplikom5Salma25030630032-015.png](images/TugasAplikom5Salma25030630032-015.png)

Analisis 5.3: Kombinasi beberapa frekuensi harmonik pada matriks Z3 menghasilkan kontur
perbukitan asimetris yang menyerupai permukaan topografi wilayah alami.


## 6. Membuat Gambar Grafik Tiga Dimensi (3D) yang Bersifat Interaktif dan Animasi Grafik 3D

EMT menyediakan parameter "&gt;user" agar pengguna dapat memutar sudut pandang grafik 3D dengan
tombol panah, memperbesar/memperkecil (+/-), serta membuat animasi rotasi melalui perulangan for.


Contoh 6.1: Menyiapkan grafik 3D interaktif (gunakan &gt;user saat eksplorasi langsung).


\>plot3d("x^2 - y^2", r=2, angle=35°, height=25°, ...  
\>     title="Grafik 3D Siap Interaktif (Tambahkan \>user untuk Rotasi Manual)"):


![images/TugasAplikom5Salma25030630032-016.png](images/TugasAplikom5Salma25030630032-016.png)

Catatan Interaktif 6.1: Untuk mengaktifkan kendali keyboard interaktif (panah kiri/kanan/atas/bawah
untuk memutar, +/- untuk zoom, Esc/Enter untuk selesai), jalankan baris berikut:


Contoh 6.2: Fungsi pembangkit frame animasi perubahan amplitudo gelombang 3D z = amp*sin(x)*cos(y).


\>function framegelombang3d(amp) := plot3d(linspace(-pi, pi, 40), linspace(-pi, pi, 40)', amp\*sin(linspace(-pi, pi, 40))\*cos(linspace(-pi, pi, 40)'), zlim=[-2.5, 2.5], \>spectral, title="Simulasi Gelombang 3D: Amplitudo = " + print(amp, 2))

\>framegelombang3d(1.8):


![images/TugasAplikom5Salma25030630032-017.png](images/TugasAplikom5Salma25030630032-017.png)

Catatan Animasi 6.2: Untuk menjalankan animasi 20 frame secara berurutan di layar EMT, hapus
tanda // pada blok loop berikut:


Contoh 6.3: Fungsi pembangkit frame animasi rotasi sudut pandang (angle) pada permukaan 3D.


\>function framerotasi3d(sudut) ...


      plot3d("exp(-(x^2 + y^2)/3)*cos(2*x)", r=3, angle=sudut, height=30°, ...
        >spectral, title="Rotasi Sudut Pandang: " + print(sudut, 0) + " derajat");
    endfunction
</pre>
\>framerotasi3d(60°):


![images/TugasAplikom5Salma25030630032-018.png](images/TugasAplikom5Salma25030630032-018.png)

Analisis 6.1-6.3: Pengaturan zlim yang tetap pada animasi menjaga skala sumbu vertikal tidak
berubah-ubah antar frame, sehingga gerakan gelombang maupun rotasi sudut tampak mulus.


## 7. Menggambar Fungsi Parametrik Tiga Dimensi (3D)

Fungsi parametrik 3D dapat berupa kurva ruang (1 parameter t: x(t), y(t), z(t)) maupun permukaan
parametrik (2 parameter u dan v: X(u, v), Y(u, v), Z(u, v)) yang digambar dengan plot3d(X, Y, Z).


Contoh 7.1: Menggambar kurva heliks (spiral 3D) dengan x = cos(t), y = sin(t), dan z = 0.2*t.


\>t = linspace(0, 8\*pi, 400);

\>plot3d(cos(t), sin(t), 0.2\*t, \>wire, color=blue, linewidth=2, ...  
\>     title="Kurva Parametrik Heliks 3D"):


![images/TugasAplikom5Salma25030630032-019.png](images/TugasAplikom5Salma25030630032-019.png)

Analisis 7.1: Parameter "&gt;wire" menampilkan lintasan kurva ruang 1D di dalam kubus 3D yang
melingkar naik sebanyak empat putaran penuh mengelilingi sumbu z.


Contoh 7.2: Menggambar permukaan parametrik Bola (Sphere) berjari-jari R = 2.


\>u = linspace(0, 2\*pi, 50);

\>v = linspace(-pi/2, pi/2, 40)';

\>Xb = 2\*cos(u)\*cos(v);

\>Yb = 2\*sin(u)\*cos(v);

\>Zb = 2\*sin(v);

\>plot3d(Xb, Yb, Zb, \>hue, title="Permukaan Parametrik Bola (R = 2)"):


![images/TugasAplikom5Salma25030630032-020.png](images/TugasAplikom5Salma25030630032-020.png)

Analisis 7.2: Variabel sudut azimut u dan sudut elevasi v membentuk matriks koordinat bola
tertutup sempurna berpusat di titik asal (0, 0, 0) dengan jari-jari 2 satuan.


Contoh 7.3: Menggambar permukaan parametrik Torus (Donat) dengan jari-jari mayor R=3, minor r=1.


\>u = linspace(0, 2\*pi, 50);

\>v = linspace(0, 2\*pi, 40)';

\>Xt = (3 + cos(v))\*cos(u);

\>Yt = (3 + cos(v))\*sin(u);

\>Zt = sin(v);

\>plot3d(Xt, Yt, Zt, \>spectral, title="Permukaan Parametrik Torus (Donat 3D)"):


![images/TugasAplikom5Salma25030630032-021.png](images/TugasAplikom5Salma25030630032-021.png)

Analisis 7.3: Lingkaran berjari-jari 1 diputar mengelilingi sumbu z pada jarak 3 satuan dari
pusat, menghasilkan permukaan torus berlubang di tengah dengan pewarnaan spektral.


## 8. Menggambar Fungsi Implisit Tiga Dimensi (3D)

Permukaan implisit berbentuk F(x, y, z) = 0 digambar di EMT menggunakan parameter "implicit=true"
(atau "&gt;implicit") pada perintah plot3d("F(x, y, z)", r=..., &gt;implicit).


Contoh 8.1: Menggambar permukaan bola implisit x^2 + y^2 + z^2 - 4 = 0 pada r = 2.5.


\>plot3d("x^2 + y^2 + z^2 - 4", r=2.5, n=30, \>implicit, color=lightblue, ...  
\>     title="Permukaan Implisit Bola: x^2 + y^2 + z^2 = 4"):


![images/TugasAplikom5Salma25030630032-022.png](images/TugasAplikom5Salma25030630032-022.png)

Analisis 8.1: EMT mencari himpunan titik (x, y, z) di dalam kubus [-2.5, 2.5]^3 yang memenuhi
persamaan x^2 + y^2 + z^2 = 4 dan membentuk permukaan bola berjari-jari 2.


Contoh 8.2: Menggambar permukaan Hiperboloida Berdaun Satu x^2 + y^2 - z^2 - 1 = 0.


\>plot3d("x^2 + y^2 - z^2 - 1", r=2.5, n=30, \>implicit, color=lightgreen, ...  
\>     title="Hiperboloida Berdaun Satu: x^2 + y^2 - z^2 = 1"):


![images/TugasAplikom5Salma25030630032-023.png](images/TugasAplikom5Salma25030630032-023.png)

Analisis 8.2: Permukaan menyempit membentuk leher lingkaran berjari-jari 1 pada bidang z = 0
dan melebar terbuka ke arah atas (z &gt; 0) maupun bawah (z &lt; 0).


Contoh 8.3: Menggambar permukaan implisit kompleks (Permukaan Chmutov / Bantal Kubik).


\>plot3d("x^4 + y^4 + z^4 - (x^2 + y^2 + z^2)", r=1.5, n=30, \>implicit, color=orange, ...  
\>     title="Permukaan Implisit Kuartik 3D"):


![images/TugasAplikom5Salma25030630032-024.png](images/TugasAplikom5Salma25030630032-024.png)

Analisis 8.3: Persamaan polinom berderajat empat dalam tiga variabel menghasilkan permukaan
simetris dengan delapan tonjolan sudut yang menyerupai bentuk bantal kubik.


## 9. Menggambar Titik pada Ruang Tiga Dimensi (3D)

Awan titik (point cloud) atau sekumpulan koordinat titik diskrit (x, y, z) di ruang 3D dapat
digambar menggunakan parameter "&gt;points" dan "style=..." pada perintah plot3d(vx, vy, vz, &gt;points).


Contoh 9.1: Menggambar 8 titik sudut kubus satuan di ruang 3D.


\>px = [0, 1, 1, 0, 0, 1, 1, 0];

\>py = [0, 0, 1, 1, 0, 0, 1, 1];

\>pz = [0, 0, 0, 0, 1, 1, 1, 1];

\>plot3d(px, py, pz, \>points, style="o", color=red, a=-0.5, b=1.5, c=-0.5, d=1.5, zlim=[-0.5, 1.5], ...  
\>     title="Titik-Titik Sudut Kubus Satuan di Ruang 3D"):


![images/TugasAplikom5Salma25030630032-025.png](images/TugasAplikom5Salma25030630032-025.png)

Analisis 9.1: Kedelapan titik koordinat ditampilkan sebagai lingkaran kecil berwarna merah
yang menempati posisi sudut alas bawah (z =


Soal 11 (Ekspresi Langsung Permukaan Gelombang Teredam):
Gambarkan grafik fungsi dua variabel z = 4*exp(-0.3*(x^2 + y^2))*cos(x)*cos(y) pada domain
r = 4 dengan jumlah subinterval n = 60 dan skema pewarnaan spektral.


Penyelesaian Soal 11:


\>plot3d("4\*exp(-0.3\*(x^2 + y^2))\*cos(x)\*cos(y)", r=4, n=60, \>spectral, ...  
\>     title="Latihan 11: Gelombang Teredam 4\*exp(-0.3\*(x^2+y^2))\*cos(x)\*cos(y)"):


![images/TugasAplikom5Salma25030630032-026.png](images/TugasAplikom5Salma25030630032-026.png)

Interpretasi Soal 11:
Permukaan membentuk puncak utama tertinggi z = 4 tepat di titik pusat (0, 0, 4) yang
dikelilingi oleh bukit dan lembah sekunder yang amplitudonya cepat meredam mendekati bidang
datar z = 0 seiring menjauhnya jarak dari pusat koordinat.


Soal 12 (Ekspresi Langsung Permukaan Rasional Puncak Ganda):
Gambarkan grafik fungsi z = (2*x^2 - y^2)*exp(-(x^2 + y^2)) pada domain r = 2.5 dengan
pewarnaan hue dan resolusi n = 60.


Penyelesaian Soal 12:


\>plot3d("(2\*x^2 - y^2)\*exp(-(x^2 + y^2))", r=2.5, n=60, \>hue, ...  
\>     title="Latihan 12: Permukaan Puncak Ganda (2x^2 - y^2)\*exp(-(x^2+y^2))"):


![images/TugasAplikom5Salma25030630032-027.png](images/TugasAplikom5Salma25030630032-027.png)

Interpretasi Soal 12:
Permukaan memiliki dua puncak bukit simetris di sepanjang sumbu x positif dan negatif, serta
dua lembah cekungan simetris di sepanjang sumbu y, sementara tepat di titik asal (0, 0, 0)
terbentuk titik pelana datar.


Soal 13 (Variabel Ekspresi Permukaan Logaritmik):
Simpan rumus z = ln(x^2 + y^2 + 0.5) ke dalam variabel flog3d, lalu gambarkan pada domain
r = 3 dengan warna permukaan biru muda (lightblue).


Penyelesaian Soal 13:


\>flog3d := "ln(x^2 + y^2 + 0.5)";

\>plot3d(flog3d, r=3, n=50, color=lightblue, ...  
\>     title="Latihan 13: Permukaan Logaritmik z = ln(x^2 + y^2 + 0.5)"):


![images/TugasAplikom5Salma25030630032-028.png](images/TugasAplikom5Salma25030630032-028.png)

Interpretasi Soal 13:
Permukaan membentuk corong cekung simetris memutar terhadap sumbu z dengan titik minimum
global di pusat (0, 0, ln(0.5)) atau sekitar z = -0.69 dan melebar landai ke atas.


Soal 14 (Variabel Ekspresi Gelombang Diagonal):
Simpan rumus z = sin(x + y) + cos(x - y) ke dalam variabel fdiag3d, lalu gambarkan pada
domain [-pi, pi] x [-pi, pi] menggunakan skema spektral.


Penyelesaian Soal 14:


\>fdiag3d := "sin(x + y) + cos(x - y)";

\>plot3d(fdiag3d, a=-pi, b=pi, c=-pi, d=pi, n=60, \>spectral, ...  
\>     title="Latihan 14: Gelombang Diagonal z = sin(x+y) + cos(x-y)"):


![images/TugasAplikom5Salma25030630032-029.png](images/TugasAplikom5Salma25030630032-029.png)

Interpretasi Soal 14:
Kombinasi fungsi sinus pada arah diagonal x + y dan kosinus pada arah x - y menghasilkan
susunan puncak maksimum bernilai 2 dan lembah minimum -2 yang berbaris secara diagonal.


Soal 15 (Fungsi Numerik Piramida Segi Empat):
Definisikan fungsi numerik fpiramida(x, y) = max(0, 3 - abs(x) - abs(y)) dan gambarkan
permukaannya pada domain r = 3.5 dengan resolusi n = 70.


Penyelesaian Soal 15:


\>function fpiramida(x, y) := max(0, 3 - abs(x) - abs(y))

\>plot3d("fpiramida", r=3.5, n=70, \>hue, ...  
\>     title="Latihan 15: Permukaan Limas Segi Empat (Piramida)"):


![images/TugasAplikom5Salma25030630032-030.png](images/TugasAplikom5Salma25030630032-030.png)

Interpretasi Soal 15:
Fungsi nilai mutlak 3 - |x| - |y| membentuk bidang-bidang miring linier yang bertemu pada
puncak lancip (0, 0, 3) dan berpotongan dengan bidang datar z = 0 membentuk alas belah ketupat.


Soal 16 (Fungsi Numerik Tangga Bertingkat 2D):
Definisikan fungsi numerik ftangga3d(x, y) = floor(x) + floor(y) dan gambarkan grafiknya
pada domain [0, 4] x [0, 4] dengan resolusi n = 80.


Penyelesaian Soal 16:


\>function ftangga3d(x, y) := floor(x) + floor(y)

\>plot3d("ftangga3d", a=0, b=4, c=0, d=4, n=80, \>spectral, ...  
\>     title="Latihan 16: Permukaan Tangga Diskrit z = floor(x) + floor(y)"):


![images/TugasAplikom5Salma25030630032-031.png](images/TugasAplikom5Salma25030630032-031.png)

Interpretasi Soal 16:
Fungsi pembulatan ke bawah (floor) menghasilkan undakan blok-blok datar bertingkat naik dari
ketinggian z = 0 di sudut kiri bawah menuju ketinggian maksimum z = 6 di sudut kanan atas.


Soal 17 (Fungsi Simbolik &amp; Turunan Parsial Campuran):
Definisikan fungsi simbolik fcampur(x, y) = x^2*y^2 - 2*x*y, hitung turunan parsial
campurannya d^2f/(dx dy) secara simbolik, lalu gambarkan hasilnya pada r = 2.


Penyelesaian Soal 17:


\>function fcampur(x, y) &= x^2\*y^2 - 2\*x\*y;

\>function d2fcampur(x, y) &= diff(diff(fcampur(x, y), x), y);

\>plot3d("d2fcampur", r=2, \>spectral, ...  
\>     title="Latihan 17: Turunan Parsial Campuran d2f/(dxdy) = 4xy - 2"):


![images/TugasAplikom5Salma25030630032-032.png](images/TugasAplikom5Salma25030630032-032.png)

Interpretasi Soal 17:
Turunan parsial campuran menghasilkan permukaan pelana hiperbolik z = 4*x*y - 2 yang tergeser
ke bawah sebesar 2 satuan, sehingga di titik asal (0, 0) permukaannya berada pada ketinggian -2.


Soal 18 (Fungsi Simbolik Gradien Kuadrat):
Definisikan fungsi simbolik fbukit(x, y) = x^2 + 2*y^2, hitung jumlah kuadrat turunan parsialnya
(df/dx)^2 + (df/dy)^2 secara simbolik, dan gambarkan pada domain r = 2.


Penyelesaian Soal 18:


\>function fbukit(x, y) &= x^2 + 2\*y^2;

\>function gradkuadrat(x, y) &= diff(fbukit(x, y), x)^2 + diff(fbukit(x, y), y)^2;

\>plot3d("gradkuadrat", r=2, color=orange, ...  
\>     title="Latihan 18: Permukaan Norm Kuadrat Gradien 4x^2 + 16y^2"):


![images/TugasAplikom5Salma25030630032-033.png](images/TugasAplikom5Salma25030630032-033.png)

Interpretasi Soal 18:
Hasil operasi simbolik menghasilkan paraboloida eliptik z = 4*x^2 + 16*y^2 yang lebih curam
sepanjang arah sumbu y dibandingkan arah sumbu x, dengan titik minimum di (0, 0, 0).


Soal 19 (Data Matriks Permukaan Pelana Miring):
Bangkitkan vektor x dan y pada interval [-3, 3] dengan 45 titik, hitung matriks Z = x*y*exp(-0.2*(x^2 + y^2)),
dan gambarkan permukaannya dengan pewarnaan spektral.


Penyelesaian Soal 19:


\>xm19 = linspace(-3, 3, 45);

\>ym19 = linspace(-3, 3, 45)';

\>Zm19 = xm19\*ym19\*exp(-0.2\*(xm19^2 + ym19^2));

\>plot3d(xm19, ym19, Zm19, \>spectral, ...  
\>     title="Latihan 19: Permukaan Matriks Z = xy\*exp(-0.2\*(x^2+y^2))"):


![images/TugasAplikom5Salma25030630032-034.png](images/TugasAplikom5Salma25030630032-034.png)

Interpretasi Soal 19:
Permukaan membentuk empat bukit dan lembah simetris pada masing-masing kuadran (dua puncak
positif di kuadran I dan III serta dua lembah negatif di kuadran II dan IV).


Soal 20 (Data Matriks Gelombang Interferensi Dua Sumber):
Simulasikan pola interferensi dua sumber gelombang pada grid [0, 10] x [0, 10] berukuran 60x60
dengan r1 = sqrt((x-3)^2 + (y-5)^2) dan r2 = sqrt((x-7)^2 + (y-5)^2), Z = sin(3*r1) + sin(3*r2).


Penyelesaian Soal 20:


\>xm20 = linspace(0, 10, 60);

\>ym20 = linspace(0, 10, 60)';

\>r1m = sqrt((xm20 - 3)^2 + (ym20 - 5)^2);

\>r2m = sqrt((xm20 - 7)^2 + (ym20 - 5)^2);

\>Zm20 = sin(3\*r1m) + sin(3\*r2m);

\>plot3d(xm20, ym20, Zm20, \>spectral, ...  
\>     title="Latihan 20: Interferensi Dua Gelombang Melingkar 3D"):


![images/TugasAplikom5Salma25030630032-035.png](images/TugasAplikom5Salma25030630032-035.png)

Interpretasi Soal 20:
Superposisi dua gelombang melingkar yang berpusat di (3, 5) dan (7, 5) membentuk pola
interferensi konstruktif (puncak mencapai +2) dan destruktif (saling meniadakan di nilai 0).


Soal 21 (Kurva Parametrik Simpul Trefoil 3D):
Gambarkan kurva ruang simpul trefoil dengan persamaan x(t) = sin(t) + 2*sin(2*t),
y(t) = cos(t) - 2*cos(2*t), dan z(t) = -sin(3*t) untuk t pada [0, 2*pi].


Penyelesaian Soal 21:


\>tl21 = linspace(0, 2\*pi, 400);

\>xt21 = sin(tl21) + 2\*sin(2\*tl21);

\>yt21 = cos(tl21) - 2\*cos(2\*tl21);

\>zt21 = -sin(3\*tl21);

\>plot3d(xt21, yt21, zt21, \>wire, color=blue, linewidth=2, ...  
\>     title="Latihan 21: Kurva Parametrik Simpul Trefoil 3D"):


![images/TugasAplikom5Salma25030630032-036.png](images/TugasAplikom5Salma25030630032-036.png)

Interpretasi Soal 21:
Kurva membentuk lintasan simpul tertutup tiga kelopak di ruang 3D yang saling melintasi di
atas dan di bawah bidang z = 0 tanpa pernah memotong dirinya sendiri.


Soal 22 (Permukaan Parametrik Pita Mobius):
Gambarkan permukaan parametrik Pita Mobius (Mobius Strip) untuk u in [0, 2*pi] dan v in [-0.4, 0.4]
dengan X = (1 + v*cos(u/2))*cos(u), Y = (1 + v*cos(u/2))*sin(u), dan Z = v*sin(u/2).


Penyelesaian Soal 22:


\>u22 = linspace(0, 2\*pi, 60);

\>v22 = linspace(-0.4, 0.4, 20)';

\>Xm22 = (1 + v22\*cos(u22/2))\*cos(u22);

\>Ym22 = (1 + v22\*cos(u22/2))\*sin(u22);

\>Zm22 = v22\*sin(u22/2);

\>plot3d(Xm22, Ym22, Zm22, \>hue, ...  
\>     title="Latihan 22: Permukaan Parametrik Pita Mobius"):


![images/TugasAplikom5Salma25030630032-037.png](images/TugasAplikom5Salma25030630032-037.png)

Interpretasi Soal 22:
Pita melingkar mengalami puntiran setengah putaran (180 derajat) sebelum ujungnya menyambung
kembali, sehingga menghasilkan permukaan topologi unik yang hanya memiliki satu sisi.


Soal 23 (Permukaan Parametrik Keong / Seashell):
Gambarkan permukaan parametrik cangkang keong spiral dengan u in [0, 6*pi] dan v in [0, 2*pi].


Penyelesaian Soal 23:


\>u23 = linspace(0, 6\*pi, 80);

\>v23 = linspace(0, 2\*pi, 30)';

\>r23 = 0.2\*u23;

\>Xk23 = (1 + 0.3\*r23\*cos(v23))\*cos(u23);

\>Yk23 = (1 + 0.3\*r23\*cos(v23))\*sin(u23);

\>Zk23 = 0.3\*r23\*sin(v23) - 0.25\*u23;

\>plot3d(Xk23, Yk23, Zk23, \>spectral, ...  
\>     title="Latihan 23: Permukaan Parametrik Cangkang Keong 3D"):


![images/TugasAplikom5Salma25030630032-038.png](images/TugasAplikom5Salma25030630032-038.png)

Interpretasi Soal 23:
Penampang lingkaran yang jari-jarinya membesar seiring sudut putar u menghasilkan struktur
tabung spiral menurun yang menyerupai cangkang keong alami.


Soal 24 (Permukaan Implisit Hiperboloida Berdaun Dua):
Gambarkan permukaan implisit Hiperboloida Berdaun Dua z^2 - x^2 - y^2 - 1 = 0 pada kubus r = 3.


Penyelesaian Soal 24:


\>plot3d("z^2 - x^2 - y^2 - 1", r=3, n=30, \>implicit, color=cyan, ...  
\>     title="Latihan 24: Hiperboloida Berdaun Dua z^2 - x^2 - y^2 = 1"):


![images/TugasAplikom5Salma25030630032-039.png](images/TugasAplikom5Salma25030630032-039.png)

Interpretasi Soal 24:
Permukaan terpisah menjadi dua mangkuk simetris yang tidak saling terhubung, yaitu mangkuk
atas dengan puncak minimum di (0, 0, 1) dan mangkuk bawah dengan puncak maksimum di (0, 0, -1).


Soal 25 (Permukaan Implisit Bintang Oktahedron / Kusuma):
Gambarkan permukaan implisit (x^2 + y^2 + z^2 - 2)^2 - 3*(x^2*y^2 + y^2*z^2 + z^2*x^2) = 0
pada kubus r = 2.


Penyelesaian Soal 25:


\>plot3d("(x^2 + y^2 + z^2 - 2)^2 - 3\*(x^2\*y^2 + y^2\*z^2 + z^2\*x^2)", r=2, n=32, \>implicit, color=orange, ...  
\>     title="Latihan 25: Permukaan Implisit Simetri Oktahedral"):


![images/TugasAplikom5Salma25030630032-040.png](images/TugasAplikom5Salma25030630032-040.png)

Interpretasi Soal 25:
Persamaan simetris terhadap pertukaran variabel x, y, dan z membentuk permukaan berongga
dengan enam bukaan simetris sepanjang arah sumbu koordinat positif dan negatif.


Soal 26 (Sebaran Titik 3D di Permukaan Bola / Fibonacci Sphere):
Bangkitkan 150 titik yang tersebar merata di permukaan bola berjari-jari 2 menggunakan sudut
emas, lalu tampilkan titik-titik tersebut di ruang 3D.


Penyelesaian Soal 26:


\>idx26 = 0:149;

\>phi26 = acos(1 - 2\*(idx26 + 0.5)/150);

\>theta26 = pi\*(1 + sqrt(5))\*idx26;

\>xb26 = 2\*sin(phi26)\*cos(theta26);

\>yb26 = 2\*sin(phi26)\*sin(theta26);

\>zb26 = 2\*cos(phi26);

\>plot3d(xb26, yb26, zb26, \>points, style="o", color=red, r=2.2, ...  
\>     title="Latihan 26: Sebaran 150 Titik Merata pada Permukaan Bola"):


![images/TugasAplikom5Salma25030630032-041.png](images/TugasAplikom5Salma25030630032-041.png)

Interpretasi Soal 26:
Menggunakan rasio sudut emas, ke-150 titik terdistribusi secara homogen tanpa penumpukan
di kutub utara maupun kutub selatan bola berjari-jari 2 satuan.


Soal 27 (Kustomisasi Transparansi &amp; Sudut Pandang):
Gambarkan permukaan z = cos(sqrt(x^2 + y^2)) pada r = 6 dalam mode transparan (&gt;transparent)
dengan garis kawat biru, sudut pandang angle = 55 derajat, dan elevasi height = 40 derajat.


Penyelesaian Soal 27:


\>plot3d("cos(sqrt(x^2 + y^2))", r=6, n=50, grid=14, \>transparent, wirecolor=blue, angle=55°, height=40°, ...  
\>     title="Latihan 27: Permukaan Transparan dengan Sudut Pandang Kustom"):


![images/TugasAplikom5Salma25030630032-042.png](images/TugasAplikom5Salma25030630032-042.png)

Interpretasi Soal 27:
Jaring kawat biru tembus pandang memperlihatkan profil puncak tengah dan lembah cincin di
sekelilingnya secara utuh hingga ke bagian belakang yang tersembunyi.


Soal 28 (Kontur &amp; Bidang Kontur Proyeksi Fungsi Kubik):
Gambarkan permukaan z = x^3 - 3*x*y^2 pada r = 1.5 dengan garis kontur (&gt;contour) serta bidang
kontur proyeksi (&gt;cp) berwarna kuning muda di bagian bawah.


Penyelesaian Soal 28:


\>plot3d("x^3 - 3\*x\*y^2", r=1.5, n=50, \>spectral, \>contour, \>cp, cpcolor=yellow, cpdelta=0.5, ...  
\>     title="Latihan 28: Kontur dan Bidang Kontur Monkey Saddle"):


![images/TugasAplikom5Salma25030630032-043.png](images/TugasAplikom5Salma25030630032-043.png)

Interpretasi Soal 28:
Proyeksi kontur di bidang datar memperlihatkan simetri lipat tiga dengan tiga pasang garis
kurva hiperbolik yang memancar keluar dari pusat pelana (0, 0).


Soal 29 (Grafik 3D Modus Anaglif &amp; Diagram Batang 3D Matriks Sinus):
Buat matriks M29 berukuran 8x8 dari nilai sin(i*0.5)*cos(j*0.5) + 1.5, lalu tampilkan dalam
bentuk diagram batang 3D (&gt;bar) dengan pewarnaan hue.


Penyelesaian Soal 29:


\>i29 = 1:8; j29 = (1:8)';

\>M29 = sin(i29\*0.5)\*cos(j29\*0.5) + 1.5;

\>plot3d(M29, \>bar, \>hue, angle=45°, height=35°, ...  
\>     title="Latihan 29: Diagram Batang 3D Matriks Gelombang 8x8"):


![images/TugasAplikom5Salma25030630032-044.png](images/TugasAplikom5Salma25030630032-044.png)

Interpretasi Soal 29:
Sebanyak 64 batang balok tegak tersusun membentuk gelombang teratur dengan seluruh ketinggian
bernilai positif di atas bidang alas (rentang tinggi antara 0,5 hingga 2,5 satuan).


Soal 30 (Permukaan Benda Putar Hiperboloida):
Gambarkan permukaan benda putar yang diperoleh dengan memutar kurva f(x) = sqrt(1 + x^2)
pada interval [-2, 2] mengelilingi sumbu x (rotate = 1) dengan pewarnaan spektral.


Penyelesaian Soal 30:


\>plot3d("sqrt(1 + x^2)", a=-2, b=2, rotate=1, n=60, \>spectral, ...  
\>     title="Latihan 30: Benda Putar Hiperboloida Mengelilingi Sumbu x"):


![images/TugasAplikom5Salma25030630032-045.png](images/TugasAplikom5Salma25030630032-045.png)

Interpretasi Soal 30:
Pemutaran kurva hiperbola y = sqrt(1 + x^2) mengelilingi sumbu mendatar x membentuk tabung
hiperboloida berdaun satu dengan pinggang tersempit berjari-jari 1 di x = 0 dan melebar di kedua ujung.


