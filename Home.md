# Darkhold
Darkhold is a self-hosted quiz portal, which mimics the fun-filled energetic quiz platform of `kahoot`. We are not related to Kahoot and not planning to steal their functionality, our intention is to provide a similar but limited set of features to the open source world.

# Features
Currently, any logged-in user can upload a set of questions in an excel sheet with a predefined format. Once the excel is uploaded, the logged-in user can create a challenge and wait for the participants to join. Once the participants joined via a quiz pin, the logged-in user can trigger the challenge and run the quiz. The logged-in user can also participate in the quiz and the quiz window will be similar to everyone. We extend the quiz for remote users as well (in the same network / or internet via https://ngrok.com/)

# Running the app in your dev environment
## Prerequisites 
* JDK 8+ (OpenJDK 16 is preferred, although it will work fine on other versions) 
* Java IDE of your choice ( my choice is Intellij IDEA community edition)
* Git (without this also it will work fine, as most of the IDEs support direct checkout)

### Steps for testing the Application
* From git-bash or IntelliJ IDEA, start up the spring boot app (`./build.sh clean bootRun`)
* We have a hsqldb that is inbuilt and in it
* The application will be up and running at http://localhost:8181/
* Try login with the following credentials Username: `admin12345`, password: `admin12345`. 
* Explore !!!

[Challenge Sample](https://github.com/surajcm/darkhold/blob/master/dev/darkhold_sample.xlsx)

# Running the app in Docker
* [Docker Usage](https://github.com/surajcm/darkhold/wiki/Docker)


# Technologies used
* Java 16
* spring-boot 2.4+
* Hibernate 5+
* Bootstrap 4.5
* Gradle 7+
* Nitrate NoSQL embedded DB
* HSQL Embedded DB 

