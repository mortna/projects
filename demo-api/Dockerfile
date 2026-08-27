# 1. ビルド環境（Mavenを使ってJavaをビルドする）
FROM maven:3.10.0-eclipse-temurin-25 AS build
COPY . .
RUN mvn clean package -DskipTests

# 2. 実行環境（ビルドした成果物だけを動かすので軽量）
FROM eclipse-temurin:25-jdk-jammy
COPY --from=build /target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app.jar"]