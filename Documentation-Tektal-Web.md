# TEKTAL WEB — FRONTEND DOCUMENTATION (MVP)

---

## 1. Introduction

Tektal Web est l’interface frontend de l’application Tektal.

Elle permet aux utilisateurs d’interagir avec la plateforme via une interface web, notamment pour :

* naviguer dans l’application
* créer et consulter des chemins (paths)
* gérer leur profil
* interagir avec les contenus vidéo

---

## 2. Objectif du Frontend

Le frontend a pour rôle de :

* Fournir une interface utilisateur intuitive
* Gérer la navigation entre les pages
* Préparer l’intégration avec le backend
* Structurer les données côté client

---

## 3. Stack technique

* React.js (Vite)
* React Router DOM
* Axios
* TailwindCSS
* Context API / Store

---

## 4. Architecture du projet

Le projet suit une architecture modulaire et scalable.

```bash id="pl8f9a"
src/
├── assets/
├── components/
├── config/
├── context/
├── pages/
│   ├── auth/
│   └── dashboard/
├── routes/
├── services/
├── store/
└── styles/
```

---

## 5. Organisation des modules

### 5.1 Pages

#### Auth (`pages/auth`)

* Welcome
* Login
* Signup
* ForgotPassword

#### Dashboard (`pages/dashboard`)

* Accueil
* Ajouter
* Favoris
* MesChemins
* Recherche
* Profil
* EditProfil
* Parametres
* PathConfirmation
* StepCreation
* VideoPlayer
* VideoUpload

---

### 5.2 Components

Composants réutilisables utilisés dans plusieurs pages :

* Navbar
* Cards
* Forms
* Buttons
* Modals

---

### 5.3 Services

Gestion des appels API via Axios :

* Configuration centralisée
* Base URL dynamique
* Préparation pour intégration JWT

---

### 5.4 Routing

Le routing est centralisé dans :

```bash id="r8c2l1"
src/routes/AppRoutes.jsx
```

#### Types de routes :

* Routes publiques (auth)
* Routes dashboard
* Route fallback (`*`)

---

## 6. Gestion des routes

### Routes publiques

* `/`
* `/login`
* `/signup`
* `/forgot-password`

---

### Routes principales

* `/home`
* `/ajouter`
* `/favoris`
* `/mes-chemins`
* `/recherche`
* `/profil`
* `/edit-profil`
* `/parametres`

---

### Création de chemin

* `/create-path`
* `/step-creation`
* `/confirmation`

---

### Vidéo

* `/video-player`
* `/video-upload`

---

## 7. Gestion des API

Les appels API sont centralisés dans :

```bash id="w2k9ps"
src/services/api.js
```

### Rôle :

* Centraliser les requêtes HTTP
* Gérer la base URL
* Préparer l’ajout du token

---

### Exemple :

```
import axios from "axios"

const API = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
})

export default API
```

---

## 8. Variables d’environnement

Le projet utilise un fichier `.env` :

```env id="j9v3xt"
VITE_API_URL=http://localhost:8000/api
```

---

## 9. Intégration avec le Backend

Le frontend est conçu pour fonctionner avec une API Django REST.

 Les endpoints backend sont déjà documentés dans le projet backend.

### À faire :

* connecter les endpoints via Axios
* gérer les réponses API
* gérer les erreurs

---

## 10. Gestion de l’authentification (à implémenter)

Prévu :

* Authentification Djoser
* Stockage du token (localStorage ou autre)
* Protected Routes
* Gestion des rôles :

  * utilisateur
  * admin
  * établissement

---

## 11. Architecture de l’état

Le projet utilise :

* Context API
* Store (si nécessaire)

Objectif :

* centraliser les données utilisateur
* gérer l’état global

---

## 12. État actuel du projet

* UI complète ✔️
* Navigation fonctionnelle ✔️
* Structure scalable ✔️
* API non connectée ❌
* Auth non implémentée ❌

---

## 13. Améliorations futures

* Connexion au backend
* Gestion JWT
* Interceptors Axios
* Protection des routes
* Optimisation UX/UI
* Gestion des erreurs

---

## 14. Bonnes pratiques

* Séparation des responsabilités
* Code modulaire
* Réutilisation des composants
* Structure claire et maintenable

---
