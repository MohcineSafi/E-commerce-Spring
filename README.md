# 📦 E-commerce Spring Boot & React

Application e-commerce full stack développée avec :

- 🔙 Backend : Spring Boot (Java)
- 🔜 Frontend : React.js
- 🗄️ Base de données : MySQL

---

## 🚀 Installation

### 1. Cloner le projet

```bash
git clone https://github.com/MohcineSafi/E-commerce-Spring.git
cd E-commerce-Spring
```

---

### 2. Installation Backend

```bash
cd backend
./mvnw clean install
```

➡️ Windows :

```bash
mvnw.cmd clean install
```

---

### 3. Installation Frontend

```bash
cd react
npm install
```

---

## ⚙️ Configuration

### 🔙 Backend (Spring Boot)

Modifier le fichier :

```
backend/src/main/resources/application.properties
```

Exemple de configuration :

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 🔜 Frontend (React)

Modifier :

```
react/src/service/ApiService.js
```

```javascript
const BASE_URL = "http://localhost:8080/api";
```

---

## ▶️ Lancement du projet

### 1. Démarrer le Backend

```bash
cd backend
./mvnw spring-boot:run
```

➡️ Windows :

```bash
mvnw.cmd spring-boot:run
```

📍 Backend disponible sur :

```
http://localhost:8080
```

---

### 2. Démarrer le Frontend

```bash
cd react
npm start
```

📍 Frontend disponible sur :

```
http://localhost:3000
```

---

## 📁 Structure du projet

```
backend/   → API REST Spring Boot
react/     → Application React (UI)
```

---

## 🔐 Fonctionnalités

- Authentification (Login / Register)
- Gestion des produits
- Gestion des catégories
- Panier (Cart)
- Commandes (Orders)
- Interface Admin

➡️ Ces fonctionnalités sont classiques dans les projets e-commerce Spring Boot (users, produits, commandes, sécurité) ([GitHub][1])

---

## 🛠️ Technologies utilisées

### Backend

- Java
- Spring Boot
- Spring Data JPA
- Spring Security
- Hibernate

### Frontend

- React.js
- Axios
- Context API

---

## 📌 Remarques

- Assure-toi que MySQL est lancé
- Vérifie les ports (8080 / 3000)
- Adapter les configs selon ton environnement
