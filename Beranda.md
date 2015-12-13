Nanti di dalam repositori kamu akan ada sebuah project baru, yaitu mirror/copy dari fork project yang baru saja kamu buat.

Kedua, sekarang kamu clone fork kamu tersebut ke hardisk/local, dengan command
~~~
$ git clone https://github.com/HidayatRohman/OnlineLibrary.git
~~~
Ketiga, kita akan nge-link repo local kita dengan repo master (milik Django Dev ID). Fungsi nya adalah untuk nge-pull/menarik jika ada update pada repo master. Ketik command berikut :
~~~
$ git remote add upstream https://github.com/HidayatRohman-developer-indonesia/OnlineLibrary.git
~~~
~~~
$ git fetch update
~~~
Keempat, kalo kamu pengen nge-update fork local kamu dengan repo masternya, berarti kita harus nge-Sync repo local kita dengan repo master :
~~~
$ git merge upstream/master
~~~
Kelima, kita push back atau kita "upload" kembali repo yang sudah berhasil di perbaharui/update ke repo online di GitHub milik kita :
~~~
$ git push origin master
~~~
Selesai. Sebenernya fork lebih mirip dengan clone biasa, tapi kalo kamu emang serius pengen berkontribusi pada suatu project, maka forking lebih disarankan. Karena kita berarti meng-copy source code milik member lain secara legal/aman, dan bisa tetap update dengan repo master nya.