FROM eclipse-temurin:17-jre

WORKDIR /dns_app/AS

COPY AS-1.0-SNAPSHOT.jar AS-1.0-SNAPSHOT.jar

EXPOSE 53533/udp

ENTRYPOINT ["java", "-jar", "/dns_app/AS/AS-1.0-SNAPSHOT.jar"]