FROM registry.access.redhat.com/ubi9/openjdk-21:1.18 AS build

WORKDIR /usr/src/app

USER root

RUN microdnf install -y tar gzip findutils && microdnf clean all

COPY --chown=1001:0 . .

#RUN chmod +x mvnw

RUN ./mvnw -B clean package -DskipTests

FROM registry.access.redhat.com/ubi9/openjdk-21-runtime:latest

WORKDIR /work/

COPY --from=build /usr/src/app/target/quarkus-app/ /work/

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/work/quarkus-run.jar"]
