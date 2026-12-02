# Giai đoạn 1: Build tệp JAR và tạo JRE 17 tối giản bằng jlink
FROM gradle:8.10.2-jdk17-alpine AS builder
WORKDIR /workspace

COPY build.gradle settings.gradle ./
COPY src ./src

RUN gradle bootJar --no-daemon

RUN jlink \
    --add-modules java.base,java.desktop,java.instrument,java.logging,java.management,java.naming,java.net.http,java.prefs,java.rmi,java.scripting,java.security.jgss,java.security.sasl,java.sql,java.transaction.xa,java.xml,jdk.crypto.ec,jdk.management,jdk.unsupported \
    --strip-debug \
    --no-man-pages \
    --no-header-files \
    --compress=2 \
    --output /custom-jre

# Giai đoạn 2: Chạy ứng dụng chỉ với JRE 17 tối giản và user thường shop
FROM alpine:3.20
WORKDIR /app

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
ENV JAVA_HOME=/opt/jre
ENV PATH="${JAVA_HOME}/bin:${PATH}"

RUN addgroup -S shop && adduser -S shop -G shop

COPY --from=builder /custom-jre /opt/jre
COPY --from=builder --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
