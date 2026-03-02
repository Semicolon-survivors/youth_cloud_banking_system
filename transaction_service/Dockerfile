# transaction-service/Dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /app

# Copy pre-built JAR from host
COPY target/*.jar app.jar

EXPOSE 8084

ENTRYPOINT ["java", "-jar", "app.jar"]