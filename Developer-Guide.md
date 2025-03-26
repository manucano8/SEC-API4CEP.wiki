This guide is designed to help developers configure and customize the SEC-API4CEP environment and integrate it with their CEP-based applications. These steps ensure that SEC-API4CEP connects correctly with the necessary services and functions optimally within your infrastructure.

## Configuration of the environment

SEC-API4CEP communicates with a MySQL database and RabbitMQ messaging broker. Depending on where and how you have installed both servers, you will have to modify the SEC-API4CEP environment configuration for successful communication.

The environment configuration is done from the **application.properties** file, located in src/main/resources.

### Configuring the MySQL Server
In order to configure MySQL Server the three following lines must be taken into account:

* **spring.datasource.url**: it contains the host where MySQL Server is installed, as well as the port that it uses and the database name. You should configure your MySQL server as follows `jdbc:mysql://<host where MySQL server is installed>:<port used>/<database name>?createDatabaseIfNotExist=true`.
* **spring.datasource.username**: as you can guess, it contains your MySQL username.
* **spring.datasource.password**: it contains your MySQL password.

** Configuring the RabbitMQ Server
The following line is used to configure RabbitMQ Server:
* **rabbitmq.password:** contains the RabbitMQ password.

In addition, in the file called **RabbitMQConfig.java** you can configure other aspects such as the server host, the port used for SSL connections, the paths where the TLS/SSL certificates are located, etc.

## Integrating SEC-API4CEP with your CEP-based application
