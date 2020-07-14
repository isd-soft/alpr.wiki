## Getting started:

These instructions are meant to guide you through the process of using and setting up the application, for easier and faster user experience.

This project was created using [IntelliJ IDEA](https://www.jetbrains.com/idea/), [PostgreSQL RDBMS](https://www.postgresql.org/), [NodeJS](https://nodejs.org/en/), [Android Studio](https://developer.android.com/studio), and [Angular CLI](https://angular.io/).

## General Requirements:

* [Java 8](https://www.oracle.com/java/technologies/jdk8-downloads.html)
* [Apache Maven](https://maven.apache.org/download.cgi)
* [PostgreSQL](https://www.postgresql.org/)
* [NodeJS](https://nodejs.org/en/)
* [Angular CLI](https://developer.android.com/studio)


## 1. Prepare the database:
   1. Install [PostgreSQL](https://www.postgresql.org/).
   2. Create a database named alprdb using the pgAdmin tool included with PostgreSQL. As an alternative, you can use [DBeaver](https://dbeaver.io/download/), which is a universal database tool for developers.

## 2. Run the Project:

   2.1.  Before running the project make sure to change the database configuration settings inside the application.properties located in 
       src/main/java/isd/resources/ with the correct data to match your properties.

       spring.datasource.url=jdbc:postgresql://localhost:5432/<your database name>
       spring.datasource.username= <your username>
       spring.datasource.password= <your password>

       For example:
       spring.datasource.url=jdbc:postgresql://localhost:5432/alprdb
       spring.datasource.username=postgres
       spring.datasource.password=admin

   2.2.  Run the project inside IntelliJ Idea:

   -      Start the server-side application:       
          Open the "alpr-server" project inside IntelliJ Idea, and wait for Maven to download all dependencies.
          Make sure you set the correct database configuration settings inside the application.properties file, as mentioned above.
          If this is your first run of the application, change the settings of the spring.jpa.hibernate.ddl-auto inside appication.properties to create- 
             drop, and change it back to auto after the first run of the application.
          To start the application, while inside the code repository, you can use maven: mvn spring-boot:run.
          Open your web browser and type in the address bar: http://localhost:8080/swagger-ui.html so you can see the available REST resources to 
          test out, then using Postman or something similar send some requests for testing and data manipulation.

 -        Start the web-side application:
          Inside the Terminal, use the "ng serve" command to start the web-side front end application.
          Open your web browser and type in the address bar http://localhost:4200/register to create a user, or go to 
          http://localhost:4200/login to log in as an administrator using the email admin@gmail.com, and password admin.
          From there, you can explore and test the different endpoints and features available.

(Optional) If you want to test the Android side application, make sure you have Android Studio installed. Open the alpr-mobile project inside Android Studio. Make sure to connect your Android device to the workstation, and give the appropriate permissions: <a href="https://javatutorial.net/connect-android-device-android-studio">link</a>.


Alternatively, you can emulate a device, using the device manager inside Android Studio. 
Once the app is open, you can use the app to take pictures of car plates, scan them, and test the functionalities of the android side mobile 
app. [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html).
          
For a better understanding of the available endpoints, and the available operations, after starting the alpr-server application you can navigate to [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html), and see all the available operations. For the operations available only for the administrator, get the authorization token, and include it into  the authorize header field (don't forget to add Bearer in front, for example: "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbkBtIsImV4cCI6MTU5NDczODU3MywiaWF0IjoxNTk0NzMxMzczKnN9SQq-IpefiMKRw2dSKySw1A")

##    Deployment:
      Go to Intellij
      Open the terminal.
      Type in mvn clean install
      Check the location shown by maven where the .war file appeared.

 





