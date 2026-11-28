# Product Service

API REST de gestion de produits (CRUD, pagination et recherche) développée avec Spring Boot et PostgreSQL.

### Arborescence du projet

Organisation des packages et fichiers du projet `product-service`.

![Arborescence du projet](Arborescence%20du%20projet)

### 1. Création d'un produit

Création d'un produit via `POST /api/v1/products` (statut `201 Created`).

![Création d'un produit](Cr%C3%A9ation%20d%27un%20produit)

### 2. Validation des données invalides

Rejet d'un produit avec nom vide et prix nul via `POST /api/v1/products` (statut `400 Bad Request`).

![Validation des données invalides](Validation%20des%20donn%C3%A9es%20invalides)

### 3. Lecture d'un produit inexistant

Demande d'un identifiant absent via `GET /api/v1/products/999` (statut `404 Not Found`).

![Lecture d'un produit inexistant](Lecture%20d%27un%20produit%20inexistant)

### 4. Lecture d'un produit par identifiant

Récupération d'un produit existant via `GET /api/v1/products/1` (statut `200 OK`).

![Lecture d'un produit par identifiant](Lecture%20d%27un%20produit%20par%20identifiant)

### 5. Modification d'un produit

Mise à jour d'un produit existant via `PUT /api/v1/products/1` (statut `200 OK`).

![Modification d'un produit](Modification%20d%27un%20produit)

### 6. Création du deuxième produit

Création du deuxième produit via `POST /api/v1/products` (statut `201 Created`).

![Création du deuxième produit](Cr%C3%A9ation%20du%20deuxi%C3%A8me%20produit)

### 7. Création du troisième produit

Création du troisième produit via `POST /api/v1/products` (statut `201 Created`).

![Création du troisième produit](Cr%C3%A9ation%20du%20troisi%C3%A8me%20produit)

### 8. Pagination — Page 1

Lecture de la première page via `GET /api/v1/products?page=0&size=2` (statut `200 OK`).

![Pagination — Page 1](Pagination%20%E2%80%94%20Page%201)

### 9. Pagination — Page 2

Lecture de la deuxième page via `GET /api/v1/products?page=1&size=2` (statut `200 OK`).

![Pagination — Page 2](Pagination%20%E2%80%94%20Page%202)

### 10. Recherche par mot-clé

Recherche de produits par mot-clé via `GET /api/v1/products/search?keyword=clavier` (statut `200 OK`).

![Recherche par mot-clé](Recherche%20par%20mot-cl%C3%A9)
