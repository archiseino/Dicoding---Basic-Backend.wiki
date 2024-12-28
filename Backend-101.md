## REST
**RE**presentational **S**tate **T**ransfer, is one way of architecture when making a web service, other way is SOAP (Simple Object Access Protocol). There's the key point of REST
- Client-Server: Ini merupakan hal yang paling mendasar dalam membangun REST API. Server harus bisa merespons permintaan yang dilakukan client, baik itu respons berhasil maupun gagal. Komunikasi client dan server dilakukan melalui protokol HTTP.
- Stateless: REST API tidak boleh menyimpan keadaan (state) apa pun terkait client. Seluruh state harus tetap disimpan di client. Artinya, tidak ada session (informasi user yang disimpan) di REST API. Permintaan yang dilakukan client harus mengandung informasi yang jelas. Jangan berharap RESTful API akan menyimpan informasi dari permintaan sebelumnya untuk digunakan di permintaan selanjutnya.
- Cacheable: Agar dapat merespons permintaan dengan cepat, sebaiknya REST API menerapkan prinsip cache sehingga setiap permintaan tidak melulu mengambil dari database.
- Layered: Ketika REST API server memiliki arsitektur yang kompleks, client seharusnya tidak perlu tahu bagaimana server melayaninya.

## Format HTTP and Response Code
Status code bernilai 3 digit angka. Pada REST API, berikut nilai-nilai status code yang sering digunakan:

- 200 (OK) - Permintaan client berhasil dijalankan oleh server.
- 201 (Created) - Server berhasil membuat/menambahkan resource yang diminta client.
- 400 (Bad Request) - Permintaan client gagal dijalankan karena proses validasi input dari client gagal.
- 401 (Unauthorized) - Permintaan client gagal dijalankan. Biasanya ini disebabkan karena pengguna belum melakukan proses autentikasi.
- 403 (Forbidden) - Permintaan client gagal dijalankan karena ia tidak memiliki hak akses ke resource yang diminta.
- 404 (Not Found) - Permintaan client gagal dijalankan karena resource yang diminta tidak ditemukan.
- 500 (Internal Server Error) - Permintaan client gagal dijalankan karena server mengalami eror (membangkitkan Exception).
- 503 (Service Unavailable) - Permintaan client gagal dijalankan karena server tidak dapat menangani permintaan. 

## URL Design
There's some tips of making an API url (Best Practice)
#### Gunakan Kata Benda daripada Kata Kerja pada Endpoint Path
Hindari penggunaan kata kerja dalam menetapkan nama endpoint (titik akhir path). Contohnya `/getArticles` atau `/addArticles`. Karena aksi dapat ditentukan secara jelas melalui HTTP Verb, kita tidak perlu lagi menambahkan kata kerja di endpoint. Dengan adanya HTTP verbs Anda cukup memberikan endpoint GET `/articles` untuk mendapatkan data artikel atau POST `/articles` untuk menambahkan artikel.


#### Gunakan Kata Jamak pada Endpoint untuk Resource Collection
Selalu gunakan kata jamak (`plural`) saat memberikan nama endpoint. Ini karena jarang ada data yang hanya memiliki satu item. Dengan menggunakan kata jamak, kita menjadi konsisten dengan apa yang ada di database. Karena tabel pada database pun biasanya memiliki lebih dari satu record (data).

Lalu, bagaimana bila ingin mengakses satu data saja? Contohnya mendapatkan satu artikel secara spesifik?

Gunakan path parameter untuk mendapatkan data spesifik. Endpoint /articles/:id merupakan contoh yang baik untuk mendapatkan artikel secara spesifik berdasarkan `id`. Kita akan membahas dan menggunakan path parameter nanti ketika latihan membuat web server.


#### Gunakan Endpoint berantai untuk resource yang memiliki hirarki/relasi
Endpoint dari resource yang memiliki hirarki/relasi sebaiknya dituliskan secara berantai. Contohnya untuk mendapatkan daftar komentar dari sebuah artikel, endpoint GET `/articles/:id/comments` merupakan contoh yang tepat.

Penggunaan endpoint tersebut masuk akal karena untuk mendapatkan comments pada respons, kita perlu tahu komentar pada artikel mana yang akan ditampilkan. Prinsip ini juga memperjelas permintaan dari client hanya dengan melihat endpoint yang dituju.

Tidak hanya GET, prinsip ini juga cocok diterapkan pada HTTP verb POST, PUT, maupun DELETE.





