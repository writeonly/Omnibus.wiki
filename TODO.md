## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* Rewrite workflow-engine to Kogito
* Check structure of project. Clean up
* It is too havy, we have to remove nginx, cassandra, kafka and archive
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react
* Spring Cloud Sleuth, Micrometer Tracing
* Spring Cloud Stream
* Spring Cloud Kubernetes
* Spring Boot Resource Server

## 2. Step - First Implementation
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* BFF
  * Convert http to grpc
* Swing client
* Spring Cloud Config Server
  * Spring Cloud Bus
* Spring Authorization Server
  * Add sign up and sign in
  * Check history of user
  * Use JWT
* Api Gateway
  * Use Spring Cloud LoadBalancer
  * Use Spring Security
  * Use Spring Authorization Server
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

## 3. Step - dynamic rules
* Angular 
  * Authentication
  * admin
  * Users
* Drools 
  * Drools read rules from database
  * Import rules by Liquidbase 
