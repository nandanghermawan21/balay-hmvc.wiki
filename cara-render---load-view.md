untuk memuat view terdapat 4 function yang dapat digunakan

***

1. $this->frontend($data[],$view)
   > digunakan untuk merender view dengan layout frontend sesuai settingan 'frontend_layout' di file config
2. $this->backend($data[],$view)
   > digunakan untuk merender view dengan layout frontend sesuai settingan 'backend_layout' di file config
3. $this->independen($data[],$view);
   > digunakan untuk merender view independen tanpa layout
1. $this->layout($layout,$data,$view);
   > digunakan untuk merender view independen dengan layout custom