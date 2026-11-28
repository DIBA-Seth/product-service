# Product Service — API REST avec Spring Boot

API REST de gestion de produits (**CRUD**, pagination et recherche) développée dans le cadre du **TP2 — Les webservices REST** (Licence Informatique 3ᵉ année) avec **Java 25**, **Spring Boot 4.1.2**, **Spring Data JPA** et **PostgreSQL**[cite: 3, 4, 9, 10].

### Arborescence du projet

![Arborescence du projet](Arborescence%20du%20projet)[cite: 82, 96]

## Architecture en couches

L'application suit une architecture en couches séparées sous le package `ga.esiitech.productservice`[cite: 82] :

* **`controller` (`ProductRestController`)** : réception des requêtes HTTP, validation des entrées (`@Valid`) et retour des réponses (`ResponseEntity`)[cite: 10, 49, 50, 82]
* **`service` / `service.implementation` (`ProductService`, `ProductServiceImpl`)** : règles métier, pagination, recherche et levée de `ResourceNotFoundException` si l'identifiant n'existe pas[cite: 10, 41, 44, 82]
* **`repository` (`ProductRepository`)** : accès aux données via `JpaRepository<Product, Long>` et requête JPQL (`search`)[cite: 10, 36, 82]
* **`mapper` (`ProductMapperComponent`)** : conversion entre l'entité `Product` et les DTO (`ProductRequestDTO`, `ProductResponseDTO`, `PageDTO`)[cite: 10, 31, 82]
* **`entity` (`Product`)** : entité JPA mappée sur la table `product`[cite: 10, 20, 82]
* **`dto` (`ProductRequestDTO`, `ProductResponseDTO`, `PageDTO`)** : objets de transfert de données et contraintes de validation[cite: 10, 26, 27, 82]
* **`exception` (`ResourceNotFoundException`, `GlobalExceptionHandler`)** : gestion centralisée des erreurs (`404` et `400`) au format normalisé `ProblemDetail` (RFC 9457)[cite: 10, 54, 55, 82]

## Prérequis et configuration

* **JDK** : 25[cite: 9]
* **Spring Boot** : 4.1.2 (Maven)[cite: 9, 10]
* **PostgreSQL** : 14 ou supérieur (base `produits_bd` créée via `CREATE DATABASE produits_bd;`)[cite: 9, 10]
* **Outils de test** : Postman, `curl` ou Swagger UI[cite: 4, 59]

Configuration principale dans `src/main/resources/application.properties`[cite: 15] :

```properties
spring.application.name=products-service
spring.datasource.url=jdbc:postgresql://localhost:5432/produits_bd
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```[cite: 15]

## Démarrage

Lancer l'application depuis IntelliJ (`ProductServiceApplication`) ou en ligne de commande[cite: 59, 82] :

```bash
./mvnw spring-boot:run
