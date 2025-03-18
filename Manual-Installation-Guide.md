# Installation Guide
## Download and install Java 21 JDK
1. Download the JDK 21 installer corresponding to your operating system from [https://www.oracle.com/java/technologies/downloads/](https://www.oracle.com/java/technologies/downloads/).
2. Execute the installer.
3. Create in the system variables, if not exists, a variable called JAVA_HOME with the path where we have installed the last version of the JDK (in my case C:\Program Files\Java\jdk-21). If there is one, edit it and replace the path with the new one. Add to the path variable: %JAVA_HOME%\bin .
4. Add to the path variable: %JAVA_HOME%\\bin .
5. Open a command line prompt and check that `javac --version` works and returns the installed version.

## Download and install Apache Maven
1. Download the last version of the Apache Maven binary archive from [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi).
2. Once downloaded, extract distribution archive in any directory.
3, As before, create a system variable called MAVEN_HOME with the path of the created directory.
4. Add now to the PATH system variable %MAVEN_HOME%\\bin .
5. Open a command lime prompt and check that `mvn -v` works.

## Download and install RabbitMQ Server
1. Download the last version of Erlang from [https://www.erlang.org/downloads](https://www.erlang.org/downloads).
2. Execute the installer and complete the installation.
3. Create a system variable called ERLANG_HOME with the path where you have installed Erlang (in my case C:\\Program Files\\Erlang OT).
4. Add now to the PATH system variable %ERLANG_HOME%\\bin .
5. Open a command lime prompt and check that `erl` works.
6. Now, you can proceed with the installation of a RabbitMQ server. If you are a Windows user, download the RabbitMQ installer for Windows systems from the section Direct Downloads of [https://www.rabbitmq.com/docs/install-windows](https://www.rabbitmq.com/docs/install-windows).

If you are an Ubuntu user, follow the instructions from [https://www.rabbitmq.com/docs/install-debian](https://www.rabbitmq.com/docs/install-debian).
7. If asked, allow RabbitMQ Server to access through the firewall.
8. Create another system variable called RABBITMQ_SERVER with the path where you have installed it (in my case C:\\Program Files\\RabbitMQ Server\\rabbitmq_server-3.13.0).
9. Add now to the PATH system variable %RABBITMQ_SERVER%\\sbin .
10. Open a command lime prompt and check that `rabbitmqctl` works.

Optional steps to enable the graphic management of the RabbitMQ server:

1. Open a command line prompt and `write rabbitmq-plugins enable rabbitmq_management`.
2. Download rabbitmqadmin [http://localhost:15672/cli/rabbitmqadmin](http://localhost:15672/cli/rabbitmqadmin) and save it in the "sbin" folder of the directory where RabbitMQ was installed (in my case C:\\Program Files\\RabbitMQ Server\\rabbitmq_server-3.13.0\\sbin).

## Download and install MySQL Server
1. Download the last version of MySQL Community Server for your operating system from [https://dev.mysql.com/downloads/mysql/](https://dev.mysql.com/downloads/mysql/).
2. Install MySQL Server following the steps of the previously downloaded installer. During the installation, you will be asked to configure a password for the "root" user. You should introduce a secure password and remember it.
3. To verify that MySQL works, open a command line and execute `mysql -u root -p`, introducing the password previously configured when asked. If you now have access to the MySQL command line, installation has been successful.

## Download SEC-API4CEP
1. Create a directory where you want to download SEC-API4CEP.
2. Open a command line inside the directory created and execute: `git clone https://github.com/manucano8/SEC-API4CEP.git`.
3. Inside the secapi4cep folder that will be downloaded, you must open a command line and execute `mvn spring-boot:run`.
4. Once compiled and executed with the previous command, you should be able to access to the Swagger UI of SEC-API4CEP on [https://localhost:443](https://localhost:443).