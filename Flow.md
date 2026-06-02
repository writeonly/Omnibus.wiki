## 2. Step - big fix

- add mono folder in api for client, api and modulith

### React Vite
* Add registration flow: Client -> frontend-react-vite -> http -> bff-nest -> http -> mono/api-gateway -> http -> mono/modulith -> gRPC -> UserService -> Postgre -> Outbox -> bus (RabbitMQ or Kafka) -> module/auth-service -> Spring Cloud Function -> Keycloak
* Add Login flow: Client -> frontend-react-vite -> http -> bff-nest -> http -> module/auth-service -> Keycloak -> JWT
* Add Logout flow: Client -> frontend-react-vite -> http -> bff-nest -> http -> module/auth-service -> Keycloak logout + blacklist (with Redis)

### Angular
* Add registration flow: Client -> frontend-angular -> http -> BFF -> http -> mono/api-gateway -> http -> mono/modulith -> gRPC -> UserService -> Postgre -> Outbox -> bus (RabbitMQ or Kafka) -> module/auth-service -> Spring Cloud Function -> Keycloak
* Add Login flow: Client -> frontend-angular -> http -> bff-nest -> http -> module/auth-service -> Keycloak -> JWT
* Add Logout flow: Client -> frontend-angular -> http -> bff-nest -> http -> module/auth-service -> Keycloak logout + blacklist (with Redis)

### Playwright
Tests for:

* Registration flow: Client -> frontend-react-next (frontend part) -> http -> frontend-react-next (bff part) -> http -> mono/api-gateway -> http -> mono/modulith -> gRPC -> UserService -> Postgre -> Outbox -> bus (RabbitMQ or Kafka, it shoud work with both) -> module/auth-service -> Spring Cloud Function -> Keycloak
* Login flow: Client -> frontend-react-next (frontend part) -> tRPC -> frontend-react-next (bff part) -> http -> module/auth-service -> Keycloak -> JWT
* Logout flow: Client -> frontend-react-next (frontend part) -> tRPC -> frontend-react-next (bff part) -> http -> module/auth-service -> Keycloak logout + blacklist (with Redis)

### Follow
* Clean up documentation
* nest.js only for production. 
* Only Api-Gateway and Auth-Server have Rest API. The rest Kotlin microservices use gRPC for busines traffic, http only for diagnostic (actuator),  Nest.js should not use grpc
* Update documentation. Prefer small README.md in every module then one big on root folder or docs folder
* All Kotlin microservices shoud use Config Server
* All Kotlin microservices shoud use Eureca Server
* healthcheck for all sevices
* Add smoke tests Playwright + Cucumber
* Diffrent config for server config locally and in dockers