FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

COPY SimpleSensor-1.0.jar app.jar

RUN adduser -D appuser && chown appuser:appuser app.jar

USER appuser

EXPOSE 8081

CMD ["java", "-jar", "app.jar"]
