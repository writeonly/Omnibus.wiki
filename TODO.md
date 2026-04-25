## 1. Step - Small Fix
* Remember - angular and kafka first
* Generate file with Architecture - table with name of module, description and all technologies
* Move all typescript subproject to one folder
* Add linters and formaters for TypeScript (Prettier + ESLint) and Kotlin (Spotless), Detekt
* One script to build typescript and kotlin
* Try run everything

## 2. Step - First Implementation
* Add kubernetes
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
