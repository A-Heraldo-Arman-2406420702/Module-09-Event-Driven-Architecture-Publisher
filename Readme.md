# Publisher - Event-Driven Architecture

## Understanding Publisher and Message Broker

**a. How much data your publisher program will send to the message broker in one run?**

Ketika perintah `cargo run` dijalankan pada *publisher*, program akan mengirimkan 5 *event* (data pengguna: Amir, Budi, Cica, Dira, Emir) ke *message broker* dalam satu kali eksekusi.

**b. The url of: "amqp://guest:guest@localhost:5672" is the same as in the subscriber program, what does it mean?**

Hal ini berarti *publisher* mengirimkan *event* ke alamat *message broker* (RabbitMQ) dan *queue* yang sama persis dengan tempat *subscriber* mendengarkan pesan. Keduanya berkomunikasi melalui *channel* yang sama.

---

## Running RabbitMQ as Message Broker

Berikut adalah tangkapan layar antarmuka RabbitMQ yang berjalan dan memiliki satu koneksi aktif:

![Running RabbitMQ](images/running-rabbit.png)

---

## Sending and Processing Event

Berikut adalah log dari terminal saat simulasi pengiriman dan pemrosesan *event*:

![Sending and Processing Event](images/running-pub-sub-terminal.png)

**Penjelasan:** Saat saya menjalankan *publisher*, *publisher* akan mengirimkan 5 *event* secara langsung ke *message broker*. *Event* tersebut kemudian segera masuk ke dalam *queue* dan langsung dikonsumsi serta diproses oleh *subscriber* yang sedang berjalan di terminal lainnya.

---

## Monitoring Chart Based on Publisher

Berikut adalah tangkapan layar lonjakan (*spike*) pada grafik *Message rates* di RabbitMQ:

![Monitoring Chart](images/running-publisher-only.png)

**Penjelasan:** Lonjakan (*spike*) pada grafik terjadi karena perintah eksekusi *publisher* (`cargo run`) dijalankan berulang kali dengan cepat. Tindakan ini memaksa *publisher* mengirimkan banyak *event* secara terus-menerus ke dalam *message broker* dalam waktu singkat, yang secara visual terekam sebagai grafik *publish* yang naik secara drastis.
