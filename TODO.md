## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* use pure kotlin
* use vavr
* use arrow
* Check structure of project. Clean up
* It is too havy, we have to remove nginx, cassandra
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react

## 2. Step - First Implementation
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* React
* BFF
* Spring Cloud Config Server
  * Use RabbitMQ
  * Use Spring Cloud Bus
  * It is alternative for Consul and Spring Cloud Kubernetes
* Swing client
* Spring Cloud Netflix Eureka
  * Eureka vs Spring Cloud Gateway discovery
* Spring Authorization Server
  * Use Posgres
  * Use Redis
  * It is alternative for Keycloak
* Api Gateway
  * Convert http to grpc
  * Convert gRPC to Stream
  * Use Spring Cloud LoadBalancer
  * Use Spring Boot Resource Server
  * Use Spring Security
  * Use Spring Cloud Stream
  * Use Kafka
  * Use Spring for GraphQL
* Audit service
* User service
* Drools - 8081
  * Spring Cloud Function
  * Drools with Spring Cloud Function
  * Drool cache rules in redis
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Kogito - 8082
  * flow, and when stop asking Drools
* Event archiver - 8083
  * Spring Integration
  * Webflux
  * Kafka
  * Cassandra
  * Camel
* Obs
  * Spring Cloud Sleuth, Micrometer Tracing

