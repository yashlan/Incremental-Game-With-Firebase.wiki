# Content version history

|    Time    | Ver | Author  |     Changes    |
|------------|-----|---------|----------------|
| 04/10/2021 | 0.1 | yashlan |Initial Document|

# 1. Introduction

Game inkremental, juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah game video yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali. Pada game ini, player akan meng-ketuk layar untuk mendapakan gold dan gold tersebut digunakan untuk mengupgrade ataupun mengunlock setiap resource yang ada untuk selalu memajukan progress-nya.

- ## 1.1 Purpose & Objective

  Game ini ditargetkan untuk pemain casual yang dapat dimainkan ketika sedang Free atau juga bisa di mainkan di sela-sela aktivitas. Tujuan utama dari game ini adalah mendapatkan gold sebanyak-banyaknya dari resource yang tersedia.

- ## 1.2 Project Scope

  Fitur-fitur yang akan diimplementasikan pada game ini sebagai berikut:

  - Tap Gold Collect
  - Upgrade level resource
  - Unlock new resource
  - Auto collect resource
  - Unlock achievement resource
  - Floating Text Output
  - Save data from local storage
  - Load data from local storage
  - Save data from cloud storage
  - Load data from cloud storage

# 2. Technical Overview

- ## 2.1 Target System Requirements
  
  - <b>Platform/OS</b> : Android 4.1 API level 16
  - <b>RAM</b> : 512MB

- ## 2.2 Tools Used

  | Users |          Tool           |           Use             |
  |-------|-------------------------|---------------------------|
  | Prog  |        Java SDK         | jdk_v1.8.0 and jre_v1.8.0 |
  | Prog  |        Unity 3D         |         2018.3.3f1        |
  | Prog  | Visual Studio Community |         2017/2019         |

- ## 2.3 Engines & Middleware

  Game ini akan dibuat dengan menggunakan Unity 3D Engine pada jenis project 2D Game.

- ## 2.4 File Format

  |     Type     |  Format |        Description        |
  |--------------|---------|---------------------------|
  | Asset        | .png    | image used in game        |
  | Code Script  | .cs     | Game Script               |
  | Data         | .json   | For save or transfer data |

- ## 2.5 Technical Code

  - ### 2.5.1 Technical specification
    
      | Platform             | Android Mobile |
      |----------------------|----------------|
      | Programming Language | C#             |

# 3. Technical Feature

- ## 3.1 Tap Gold Collect

  - ### 3.1.1 Solution 1

  - ### 3.1.2 Solution 2

  - ### 3.1.3 Selected Implementation

- ## 3.2 Upgrade level resource

  - ### 3.2.1 Solution 1

  - ### 3.2.2 Solution 2

  - ### 3.2.3 Selected Implementation

- ## 3.3 Unlock new resource

  - ### 3.3.1 Solution 1

  - ### 3.3.2 Solution 2

  - ### 3.3.3 Selected Implementation

- ## 3.4 Auto collect resource

  - ### 3.4.1 Solution 1

  - ### 3.4.2 Solution 2

  - ### 3.4.3 Selected Implementation

- ## 3.5 Unlock achievement resource

  - ### 3.5.1 Solution 1

  - ### 3.5.2 Solution 2

  - ### 3.5.3 Selected Implementation

- ## 3.6 Floating Text Output

  - ### 3.6.1 Solution 1

  - ### 3.6.2 Solution 2

  - ### 3.6.3 Selected Implementation

- ## 3.7 Save data from local storage

  - ### 3.7.1 Solution 1

  - ### 3.7.2 Solution 2

  - ### 3.7.3 Selected Implementation

- ## 3.8 Load data from local storage

  - ### 3.8.1 Solution 1

  - ### 3.8.2 Solution 2

  - ### 3.8.3 Selected Implementation

- ## 3.9 Save data from cloud storage

  - ### 3.9.1 Solution 1

  - ### 3.9.2 Solution 2

  - ### 3.9.3 Selected Implementation

- ## 3.10 Load data from cloud storage

  - ### 3.10.1 Solution 1

  - ### 3.10.2 Solution 2

  - ### 3.10.3 Selected Implementation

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

  |Item                   |Value                                    |Note               |
  |-----------------------|-----------------------------------------|-------------------|
  |Google firebase account|muhammad_yashlan_iskandar@teknokrat.ac.id|email akun firebase|
  |Google store account   |                                         |                   |
  |Apple developer id     |                                         |                   |
  |Username               |                                         |                   |
  |Password               |                                         |                   |
  |DB Username            |                                         |                   |

# 6. Reusable Codes

- ## 6.1 Singleton Module

  - ### 6.1.1 Description

    <p>Singleton adalah sebuah pattern dalam pemrograman yang bertujuan agar sebuah kelas hanya dapat memiliki sebuah instance, tidak seperti pada kelas yang tidak menerapkan pattern ini dimana bisa ada banyak instance yang tercipta.</p>
    <p>Modul ini terdiri dari sebuah class bernama <b>Singleton.cs<b></p>

  - ### 6.1.2 How to Use

     <p>Ubahlah Class yang tadinya extends Monobehaviour, menjadi extends <code>Singleton&lt;TestClass&gt;</code>.<br>contohnya seperti ini, <code>TestClass : Singleton&lt;TestClass&gt;</code></p>
     <p>Misal ada variable <code>public double gold</code> di class TestClass. Untuk memanggil gold variable ke class lain yaitu dengan cara mengetik nama_class.Instance.public_variable. contohnya seperti ini, <coded>TestClass.Instance.gold</code></p>

- ## 6.2 Object Pooling Module

  - ### 6.2.1 Description

    Object Pooling adalah cara untuk mengoptimalkan dan menurunkan beban yang ditempatkan pada CPU saat harus membuat/instantiate dan menghancurkan/destroy objek baru dengan cepat. Ini adalah praktik yang baik dan design pattern yang perlu diingat untuk membantu meringankan kekuatan pemrosesan CPU untuk menangani tugas yang lebih penting dan tidak dibanjiri oleh panggilan membuat/instantiate dan menghancurkan/destroy yang berulang. ObjectPool menggunakan tumpukan untuk menampung kumpulan instance objek untuk digunakan kembali dan tidak aman untuk thread.

  - ### 6.2.2 How to Use

    Buatlah sebuah list object yang akan kita pool. Kemudian lakukan pengecekan apakah di dalam hierarchy ada object yang kita polling atau tidak. Jika ada, maka aktifkan object tersebut dan return ke objek tersebut. Jika tidak ada, maka buat/instantiate objek dan tambahkan ke list pool.

# 7. Other Notes


