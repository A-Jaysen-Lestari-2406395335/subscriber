## Reflection
Jaysen Lestari - 2406395335

> What is amqp?
MQP atau Advanced Message Queuing Protocol adalah protokol komunikasi yang digunakan untuk pertukaran pesan antara aplikasi melalui sebuah message broker seperti RabbitMQ. Dengan AMQP, aplikasi tidak harus berkomunikasi secara langsung satu sama lain, melainkan dapat mengirim dan menerima pesan melalui perantara broker. Protokol ini membantu proses komunikasi antar service menjadi lebih terstruktur, fleksibel, dan reliable, terutama pada sistem yang menggunakan konsep asynchronous messaging.

> What does it mean? guest:guest@localhost:5672 , what is the first guest, and what is the second guest, and what is localhost:5672 is for?
Pada connection string AMQP, format guest:guest@localhost:5672 berisi informasi autentikasi dan alamat server message broker. guest yang pertama adalah username yang digunakan untuk login ke RabbitMQ, sedangkan guest yang kedua adalah password dari username tersebut. Bagian localhost menunjukkan bahwa RabbitMQ berjalan di komputer lokal, yaitu mesin yang sama dengan program yang sedang dijalankan. Sementara itu, 5672 adalah port default yang digunakan RabbitMQ untuk menerima koneksi menggunakan protokol AMQP.