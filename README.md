

https://github.com/user-attachments/assets/0d89c538-5e5b-49f2-b3c8-aca4d8c29f77



# Digital Banking — Application Bancaire avec Agent IA

Application web de gestion de comptes bancaires développée avec **Spring Boot 3**, **Angular 17**, **Spring AI** et **Spring Security 6 (JWT)**.

## Auteur

**Ayamoudatir** — Projet de fin de module, rendu le 20 juin 2026.

## Démonstration

> Vidéo démo disponible dans ce repository.

## Description

L'application permet de :
- Gérer des **clients** bancaires
- Créer des **comptes courants** et des **comptes épargne**
- Effectuer des opérations de **DÉBIT** et **CRÉDIT**
- Effectuer des **virements** entre comptes
- Interagir avec un **assistant IA** (Spring AI + RAG + OpenAI)
- Sécuriser l'accès via **JWT / Spring Security**

## Architecture

```
Banking/
├── src/                        # Backend Spring Boot (port 8085)
│   └── main/java/
│       ├── entities/           # Client, BankAccount, CurrentAccount, SavingAccount
│       ├── repositories/       # JPA Repositories
│       ├── services/           # Logique métier
│       ├── web/                # REST Controllers
│       ├── security/           # JWT + Spring Security
│       └── ai/                 # Spring AI + RAG + Telegram
└── digital-banking-front/      # Frontend Angular (port 4200)
```

## Technologies

| Couche | Technologie |
|--------|------------|
| Backend | Spring Boot 3.4, Java 17 |
| Sécurité | Spring Security 6, JWT (OAuth2 Resource Server) |
| Base de données | H2 (in-memory), JPA/Hibernate |
| IA | Spring AI 1.0, OpenAI GPT-4o-mini, RAG |
| Bot | Telegram Bot API |
| Frontend | Angular 17 |
| API Docs | Swagger / OpenAPI 3 |

## Prérequis

- Java 17+
- Node.js 18+
- Maven (ou `./mvnw` inclus)
- Clé API OpenAI

## Démarrage

### Backend

```bash
# macOS/Linux
MAVEN_SKIP_RC=true JAVA_HOME=/path/to/java17 ./mvnw spring-boot:run

# Windows
.\mvnw.cmd spring-boot:run
```

### Frontend

```bash
cd digital-banking-front
npm install
ng serve
```

## URLs

| Service | URL |
|---------|-----|
| Application | http://localhost:4200 |
| API REST | http://localhost:8085 |
| Swagger UI | http://localhost:8085/swagger-ui/index.html |
| Console H2 | http://localhost:8085/h2-console |

**Console H2 :** JDBC URL `jdbc:h2:mem:banking`, user `sa`, mot de passe vide.

## Authentification

| Utilisateur | Mot de passe | Rôles |
|-------------|--------------|-------|
| `user1` | `12345` | USER (lecture seule) |
| `admin` | `12345` | USER + ADMIN (accès complet) |

## Modèle de données

```
Customer
  └── BankAccount (abstract)
        ├── CurrentAccount  (découvert autorisé)
        └── SavingAccount   (taux d'intérêt)
              └── AccountOperation (DEBIT / CREDIT)
```

## Fonctionnalité IA (Spring AI + RAG)

L'assistant IA répond aux questions sur la réglementation bancaire à partir d'un PDF indexé dans un vector store. Il est accessible via un bot Telegram.

**Configuration** (`application-local.properties`) :
```properties
spring.ai.openai.api-key=sk-proj-...
telegram.bot.token=...
telegram.bot.username=...
```
