### If a developer wants to use different properties file for the project, this guide is for that.

1. Create a properties file named 'application-farin.properties' in your project's src/main/resources folder.
2. Type the properties you want to use while running the project. I needed to setup the following properties:
````
#core
server.port=9090

#logging.level.org.springframework.web=DEBUG
logging.file=e:/logs/lawbase.log
spring.thymeleaf.cache=false

spring.data.mongodb.database=lawbase
spring.data.mongodb.authentication-database=admin
spring.data.mongodb.username=root3
spring.data.mongodb.password=test

upload.folder=E:/testLawbase
media.relative.url=/testLawbase

spring.http.multipart.maxFileSize=30MB
spring.http.multipart.maxRequestSize=30MB
````
3. Save the file.
4. In build.gradle file add the following lines:
````
task farinRun <<{
    bootRun { systemProperty "spring.profiles.active", "farin" }
}

farinRun.finalizedBy bootRun
````
5. Run the gradle project (with your specific properties) from command prompt with the following command. 
````
gradlew farinRun
````
This will run the project with your specific properties mentioned in the newly created file.