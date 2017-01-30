# Development Environment

# Tools

## Spring Tool Suite

Since this application is built with Spring, we recommend using Spring Tool Suite, which is available for Windows, Linux and OS X. You can download it here:

https://spring.io/tools/sts/all

## Directory Description
```
+---src/main/java
|   +---org.evaluator
|       +---- .ws
|              +---- model
|              +---- repository
|              +---- security
|              +---- service
|              +---- util
|              +---- web
|                     +---- api
|                     +---- filter
+---src/main/resources
|   +---org.config
|   +---org.data
|       +---- mysql
+---src/main/test
|   +---org.evaluator.ws
|       +---- .repository
|       +---- .service
|       +---- .web.api
+---pom.xml
```

Inside the `src/main/java` goes the code, which is devided is several packages.
The application class (Responsible for running our APP), as well as the security configuration class go directly inside `org.evaluator`

- `model`: Classes belonging to entities (representations of database tables) or other useful entities.
- `repository`: Interfaces that extend JPARepository. Responsible for communication with the database
- `security`: Spring Secutiry auxiliary classes
- `service`: Service classes. Should implement all business logic and establish connection between controllers and data layer
- `util`: Utilitary classes and methods
- `web.api`: Contoller classes. Should establish our API and endpoints. Communicate with the Service layer.
- `web.filter`: Auxiliary package (Spring context initialization)


Inside `src/main/resources`go the application configuration files and the data initialization scripts

- `config`: Property files for configuring database connection and other aspects, like security properties
- `data`: Initialization scripts for MySQL database.

Inside the `src/main/test` go the unit tests for the several modules.

- `repository`: Repository tests
- `service`: Service tests
- `web.api`: Controller tests

### Windows

Unzip the download of STS to the root directory of a drive (this will avoid possible problems with long pathnames).

```
prompt> cd C:\
prompt> "%JAVA_HOME%"\bin\jar xf \full…path…to\springsource-tool-suite-2.3.0.RELEASE-e3.4-win32.zip
```

To verify the installation, run the eclipse.exe executable in the unzipped directory and check that STS displays a welcome panel. The first time there may be a short delay due to the initial set-up of indexes.

### Unix

1. Extract the file.
2. Go to `sts-bundle/sts-<x>.RELEASE/`.
3. Run STS.

Or:

1. Extract the file in `/opt/` (or whichever directory you find appropriate).
2. Create a desktop file at `/usr/share/applications/`
3. Create the respective executable at `/usr/bin/`.
4. Run STS.

## Sublime Text

As for the front-end code, Sublime Text is a well known code editor and it can suit your needs. To install it, you can go to https://www.sublimetext.com/3:

### Windows

Download the .exe.

### OS X

Download the .dmg.

Or:

### Ubuntu

`sudo add-apt-repository ppa:webupd8team/sublime-text-3`

`sudo apt-get update`

`sudo apt-get install sublime-text-installer`

## Visual Studio Code

Visual Studio Code has become a reliable alternative, and it's available for Windows, Linux and OS X . If you choose for this option:

https://code.visualstudio.com/

## Postman

Postman is available as a chrome's extension, making it even more simple to install. But if you do not have chrome or want to follow this way, Postman is also available as a native app for Windows, Linux and OS X:

https://www.getpostman.com/apps


