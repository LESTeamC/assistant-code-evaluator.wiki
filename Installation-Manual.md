# Installation Manual

## Maven Setup

Install Maven with:

`sudo apt-get install maven`

Then verify it:

`mvn -version`

You should get something in the order of:

`Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /opt/apache-maven-3.3.9
Java version: 1.8.0_111, vendor: Oracle Corporation
Java home: /usr/java/jdk1.8.0_111/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.2.8-300.fc23.x86_64", arch: "amd64", family: "unix"`

If you can't validate it, please make sure to have your PATH variable configured:

`export PATH=/<path-to-maven>/<maven>/bin:$PATH`

Replace <path-to-maven> with the directory in where you have installed or downloaded maven (e.g. /opt/maven, /usr/share/maven, Downloads/maven…) and <maven> with the maven's folder name. 

## Angular Setup

Node.js and npm are essential to Angular development. Check if you have them installed in your system with:

`node --version`

`npm --version`

If you haven't installed them in your system, you'll need to:

`sudo apt-get install nodejs`

`sudo apt-get install npm`

## NGINX Setup

To install NGINX, run the following command:

`sudo apt-get install nginx`

Then configure the following file `/etc/nginx/sites-available/default`:

```
server {
        listen 90 default_server;
        listen [::]:90 ipv6only=on default_server;

        root <path-to-ace-project>/implementation/angular-code-evaluator/;

        # Add index.php to the list if you are using PHP
        index index.html index.htm index.php index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # Here we proxy pass only the base path
        location = /myangular2app/ {
            proxy_set_header   X-Real-IP $remote_addr;
            proxy_set_header   Host      $http_host;
            proxy_pass         http://<your-intended-IP>:<[optional]your-intended-port>;
        }

        # Here we proxy pass all the browsersync stuff including
        # all the websocket traffic
        location /browser-sync {
            proxy_set_header   X-Real-IP $remote_addr;
            proxy_pass         http://<your-intended-IP>:<[optional]your-intended-port>;
            proxy_http_version 1.1;
            proxy_set_header   Upgrade $http_upgrade;
            proxy_set_header   Connection "upgrade";
            proxy_set_header   Host $host;
        }
}
```

Adjust <path-to-ace-project> to point your project's path and <your-intended-IP> to your machine's IP.

To force your npm server's port you can edit it inside `bs-config.json` file as mentioned in the docs:

https://github.com/johnpapa/lite-server#custom-configuration

## MySQL Setup

Continuing the installation, this time with MySQL:

`sudo apt-get install mysql-server`

You'll be prompted to create a root password during the installation.

### AssitantCodeEvaluator Database Setup

Access MySQL by running:

`mysql -uroot -p<password>`

If MySQL isn't running, you can start it with `sudo service mysql start`.

Create a generic "codeevaluator" database:

`create database codeevaluator;`

Create a development user:

`create user 'devusr'@'localhost' identified by 'lesteamc2016';`

Grant access to the user:

`grant all on codeevaluator.* to 'devusr'@'localhost';`

`flush privileges;`

## Deployment

### Back-End

ACE is built upon the Spring framework. To start the deployment, access `implementation/spring-code-evaluator` at the project's root and run:

`mvn clean package`

`./deploy`

The `deploy` file will manage your server instances by checking if any exist and starting one in the background.

### Front-End

Angular will manage your front-end, and likewise the back-end, access `implementation/spring-code-evaluator` at the project's root and run:

`./deploy`

By doing so, you'll install the npm dependencies and launch the front-end server.

### File Directory

The project will need another directory to manage the users' input:
```
cd /home/
mkdir itporto 
cd itporto
mkdir ace
```
Reminder: This folder should have the same owner as the project's workspace owner. You can check that and change permissions with:

`ls -ld directory`

`sudo chown username: myfolder`