# Langkah-langkah membuat Form Login dan Register menggunakan Framework Codelgniter

1. Buka web CodeIgniter download filenya, kemudian extract file tersebut pindahkan ke xampp > htdocs kemudian rename folder dengan login.

![Capture1](https://user-images.githubusercontent.com/62325591/87170612-6db1da80-c286-11ea-8501-2a6c137bfc03.PNG)

![Capture2](https://user-images.githubusercontent.com/62325591/87170617-6ee30780-c286-11ea-91b4-67d6ad4e04ba.PNG)

2. Aktifkan xampp controler Apache dan MySQL terlebih dahulu

![Capture2 1](https://user-images.githubusercontent.com/62325591/87171348-67702e00-c287-11ea-897b-f74f1a9d6287.PNG)

3. Buatlah databasenya, seperti gambar dibawah ini

![Capture3](https://user-images.githubusercontent.com/62325591/87170623-6f7b9e00-c286-11ea-929e-6f9bba69c74d.PNG)

4. Kemudian ke sublime text, lalu lakukan configurasi klik app > config > app.php, pada file app.php copy urlnya dan paste di line 24 menjadi public $baseURL = 'http://localhost/login/public/'; dan di line 38 public $indexPage = ''; indexpagenya kosongkan, lalu save.

![Capture4](https://user-images.githubusercontent.com/62325591/87170624-70143480-c286-11ea-9118-e8f24c91fb25.PNG)

5. Configurasi database, buka database.php lalu di line 37 isi username dengan "Root" lalu di line 37 isi database sesuai dengan yang kita buat di awal yaitu "tekweb"

![Capture5](https://user-images.githubusercontent.com/62325591/87170625-70accb00-c286-11ea-8624-cab56e2a9b5c.PNG)

6. Kemudian pada dile env di rename menjadi .env script didalamnya di line 17 CI_ENVIRONMENT = production diubah menjadi CI_ENVIRONMENT = development

![Capture6](https://user-images.githubusercontent.com/62325591/87170626-70accb00-c286-11ea-9f60-9bf3aaa0cc70.PNG)

7. Kemudian buka stisla-master yang telah di download dan copy folder github, assets, dev, pages, dan sorces dan pindahkan ke xampp > htdocs > login > public > buat folder baru yaitu 'template' paste di folder tersebut.

![Capture7](https://user-images.githubusercontent.com/62325591/87170628-71456180-c286-11ea-9b44-b141d810df48.PNG)

8. Kemudian di views buat folder baru dengan nama 'templates' dan buat file baru dengan nama register.php, header.php, footer.php, wrapper.php, login.php, content.php

![Capture8](https://user-images.githubusercontent.com/62325591/87170631-71ddf800-c286-11ea-8e18-e8c19a8de620.PNG)

9. Buka login > public > template > pages > buka file auth-login kemudian copy scriptnya dan paste pada login.php, kemudian bagi script menjadi 3 bagian header.php, footer.php, login.php 

header.php

![Capture9 1](https://user-images.githubusercontent.com/62325591/87170632-72768e80-c286-11ea-8b0e-fb19e02b1c62.PNG)

footer.php

![Capture9 2](https://user-images.githubusercontent.com/62325591/87170633-730f2500-c286-11ea-94cc-bf339211f591.PNG)

login.php

![Capture9 3](https://user-images.githubusercontent.com/62325591/87170635-730f2500-c286-11ea-8a32-3943e2191c24.PNG)

10. Buka controllers lalu buka file baru dengan nama user.php kemudian buka views > templates > buka content.php ketik script seperti gambar dibawah ini

![Capture10 2](https://user-images.githubusercontent.com/62325591/87170640-74405200-c286-11ea-823f-8441d39e9397.PNG)

11. Buka views > templates > buka wrapper.php tulis juga scriptnya seperti gambar dibawah ini

![Capture11](https://user-images.githubusercontent.com/62325591/87170641-74405200-c286-11ea-8de2-9c5ecd0b0495.PNG)

12. Buka controllers kemudian buka file user.php, ketik scriptnya

![Capture12 1](https://user-images.githubusercontent.com/62325591/87170643-74d8e880-c286-11ea-99e9-4d0a2c5fc827.PNG)

![Capture12 2](https://user-images.githubusercontent.com/62325591/87170645-75717f00-c286-11ea-9ddf-ff02ecdfc2f3.PNG)

13. Configurasi bagian routes.php yaitu pada line 19 $routes->setDeafaultController('Home'); diubah menjadi $routes->setDeafaultController('user'); kemudian pada bagian line 33 $routes->get('/','Home::index'); diubah menjadi $routes->get('/','User::index');

![Capture13](https://user-images.githubusercontent.com/62325591/87170646-760a1580-c286-11ea-8401-6ab2816862b1.PNG)

14. Maka tampilan pada localhost/login/public/ seperti gambar dibawah ini

![Capture15](https://user-images.githubusercontent.com/62325591/87172649-6809c400-c289-11ea-978d-ac1a23036472.PNG)

15. Kemudian untuk pembuatan registes, buka login > public > template > pages > buka file auth-register.html kemudian copy scriptnya dan paste pada file register.php, buka controllers kemudia buka file user.php dan ketikan script untuk pembuatan register. Dari line 18 sampai 45.

![Capture14](https://user-images.githubusercontent.com/62325591/87170647-760a1580-c286-11ea-86f0-17ebf1533ad4.PNG)

15. Klik buat akun pada tampilan login lalu isi nama, email dan pass klik daftar

![Capture16](https://user-images.githubusercontent.com/62325591/87173004-f716dc00-c289-11ea-919a-14146b6769ec.PNG)

16. Setelah itu daftar dengan memasukan nama depan, nama belakang, email dan password jika sudah berhasil di daftar maka pada database secara otomatis akan langsung masuk datanya.

17. Kemudian login menggunakan email dan passwor jika password dan email benar maka akan muncul seperti gambar berikut.

![Capture17](https://user-images.githubusercontent.com/62325591/87173605-ddc25f80-c28a-11ea-9dac-fa0c12393a05.PNG)

18. Jika salah maka muncul seperti gambar berikut

![Capture18](https://user-images.githubusercontent.com/62325591/87173596-dc913280-c28a-11ea-99c2-a296ed0fb167.PNG)


