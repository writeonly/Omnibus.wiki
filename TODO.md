## 1. Step - Small Fix
* Remember - Spring Cloud, Angular, Kafka first
* Check structure of project. Clean up
* 8180 for keycloak
* Lombok
* Spring Cloud Config Server
* One script to build typescript and kotlin
* It is too havy, we have to remove nginx, cassandra, kafka and archive
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm
* Add next.js for react
* Add Spring Boot Actuator
* Check all ports. What is the most important? What shoud be in which port?
* Spring Cloud Gateway
* Spring Cloud LoadBalancer
* Spring Cloud Config Server
* Spring Cloud Sleuth
* Spring Cloud Stream
* Spring Cloud Function
* Spring Cloud Kubernetes
* Spring Cloud Bus


## 2. Step - First Implementation
* Accounts
  * Add sign up and sign in
  * Check history of user
  * Use JWT
  * Use Spring Security
  * Use Spring Authorization Server
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* Event archiver - 8081
  * Webflux
  * Kafka
  * Cassandra
  * Camel
* DMN - 8082
  * Drools with Spring Cloud Function
  * Drool cache rules in redis
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Camunda - 80823
  * flow, and when stop asking Drools
* BPM


## 3. Step - dynamic rules
* Angular 
  * Authentication
  * admin
  * Users
* Drools 
  * Drools read rules from database
  * Import rules by Liquidbase 
