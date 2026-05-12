## Understanding publisher and message broker

**a. How much data your publisher program will send to the message broker in one run?**
Dalam satu kali run, publisher akan mengirimkan 5 data/event (Amir, Budi, Cica, Dira, Emir) ke message broker.

**b. The url of: "amqp://guest:guest@localhost:5672" is the same as in the subscriber program, what does it mean?**
Artinya publisher mengirimkan pesan/event ke message broker (RabbitMQ) yang sama persis dengan tempat subscriber "mendengarkan" (listen) pesan. Mereka terhubung ke server dan antrean yang sama.
