Installing SEC-API4CEP via Docker offers several advantages over manual installation.

Firstly, Docker provides a consistent environment across different platforms, ensuring that your API behaves the same way regardless of the underlying system.

Secondly, it simplifies dependency management by encapsulating all required libraries and services within isolated containers, eliminating compatibility issues.

Additionally, Docker enables easy scalability and reproducibility, allowing you to effortlessly deploy your API across multiple environments with minimal configuration.

Lastly, Docker's lightweight nature minimizes resource overhead, making it an efficient solution for deploying and managing SEC-API4CEP infrastructure.

Because of all this, this installation guide has been created using Docker, which automates the deployment of both SEC-API4CEP and MySQL and RabbitMQ servers in three different containers interconnected with each other, facilitating the installation and use of them.

Before following the steps below, you will need to install Docker, following the instructions in [https://docs.docker.com/desktop/](https://docs.docker.com/desktop/).

## Steps to be followed
1. Create a directory where you want to download SEC-API4CEP, in my case I will call it "SEC-API4CEP".
2. Open a command line inside the directory created and execute: `git clone git https://github.com/manucano8/SEC-API4CEP.git`.
3. Now you will have inside the directory previously created, a folder called aecapi4cep which contains the app code.
4. In the same directory (SEC.API4CEP), create a text file without format called **Dockerfile** with the following content:

```dockerfile
FROM ubuntu:latest
RUN apt-get update && \
    apt-get install -y openjdk-21-jdk maven

WORKDIR /

COPY ./api4cep /api4cep

EXPOSE 8080

WORKDIR /api4cep

CMD mvn spring-boot:run
```
5. Now, create another file called **docker-compose.yml** with the following content:
```yaml
services:
  mysql:
    image: mysql:latest
    ports:
      - 1234:3306
    volumes:
      - ~/apps/mysql:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=api4cep
    networks:
      database: {}
  api4cep:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - 8080:8080
    stdin_open: true
    tty: true
    networks:
      database: {}
  rabbitmq:
    image: rabbitmq:3-management-alpine
    ports:
      - 5672:5672
      - 15672:15672
    environment:
      - RABBITMQ_DEFAULT_USER=guest
      - RABBITMQ_DEFAULT_PASS=guest
    networks:
      database: {}

networks:
  database:
    driver: bridge
```
6. In the file **application.properties** of API4CEP, located in src/main/resources, change the hosts of the MySQL and RabbitMQ servers from localhost to the containers name, if you are using the previous files, change the value of the property spring.datasource.url to `jdbc:mysql://mysql:3306/api4cep?createDatabaseIfNotExist=true` and the value of rabbitmq.host to `rabbitmq`.
7. Now, if you execute, in the same directory (SEC-API4CEP), the command `docker-compose up -d`, three containers will be created, one containing SEC-API4CEP, other containing MySQL Server and the last one containing RabbitMQ Server.
8. Finally, you will be able to access to the Swagger UI of SEC-API4CEP on [http://localhost:8080/api4cep](http://localhost:8080/api4cep). Moreover, you can access to the management interface of the RabbitMQ server on [http://localhost:15672](http://localhost:15672/) and from a MySQL database management system, you can access to the database on localhost:1234.