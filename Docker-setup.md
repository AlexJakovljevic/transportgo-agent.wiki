In order to run this app, docker is needed. Docker can be downloaded from this [link](https://www.docker.com/products/docker-desktop).
Following images are also used:
[MongoDB Docker Image](https://hub.docker.com/_/mongo)
[RabbitMQ Docker Image](https://hub.docker.com/_/rabbitmq)
You can read more about them on their docker hubs.
# Docker setup

When Docker is started, navigate to the project folder and run the following script in order to build the application:

`docker-compose -f docker-compose.yml -f docker-compose.override.yml build`

When the app is built, run the following script in order to start the application:

`docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d`


You will see that APIs will restart until they connect with RabbitMQ image. This is because `restart: on-failure` is set in `docker-compose.override.yml`.

The issue is with RabbitMQ image which is `up` before it is actually `alive`. A better way to solve this is issue is to write a script that will check if RabbitMQ image is `alive`. Here's a [link](https://docs.docker.com/compose/startup-order/) in case someone want to implement it.

Also, we can stop the application with the following script:
`docker-compose -f docker-compose.yml -f docker-compose.override.yml down`

If we want to delete volumes, we need to add `-v` to previous script.

![docker](https://github.com/AlexJakovljevic/transportgo-agent/blob/master/imgdoc/docker.jpg)