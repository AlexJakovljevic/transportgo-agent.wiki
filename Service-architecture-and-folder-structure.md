When it comes to service architecture, we used layer architecture for each microservice. Every microservice has two backend layers, presentation layer and data source layer. Presentation layer is written using React, backend layers in C# and the data source is MongoDB. The two layers are controller layer (business logic layer) and repository layer (data access layer).


![Layered architecture](https://github.com/AlexJakovljevic/transportgo-agent/blob/master/imgdoc/layers.png?raw=true)


The folder structure follows the layered architecture and has following folders:
* Controllers -  A controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.
* Entities - An entity describes the data model structure and serves as a representation.  
* Repositories - A repository is used to access database and retrieve data.
* Data - A data is used to create database context for MongoDB.
* Settings - A setting is used to specify connection to database.
* Services* - This is RabbitMQ specific folder and only microservices that subscribe to RabbitMQ have this folder. 