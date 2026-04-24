## 1. Step - Small Fix
* Remember - angular and kafka first
* Generate file with Architecture - table with name of module, description and all technologies
* Move all typescript subproject to one folder
* Add linters and formaters for TypeScript (Prettier + ESLint) and Kotlin (Spotless), Detekt
* One script to build typescript and kotlin
* Try run everything

## 2. Step - First Implementation
* Integretion by gRPC
* Angular
  * Authentication
  * RxJS
  * BDD tests : Playwright + Cucumber
* Camunda - flow, and when stop asking Drools
* Drools
  * Drools with Spring Cloud Function
  * Drools read rules from database
  * Drool cache rules in redis
  * Import rules by Liquidbase 
  * Stream process. Drools should generate next bid which are pushed to frontend
  * Drools should use rabbit to send generated bid
* Events
  * Webflux
  * Kafka
  * Cassandra
  * Camel  

## 3. Spep - dynamic rules
* Angular 
 * admin
 * Users
* Drools 
  * Drools read rules from database
