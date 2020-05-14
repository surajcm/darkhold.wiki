# darkhold
Darkhold is a self-hosted quiz portal, which mimics the fun-filled energetic quiz platform of `kahoot`. We are not related to kahoot and not planning to steal their functionality, our intention is to provide a similar but limited set of features to the opensource world.

# Features
Currently, any logged-in user can upload a set of questions in an excel sheet with a predefined format. Once the excel is uploaded, the logged-in user can create a challenge and wait for the participants to join. Once the participants joined via a quiz pin, the logged-in user can trigger the challenge and run the quiz. The logged-in user can also participate in the quiz and the quiz window will be similar to everyone. We extend the quiz for remote users as well (in the same network / or internet via https://ngrok.com/)

# Running the app in your dev environment
## Prerequisites 
* JDK 8+ (OpenJDK 13 is prefered, although it will work fine on other versions) 
* Java IDE of your choice ( my choice is Intellij IDEA community edition)
* Git (without this also it will work fine, as most of the IDEs support direct checkout)

# Steps for testing the Application
* From git-bash or IntelliJ IDEA, start up the spring boot app (`./build.sh clean bootRun`)
* We have a hsql db is inbuilt and in it we enabled the widget view, so when the server starts up, a swing app (hsql interactive gui) will open up.
* The application will be up and running in http://localhost:8181/
* Try login with the following credentials Username: `admin12345`, password: `admin12345`. 
* Explore !!!

# Technologies used
* Java 13
* spring-boot 2.2+
* Hibernate 5+
* Bootstrap 4.5
* Gradle 6+
* Nitrate NoSQL embedded DB
* HSQL Embedded DB 

