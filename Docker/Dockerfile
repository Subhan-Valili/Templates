FROM amazoncorretto:17-alpine
WORKDIR /app
# İstənilən jar faylını tapıb app.jar kimi kopyalayır
COPY build/libs/*.jar app.jar 
# * = jar filenin adi
ENTRYPOINT ["java", "-jar", "app.jar"]