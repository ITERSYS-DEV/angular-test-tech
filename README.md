# Test Technique Angular - CRUD TODOs

Ce projet est un test technique Angular qui consiste à implémenter un CRUD complet pour la gestion de TODOs.

## 📋 Objectif du test

Créer une application Angular permettant de gérer des TODOs (tâches) avec les opérations CRUD complètes :
- **Create** : Créer une nouvelle TODO
- **Read** : Afficher la liste des TODOs et consulter le détail d'une TODO
- **Update** : Modifier une TODO existante
- **Delete** : Supprimer une TODO

## 🎯 API à utiliser

L'application doit utiliser l'API REST JSONPlaceholder pour les TODOs :
- **Base URL** : `https://jsonplaceholder.typicode.com`
- **Endpoint** : `/todos`

### Structure d'une TODO

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Endpoints disponibles

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/todos` | Récupérer toutes les TODOs |
| GET | `/todos/:id` | Récupérer une TODO spécifique |
| POST | `/todos` | Créer une nouvelle TODO |
| PUT | `/todos/:id` | Mettre à jour une TODO complète |
| PATCH | `/todos/:id` | Mettre à jour partiellement une TODO |
| DELETE | `/todos/:id` | Supprimer une TODO |

> ⚠️ **Note** : JSONPlaceholder est une API de simulation. Les modifications (POST, PUT, DELETE) ne sont pas persistées mais retournent des réponses réalistes.

## 📦 Fonctionnalités attendues

### 1. Liste des TODOs
- Afficher toutes les TODOs sous forme de liste ou de tableau
- Afficher les informations : titre, statut de complétion, userId
- Boutons d'action : Voir détail, Modifier, Supprimer

### 2. Création d'une TODO
- Formulaire avec les champs :
  - Titre (obligatoire)
  - UserId (obligatoire)
  - Statut de complétion (case à cocher)
- Validation des champs
- Afficher un message de confirmation

### 3. Modification d'une TODO
- Formulaire pré-rempli avec les données existantes
- Permettre la modification de tous les champs
- Afficher un message de confirmation
- Mettre à jour la liste après modification

### 4. Suppression d'une TODO
- Demander confirmation avant suppression
- Afficher un message de confirmation
- Retirer l'élément de la liste après suppression

### 5. Détail d'une TODO
- Page ou modal affichant toutes les informations d'une TODO
- Navigation depuis la liste

## 📚 Installation et démarrage

### Prérequis
- Node.js (v18 ou supérieur)
- npm ou yarn
- Angular CLI (`npm install -g @angular/cli`)

### Installation

```bash
# Installer les dépendances
npm install
```

### Lancement du serveur de développement

```bash
# Démarrer le serveur
npm start
# ou
ng serve
```

Ouvrir le navigateur sur `http://localhost:4200/`

### Build de production

```bash
npm run build
# ou
ng build
```

Les fichiers compilés seront dans le dossier `dist/`

### Tests

```bash
# Lancer les tests unitaires
npm test
# ou
ng test
```
