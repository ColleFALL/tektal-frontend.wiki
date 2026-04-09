#  TEKTAL — BACKEND DOCUMENTATION (MVP)

## 1. Introduction

Tektal  est une application permettant aux utilisateurs (principalement des étudiants) de créer, partager et suivre des chemins visuels (vidéo + étapes) afin d’atteindre une destination facilement.

Ce document décrit le backend du MVP, son architecture, ses endpoints et son fonctionnement.
________________________________****________________________________

## 2. Objectif du MVP

Le MVP permet de :

- Créer un chemin avec vidéo et étapes
- Consulter un feed de chemins
- Suivre un chemin étape par étape
- Partager un chemin via lien
- Gérer des chemins officiels
- Authentifier les utilisateurs

_________________________****_________________________

## 3. Stack technique

- Framework : Django
- API : Django REST Framework
- Base de données : PostgreSQL
- Authentification : Djoser
- Tokens : JWT (SimpleJWT)
- Stockage média : Cloud (ex: Cloudinary)

_____________________________****_____________________________

## 4. Architecture du projet

Le backend est structuré en modules :

### 4.1 Users
Gestion des comptes :
- Inscription
- Connexion
- Activation email
- Gestion des rôles

### 4.2 Paths
Fonctionnalités principales :
- Création de chemins
- Gestion des étapes
- GPS (début / fin)
- Favoris
- Partage

### 4.3 Admin Panel
- Gestion des utilisateurs
- Modération des chemins
- Attribution du badge officiel

______________________________****______________________________

## 5. URL principales

### Base
GET /
Retour :
{
  "success": true,
  "message": "TEKTAL API is running"
}

__________________________****__________________________

## 6. Authentification

Système basé sur Djoser + JWT.

### Flux :

1. L’utilisateur s’inscrit
2. Reçoit un email avec lien d’activation
3. Active son compte via token
4. Se connecte
5. Reçoit un token JWT

____________________________****____________________________


## 7. Endpoints Auth

### 7.1 Création de compte
POST /api/auth/users/

### 7.2 Activation du compte
POST /api/auth/users/activation/

### 7.3 Connexion (JWT)
POST /api/token/

### 7.4 Refresh token
POST /api/token/refresh/

### 7.5 Profil utilisateur
GET /api/auth/users/me/

___________________________****___________________________

## 8. Endpoints Paths

Base URL : /api/

### 8.1 Liste des chemins
GET /api/paths/

### 8.2 Création d’un chemin
POST /api/paths/create/

### 8.3 Détail d’un chemin
GET /api/paths/{id}/

### 8.4 Favoris
POST /api/paths/{path_id}/favorite/

### 8.5 Liste des favoris
GET /api/users/me/favorites/

### 8.6 GPS
GET /api/paths/{path_id}/gps/

### 8.7 Partage

POST /api/share/{share_token}/

GET /share/{share_token}/

### 8.8 Établissements
GET /api/establishments/

____________________________****____________________________

## 9. Fonctionnalités couvertes

- Authentification avec activation
- Création de chemin vidéo
- Feed de chemins
- Navigation étape par étape
- Gestion des favoris
- Partage de chemin
- Gestion des chemins officiels
- Admin basique

____________________________****____________________________

## 10. Sécurité

- Authentification JWT
- Activation obligatoire des comptes
- Protection des endpoints
- Validation des données serveur

______________________________****______________________________

## 11. Flux utilisateur

1. Inscription
2. Activation du compte
3. Connexion
4. Consultation du feed
5. Création ou suivi de chemin
6. Partage

_____________________________**# # # **_____________________________

## 12. Améliorations futures

- Notifications push
- Recommandation intelligente
- Mode offline
- Réalité augmentée
- Monétisation
