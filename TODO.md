## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* use pure kotlin
* use vavr
* use arrow
* Check structure of project. Clean up
* It is too havy, we have to remove nginx, cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react

## 2. Step - First Implementation
* Angular
  * Add registration
  * Add login
  * BDD tests : Playwright + Cucumber
  * RxJS
* React
  * Follow Angular
* BFF
* Swing client
  * Follow React
* Spring Cloud Config Server
  * Check is every microservice use Config server
* Spring Cloud Netflix Eureka
  * Check is every microservice use Eureca server
* Spring Authorization Server
  * Use Keycloak
  * Cache logout users in Redis
* Api Gateway
  * Convert http to grpc
  * Log everything to Kafka
  * Use Spring Cloud LoadBalancer
  * Use Spring Boot Resource Server
  * Use Spring Security
  * Use Spring Cloud Stream
  * Use Spring for GraphQL
* Audit Server - 8081
  * Spring Integration
  * Webflux
  * Kafka
  * Cassandra
  * Camel
* User service - 8082
  * Add Registration
* Drools - 8083
  * Spring Cloud Function
  * Drools with Spring Cloud Function
  * Drool cache rules in redis
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Kogito - 8084
  * flow, and when stop asking Drools
* Obs
  * Spring Cloud Sleuth, Micrometer Tracing

