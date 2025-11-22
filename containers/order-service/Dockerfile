# Stage 1: Build application
FROM maven:3.9-eclipse-temurin-17-alpine AS builder
WORKDIR /build
COPY ../../order-service/pom.xml .
RUN mvn dependency:go-offline -B
COPY ../../order-service/src ./src
RUN mvn clean package -DskipTests && \
    rm -rf /root/.m2/repository

# Stage 2: Production runtime
FROM eclipse-temurin:17-jre-alpine AS production
WORKDIR /app

# Copy only the built jar
COPY --from=builder /build/target/*.jar app.jar

# Create non-root user
RUN addgroup -g 1001 -S spring && \
    adduser -S spring -u 1001 && \
    chown -R spring:spring /app

# Switch to non-root user
USER spring

# Expose application port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/orders || exit 1

# JVM options for container environment
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:+UseG1GC -XX:+UseStringDeduplication"

# Start application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
