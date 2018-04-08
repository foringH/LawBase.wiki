Steps:

1. gradlew clean, gradlew jar, gradlew build command in your local repository.
2. A jar file will be created in build/libs
3. Open SSH Cryptonaut
4. host: 139.162.18.76, port: 22, user: root, key: none; click Connect.
5. password: take it from server.txt in you local.
6. cd to /usr/src
7. Upload changed files. So it should be src folder and build.gradle
** Java application fill will be run on 80 port. So it must be freed. 

`**sudo kill $(sudo lsof -t -i:80)**`
* kill all java
8. /usr/src# ./gradlew clean, /usr/src# ./gradlew jar, /usr/src# ./gradlew build
*** put application.properties file with your .jar file.
9. cd to your jar file - /build/libs -  change read/write permission  - chmod a+rx application.jar
10. Check if the jar is executable or not. ./application.jar
11. Help can be found here - https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html
12. $ sudo ln -s /usr/src/build/libs/application.jar /etc/init.d/application
13. A service will be created on /etc/init.d naming application.
14. service application stop
15. systemctl daemon-reload
16. service application start