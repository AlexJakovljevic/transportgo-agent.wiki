# RabbitMQ

![RabbitMQ setup image](https://github.com/AlexJakovljevic/transportgo-agent/blob/master/imgdoc/RabbitMQ.png)

[RabbitMQ official page](https://rabbitmq.com/ target="_blank"){target="_blank"}

Use cases:
* When company create new offer for specific demand, that offer is added to demand's offers list
* When company delete offer for specific demand, that offer is deleted from demand's offers list
* When customer delete demand, all offers from demand's offers list are being deleted

Used RabbitMQ library that eliminates a lot of boilerplate code: [Plain-RabbitMQ](https://github.com/choudhurynirjhar/plain-rabbitmq){:target="_blank"}