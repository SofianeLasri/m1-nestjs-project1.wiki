Bienvenue sur le wiki !

**⚠️ Information importante :** Ceci étant un projet d'exemple, aucune notion de sécurité n'est présente. Les utilisateurs sont tous accessibles depuis les requêtes api, sans cacher quelconque donnée.

# Routes disponibles
* GET `/` : Index de l'api, présente quelques informations utiles (ou pas)
* GET `/users` : Retourne la liste des utilisateurs de l'api
* GET `/users/:id` : Retourne les informations d'un utilisateur dont l'id est donné dans l'url
* POST `/user/create` : Créé et retourne les informations d'un utilisateur. Seul le champs `username` doit figurer dans le formulaire.
* GET `/tasks` : Retourne la liste des tâches
* GET `/tasks/:id` : Retourne la tâche dont l'id est donné dans l'url
* POST `/tasks/create` : Créé une tâche. Les champs `title` et `descriptions` sont obligatoires.
* POST `/tasks/update` : Modifie la tâche dont le champs id est donné (donc obligatoire). Les champs `title`, `description` et `done` sont modifiables.
* POST `/tasks/delete` : Supprime la tâche dont le champs id est donné (donc obligatoire).

**Note :** Les routes `/tasks` sont protégées par un middleware d'authentification. Pour pouvoir les appeler, il est nécessaire de renseigner le token Bearer de votre utilisateur dans l'entête de la requête. Ex: `Authorization: Bearer VotreTokenPersonnel`.

Les données sont stockées dans deux fichiers JSON séparés situés à la racine du projet, `tasks.json` et `users.json`. Il est recommandé de les supprimer avant de lancer les tests.

# Structure des classes
## Task

* id: number;
* title: string;
* description: string;
* createdAt: Date;
* updatedAt: Date;

## User

* id: number;
* username: string;
* bearerToken: string;
* createdAt: Date;