Although everything runs well, some changes could be made to improve the current state of the application:

* Add Auth API
* Add Messaging API to notify users
* Launch application in K8s (Kubernetes). [Guide to Deploying on Kubernetes](https://docs.docker.com/desktop/kubernetes/).
* Switch to RDBS and use PostgreSQL ([Npgsql](https://www.nuget.org/packages/Npgsql/)) and Liquibase ([CLI](https://www.nuget.org/packages/Liquibase.Cli/)), which is a library for tracking, managing and applying database schema changes.