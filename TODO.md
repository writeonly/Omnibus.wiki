## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* Check structure of project. Clean up
* It is too havy, we have to remove nginx, cassandra
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react

## 2. Step - First Implementation
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* BFF
  * Convert http to grpc
* Swing client
* Spring Cloud Config Server
  * Spring Cloud Bus
  * Spring Cloud Kubernetes
  * Use Kafka
* Spring Authorization Server
  * Use Posgres
  * Use Redis
  * Add sign up and sign in
  * Check history of user
  * Use JWT
* Api Gateway
  * Use Spring Cloud LoadBalancer
  * Spring Boot Resource Server
  * Use Spring Security
  * Spring Cloud Stream
* Drools - 8081
  * Spring Cloud Function
  * Drools with Spring Cloud Function
  * Drool cache rules in redis
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Kogito - 8082
  * flow, and when stop asking Drools
* Event archiver - 8083
  * Webflux
  * Kafka
  * Cassandra
  * Camel
* Obs
  * Spring Cloud Sleuth, Micrometer Tracing

## 3. Step - dynamic rules
* Angular 
  * Authentication
  * admin
  * Users
* Drools 
  * Drools read rules from database
  * Import rules by Liquidbase 
