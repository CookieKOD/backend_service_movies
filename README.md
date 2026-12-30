# API REST de gestion de films

API REST en Node.js permettant de créer, consulter, rechercher, modifier et supprimer des films stockés dans MongoDB.

## Fonctionnalités

- Opérations CRUD complètes sur les films
- Recherche par titre, sans distinction entre majuscules et minuscules
- Champs obligatoires contrôlés par un schéma Mongoose
- Codes HTTP adaptés (201, 204, 400, 404, 500) et messages d'erreur en français

## Technologies

Node.js, Express, MongoDB, Mongoose, Morgan (journalisation des requêtes)

## Lancement

Prérequis : Node.js 18 ou plus récent, et MongoDB démarré en local.

1. Récupérer le projet et installer les dépendances :

```bash
git clone https://github.com/CookieKOD/backend_service_movies.git
cd backend_service_movies
npm install
```

2. Vérifier l'adresse de la base dans `config/db.config.js` (créer le fichier s'il est absent) :

```js
module.exports = {
  url: process.env.MONGODB_URI || "mongodb://127.0.0.1:27017/movies",
};
```

3. Démarrer le serveur :

```bash
npm start
```

L'API répond sur `http://localhost:3000`. Le port se change avec la variable d'environnement `PORT`.

## Points d'accès

| Méthode | Route | Action |
|---|---|---|
| POST | `/api/movies` | Créer un film |
| GET | `/api/movies` | Lister les films |
| GET | `/api/movies?title=mot` | Rechercher par titre |
| GET | `/api/movies/:id` | Consulter un film |
| PUT | `/api/movies/:id` | Modifier un film |
| DELETE | `/api/movies/:id` | Supprimer un film |

## Exemple

```bash
curl -X POST http://localhost:3000/api/movies \
  -H "Content-Type: application/json" \
  -d '{"title":"La Noire de...","director":"Ousmane Sembène","synopsis":"Une jeune Sénégalaise part travailler en France.","releaseDate":"1966-01-01"}'
```

## Structure

```text
server.js      Démarrage du serveur et connexion à MongoDB
routes/        Définition des routes
controllers/   Traitement des requêtes
models/        Schéma des films
config/        Adresse de la base de données
```
