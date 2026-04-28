## 1. Step - Small Fix
* Remember - angular and kafka first
* One script to build typescript and kotlin
* Use signal for angular
* Use Angular Material for scss
* It is too havy, we have to remove nginx, cassandra, kafka and archive
* Use mongo, no cassandra
* Add kubernetes: kind + kubectl + helm


## 2. Step - First Implementation
* Integretion by gRPC
* Angular
  * BDD tests : Playwright + Cucumber
  * RxJS
* Camunda - flow, and when stop asking Drools
* Drools
  * Drools with Spring Cloud Function
  * Drool cache rules in redis
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Events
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
