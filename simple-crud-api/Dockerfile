FROM eclipse-temurin:11-jdk AS build

WORKDIR /app

ENV GRADLE_HOME=/opt/gradle/gradle-6.4.1
ENV PATH="${GRADLE_HOME}/bin:${PATH}"
ENV GRADLE_OPTS="-Djava.net.preferIPv4Stack=true -Dorg.gradle.jvmargs=-Xmx512m"

RUN apt-get update && apt-get install -y curl unzip \
    && rm -rf /var/lib/apt/lists/*

RUN curl -4 -fL --retry 5 --connect-timeout 60 \
    --max-time 900 \
    https://downloads.gradle.org/distributions/gradle-6.4.1-bin.zip \
    -o /tmp/gradle.zip \
    && unzip -q /tmp/gradle.zip -d /opt/gradle \
    && rm /tmp/gradle.zip

COPY . .

RUN gradle bootJar --no-daemon --max-workers=2 -x test

FROM eclipse-temurin:11-jre

WORKDIR /app

COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
