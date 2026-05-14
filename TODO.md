## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* Rewrite workflow-engine to Kogito
* Check structure of project. Clean up
* It is too havy, we have to remove nginx, cassandra, kafka and archive
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react
* Spring Cloud Config Server
* Spring Cloud Bus
* Spring Cloud LoadBalancer
* Spring Cloud Sleuth, Micrometer Tracing
* Spring Cloud Stream
* Spring Cloud Function
* Spring Cloud Kubernetes

## 2. Step - First Implementation
* Accounts
  * Add sign up and sign in
  * Check history of user
  * Use JWT
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* BFF
  * Convert http to grpc
* Swing client
* Spring Cloud Config Server
  * Spring Cloud Bus
* Api Gateway
  * Use Spring Security
  * Use Spring Authorization Server
  * Use Spring Cloud LoadBalancer
* Drools - 8081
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
