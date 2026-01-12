# build stage
FROM eclipse-temurin:17-jdk-jammy AS builder
WORKDIR /app
COPY . .

ENV GRADLE_OPTS="-Dorg.gradle.daemon=false -Dorg.gradle.jvmargs=-Xmx1g -Dfile.encoding=UTF-8"
ENV _JAVA_OPTIONS="-XX:TieredStopAtLevel=1 -Xmx1g"

RUN ./gradlew clean build --no-daemon -Dorg.gradle.daemon=false -x test

# run stage
FROM eclipse-temurin:17-jre-jammy AS runner
ENV PROFILE "dev"
ENV MYSQL_HOST "localhost"
ENV DB_USERNAME "user"
ENV DB_PASSWORD "password"
ENV DB_NAME "library"
ENV REDIS_HOST "localhost"
ENV REDIS_PORT "6379"

EXPOSE 8080

WORKDIR /app
COPY --from=builder /app/build/libs/*.jar ./app.jar
COPY --from=builder /app/deploy/start-server.sh ./start-server.sh
RUN chmod +x /app/start-server.sh

ENTRYPOINT /app/start-server.sh
