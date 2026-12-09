FROM maven:3.10.2-eclipse-temurin-25
EXPOSE 8080
#creates/app dir and switch to /app directory
WORKDIR /app
COPY pom.xml ./
COPY src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar
ENV CART_ENDPOINT="cart:8080"
ENV DB_HOST="mysql"
ENV DB_USER="shipping"
ENV DB_PASSWORD="RoboShop@1"
CMD ["java", "-jar", "shipping.jar"]