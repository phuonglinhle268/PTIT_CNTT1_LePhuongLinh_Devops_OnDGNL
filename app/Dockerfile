# Stage 1: Build JAR using Gradle and JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /workspace

COPY build.gradle settings.gradle ./
COPY src ./src

RUN gradle bootJar --no-daemon

# Stage 2: Minimal runtime image with JRE 17 only and non-root user
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=build --chown=appuser:appgroup /workspace/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER appuser

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
