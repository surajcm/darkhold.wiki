# darkhold
Darkhold is a self-hosted quiz portal, which mimics the fun-filled energetic quiz platform of `kahoot`. We are not related to kahoot and not planning to steal their functionality, our intention is to provide a similar but limited set of features to the opensource world.

# Features
Currently, any logged-in user can upload a set of questions in an excel sheet with a predefined format. Once the excel is uploaded, the logged-in user can create a challenge and wait for the participants to join. Once the participants joined via a quiz pin, the logged-in user can trigger the challenge and run the quiz. The logged-in user can also participate in the quiz and the quiz window will be similar to everyone. We extend the quiz for remote users as well (in the same network / or internet via https://ngrok.com/)

# Contribute/try out in dev mode: set up the following apps in your dev environment
* JDK 13 (e.g. Oracle's, OpenJDK, or any other distribution) 
* Java IDE of your choice
* Git (without this also it will work fine, as IntelliJ & Eclipse support checkout from the IDE itself)

# Steps for testing the Application
* Install the jdk
* From git-bash or IntelliJ IDEA, start up the spring boot app (`./build.sh clean bootRun`)
* hsql db is inbuilt and can help work the app in demo mode, we can change the configurations when the product is ready to ship.
* If an external database is used, restore the database file from the code ( a file named data.sql is available at src/main/resources/ directory)
* Start the server
* The application will be up and running in http://localhost:8181/
* Try login with the following credentials Username: `admin12345`, password: `admin12345`. Explore !!!

# Technologies used
* Java 13
* spring-boot 2.2+
* Hibernate 5+
* Bootstrap 4
* Gradle 6+

