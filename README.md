1. Install Erlang OTP
   RabbitMQ tidak bisa berjalan tanpa Erlang.
   Download di erlang.org.
   Pilih versi Windows 64-bit Binary.
   Setelah install, pastikan Anda mengatur Environment Variable ERLANG_HOME jika installer tidak melakukannya otomatis.

2. Install RabbitMQ Server
   Download installer .exe dari situs resmi RabbitMQ.
   Jalankan installer seperti aplikasi Windows biasa.
   Secara default, RabbitMQ akan berjalan sebagai Windows Service.

3. Aktifkan Management Dashboard (UI)
   Agar Anda bisa melihat antrean (queue) melalui browser, Anda perlu mengaktifkan plugin management via Command Prompt (Admin):
   ```
   rabbitmq-plugins enable rabbitmq_management
   ```
   Setelah aktif, buka browser dan akses: http://localhost:15672
   ```
   Username: guest
   Password: guest
   ```
4. Install memurai developer untuk windows
5. buat script restart memurai di windows tiap hari 
