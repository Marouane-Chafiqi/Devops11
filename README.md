# Lab 11 Git : Containerisation d'une application Spring Boot avec Docker

Dépôt : `https://github.com/lahsainiyassine/lab11-git`

Application Spring Boot (`HelloController` exposant `/hello` et `/greet` avec `${GREETING:Bonjour}`), packagée en JAR exécutable et containerisée via un `Dockerfile` multi-stage (`maven:3.9-eclipse-temurin-17` → `eclipse-temurin:17-jre-alpine`) et `.dockerignore`.

## Commandes principales

```bash
.\mvnw.cmd clean package
java -jar target\demo-0.0.1-SNAPSHOT.jar --GREETING=Salut
docker build -t spring-boot-demo:2.0 .
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="01-maven-package-et-tests" src="https://github.com/user-attachments/assets/fe78574b-3769-45cc-9375-487d4ab7327d" />
<img width="983" height="399" alt="03-dockerfile-multistage" src="https://github.com/user-attachments/assets/88f19200-4a4f-4079-8dea-cd87c1ea183c" />
<img width="1280" height="800" alt="02-endpoints-hello-et-greet-live" src="https://github.com/user-attachments/assets/3bd2643d-8f75-401f-8089-c57d0fc9c281" />
