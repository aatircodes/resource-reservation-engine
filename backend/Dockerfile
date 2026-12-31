# ---- Build stage ----
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

COPY pom.xml .
COPY settings.xml /tmp/maven-settings.xml

RUN mvn -s /tmp/maven-settings.xml dependency:go-offline -B

COPY src src

RUN mvn -s /tmp/maven-settings.xml clean package -DskipTests -B

# ---- Runtime stage ----
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]