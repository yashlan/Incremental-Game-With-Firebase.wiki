# Content version history

|    Time    | Ver | Author  |     Changes                                       |
|------------|-----|---------|---------------------------------------------------|
| 19/09/2021 | 0.0 | yashlan |Initial Document                                   |
| 04/10/2021 | 0.1 | yashlan |Add feature cloud and local for save or load data|


# 1. Introduction

Game inkremental, juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah game video yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Pada game ini, player akan meng-ketuk layar untuk mendapakan gold dan gold tersebut digunakan untuk mengupgrade ataupun mengunlock setiap resource yang ada untuk selalu memajukan progress-nya.

- ## 1.1 Purpose & Objective

  Game ini ditargetkan untuk pemain casual yang dapat dimainkan ketika sedang Free atau juga bisa di mainkan di sela-sela aktivitas. Tujuan utama dari game ini adalah mendapatkan gold sebanyak-banyaknya dari resource yang tersedia.

- ## 1.2 Project Scope

  Fitur-fitur yang akan diimplementasikan pada game ini sebagai berikut:

  - Tap Gold Collect
  - Upgrade level and unlock new resource
  - Auto collect resource
  - Unlock achievement resource
  - Floating Text Output
  - Save and load data from local storage
  - Save and load data from cloud storage
  - Firebase analytics

# 2. Technical Overview

- ## 2.1 Target System Requirements
  
  - <b>Platform/OS</b> : Android 4.1 API level 16
  - <b>RAM</b> : 512MB

- ## 2.2 Tools Used

  | Users |          Tool           |            Use            |
  |-------|-------------------------|---------------------------|
  | Prog  |        Java SDK         | jdk_v1.8.0 and jre_v1.8.0 |
  | Prog  |      Firebase SDK       |           8.3.0           |
  | Prog  |        Unity 3D         |         2018.3.3f1        |
  | Prog  | Visual Studio Community |         2017/2019         |

- ## 2.3 Engines & Middleware

  Game ini akan dibuat dengan menggunakan Unity 3D Engine pada jenis project 2D Game.

- ## 2.4 File Format

  |     Type     |  Format      |           Note            |
  |--------------|--------------|---------------------------|
  | Asset        | .png         | image used in game        |
  | Code Script  | .cs          | Game Script               |
  | Data         | .json        | For save or transfer data |

- ## 2.5 Technical Code

  - ### 2.5.1 Technical specification
    
      | Platform             | Android Mobile |
      |----------------------|----------------|
      | Programming Language | C#             |

# 3. Technical Feature

- ## 3.1 Tap Gold Collect

  Mendapatkan gold ketika meng-tap tap area

  - ### 3.1.1 Implementation 1 - Add method to collect gold by tap.

    Membuat sebuah method baru(bersifat public) di script GameManager yang berfungsi untuk meng-collect gold menggunakan tap. Lalu membuat sebuah gameObject Image UI sebagai child dari Canvas sebesar setengah ukuran layar(opsional), kemudian image color alpha di set ke 0, dan berikan component baru yaitu script TapArea yang berimplements IPointerDownHandler dan isi method interfacenya yaitu berupa method yang dari GameManager yang berfungsi untuk meng-collect gold menggunakan tap.

  - ### 3.1.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.2 Upgrade level and unlock new resource

  Ketika resource sudah di unlock, maka player dapat mengupgrade resource tersebut untuk mendapatkan koin yang lebih banyak dari sebelumnya.

  - ### 3.2.1 Implementation 1 - Add listener method to ResourceButton

    Tambahkan variable Button beri nama ResourceButton, kemudian berikan onClick listener, jika IsUnlocked maka jalankan method UpgradeLevel. Jika tidak jalankan method UnlockResource.
    Pada method UpgradeLevel kita bisa mengupgrade level resource jika jumlah gold yang kita peroleh lebih dari harga untuk mengupgrade level. jika tidak memenuhi kondisi diatas maka kembalikan saja menggunakan return.
    Pada method UnlockResoure kita bisa mengunlock resource jika jumlah gold yang kita peroleh lebih dari harga untuk mengunlock resource selanjutnya. jika tidak memenuhi kondisi diatas maka kembalikan saja menggunakan return.

  - ### 3.2.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.3 Auto collect resource

  Mendapatkan Gold resource secara otomatis didapatkan seiring waktu delay yang telah ditentukan, namun jumlahnya lebih sedikit dibanding mendapatkannya dengan meng-ketuk layar/tap area.

  - ### 3.3.1 Implementation 1 - Add method to collect gold automatically

    Pada GameManager buatlah method baru untuk mendapatkan gold otomatis selama waktu delay yang telah ditentukan. Penghitungan banyaknya gold otomatis yang didapat adalah <code>output resource *= collect percentage</code>. Method ini berlaku jika resource telah di unlock.

  - ### 3.3.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.4 Unlock achievement resource

  Membuka pencapaian baru diberikan ketika pemain berhasil mencapai kondisi tertentu, yang akan diimplementasikan disini adalah pencapaian ketika membuka resource baru.

  - ### 3.4.1 Implementation 1 - Add Achievement Controller(include Achievement Data and Achievement Type)
    
    membuat class baru yaitu AchievementController dan tambahkan class AchievementData dan enum AchievementType didalamnya. Pada canvas UI buat satu gameObject baru untuk menampilkan pop up achievemet. Kemudian membuat method untuk unlock achievemet dan show achievement pop up di AchievementController.

  - ### 3.4.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.5 Floating Text Output

  Memunculkan teks output resource yang muncul ketika kita mengketuk tap area. 

  - ### 3.5.1 Implementation 1 - TapText

    Pertama-tama buat prefab baru untuk text output. Lalu membuat class dan tambahkan komponen baru yaitu TapText yang berfungsi untuk mengkontrol prefab dari text output. Pada GameManager kita tambahkan method untuk membuat object polling text output ini. panggil method ini ke method collect by tap.

  - ### 3.5.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.6 Save and load data from local storage

  Menyimpan dan memuat dari penyimpanan lokal tanpa internet.

  - ### 3.6.1 Implementation 1 - PlayerPrefs and JSON

    Membuat class baru yaitu UserProgessData sebagai tempat variable-variable dan UserDataManager untuk membuat method-method yang digunakan untuk menyimpan atau memuat data di memori internal. jika tidak ada data tersimpan maka kita buat data baru dengan membuat method Save() yang didalamya berisi pemarsingan data dari class UserProgressData menjadi JSON string yang kemudian disimpan ke Playerprefs. jika data tersimpan sudah ada kita buat method Load() yang didalamnya berisi pengambilan data dari playerprefs yang kemudian mengubah progress data menjadi hasil load playerprefs.

  - ### 3.6.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.7 Save and load data from cloud storage

  Menyimpan dan memuat dari penyimpanan cloud firebase storage.

  - ### 3.7.1 Implementation 1 - Firebase Storage

    Pada method Save() di UserDataManager kita tambahkan parameter boolean jika true maka upload ke firebase storage. Dan untuk meloadnya kita perlu membuat Coroutine dengan parameter Action.

  - ### 3.7.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

- ## 3.8 Firebase Analitycs

  Fitur Analytics adalah salah satu fitur pada Firebase yang digunakan sebagai koleksi data dan reporting untuk aplikasi Android atau iOS.

  - ### 3.8.1 Implementation - Analytics Manager

    Membuat class baru yaitu AnaliticsManager yang berfungsi untuk melihat event ataupun menu analytics lainnya di firebase console. Lalu membuat beberapa method Event pada class ini.

  - ### 3.8.2 Selected Implementation

    Implementasi yang dipakai yaitu Implementasi 1, karena hanya ada 1 solusi untuk saat ini.

# 4. Technical Design

- ## 4.1 Class Diagram

![](https://blogger.googleusercontent.com/img/a/AVvXsEgtFIHDOCeTKd97BHjRF-msfuig3nheTq0JvRMO3s6Kck6gnWNDq2pXjanXnEzlMHdvOMt7xZQ78sVqnPwbNRUSHZvuANZOFhndjTO3Un-C8qg2W_4hXIoONqJ163iuJuDR_859eFVz_4vsRFAzvyidzy1gJ4DOaRrXEBwDYNkSGlqa4ws_SEEqHtZjbQ=s1488)

- ## 4.2 Activity Diagram

![](https://blogger.googleusercontent.com/img/a/AVvXsEiOWWq8fZ3ICewLN7TP_X6s2VVgoSQ7xLwnnu3kOXQwu76AGaskqLda6FoE0rqnL3de63-rIIetnfURk5usM47tIjnA_uHCBpnny0UsVOlED8xps81iVLiBlbnEa6-nr7L5VFD1j_tMqxzYfZsqhM3YUQS5oNd62USrt19Q3NKeCTVKm8ljfofeZFMneA=s1963)

# 5. Administrative Data

- ## 5.1 Server

  |Item       |Value|Note|
  |-----------|-----|----|
  |Host IP    |     |    |
  |Domain name|     |    |
  |Username   |     |    |
  |Password   |     |    |

- ## 5.2 Database

  |Item           |Value|Note|
  |---------------|-----|----|
  |Host IP        |     |    |
  |Domain name    |     |    |
  |Server username|     |    |
  |Server password|     |    |
  |DB username    |     |    |
  |DB password    |     |    |

- ## 5.3 Other

  |Item                   |Value                                      |Note                  |
  |-----------------------|-------------------------------------------|----------------------|
  |Google firebase account|muhammad_yashlan_iskandar@teknokrat.ac.id  |email akun firebase   |
  |Project number         |819889012764                               |nomor project firebase|
  |Project id             |yashlan---incremental-dilo                 |id project firebase   |
  |Project url            |gs://yashlan---incremental-dilo.appspot.com|url storage firebase  |
  |Google store account   |                                           |                      |
  |Apple developer id     |                                           |                      |
  |Username               |                                           |                      |
  |Password               |                                           |                      |
  |DB Username            |                                           |                      |

# 6. Reusable Codes

- ## 6.1 Singleton Module

  - ### 6.1.1 Description

    <p>Singleton adalah sebuah pattern dalam pemrograman yang bertujuan agar sebuah kelas hanya dapat memiliki sebuah instance, tidak seperti pada kelas yang tidak menerapkan pattern ini dimana bisa ada banyak instance yang tercipta.</p>
    <p>Modul ini terdiri dari sebuah class bernama <b>Singleton.cs<b></p>

  - ### 6.1.2 How to Use

     <p>Ubahlah Class yang tadinya extends Monobehaviour, menjadi extends <code>Singleton&lt;TestClass&gt;</code>. Contohnya seperti ini, <code>TestClass : Singleton&lt;TestClass&gt;</code></p>
     <p>Misal ada variable <code>public double Gold</code> di class TestClass. Untuk memanggil Gold variable ke class lain yaitu dengan cara mengetik <code>nama_class.Instance.public_variable</code>. contohnya seperti ini, <code>TestClass.Instance.Gold</code></p>

- ## 6.2 Object Pooling Module

  - ### 6.2.1 Description

    Object Pooling adalah cara untuk mengoptimalkan dan menurunkan beban yang ditempatkan pada CPU saat harus membuat/instantiate dan menghancurkan/destroy objek baru dengan cepat. Ini adalah praktik yang baik dan design pattern yang perlu diingat untuk membantu meringankan kekuatan pemrosesan CPU untuk menangani tugas yang lebih penting dan tidak dibanjiri oleh panggilan membuat/instantiate dan menghancurkan/destroy yang berulang. ObjectPool menggunakan tumpukan untuk menampung kumpulan instance objek untuk digunakan kembali dan tidak aman untuk thread.

  - ### 6.2.2 How to Use

    Buatlah sebuah list object yang akan kita pool. Kemudian lakukan pengecekan apakah di dalam hierarchy ada object yang kita polling atau tidak. Jika ada, maka aktifkan object tersebut dan return ke objek tersebut. Jika tidak ada, maka buat/instantiate objek dan tambahkan ke list pool.

# 7. Other Notes

|Keyword           |Explanation                                                                                        |
|------------------|---------------------------------------------------------------------------------------------------|
|extends           |untuk memperluas class. extends digunakan untuk mewariskan method dan property dari kelas induknya.|             
|implements        |untuk mengimplementasikan interface.                                                               |
|output resource   |jumlah seluruh gold yang ada pada resources.                                                       |
|collect percentage|angka float antara 0.0f - 1.0f.                                                                      |
|delay             |penundaan waktu.                                                                                   |