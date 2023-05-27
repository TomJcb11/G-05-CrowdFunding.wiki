# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)

[ Pour rappel : 



- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
- "Pour chaque ressource, une section détaille : 
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]

---

# Conception de l'api : 

## Ressources exposées : 


Les ressources get : 

* Les informations des utilisateurs.
* Les informations d'un utilisateur.
* Les projets existant.
* Les informations d'un projet.
* Les messages d'un projet.
* Les informations d'un message.


Les ressources post : 

* Créer un utilisateur.
* Créer un projet.
* Créer un message.


Les ressources put : 

* Modifier un utilisateur.
* Modifier un projet.
* Modifier un message.


Les ressources delete : 

* Supprimer un utilisateur.
* Supprimer un projet.
* Supprimer un message.

choix de nommage :
* /api/users 
* /api/users/:id
* /api/projects
* /api/projects/:id
* /api/projects/:id/messages
* /api/projects/:id/messages/:id
* / : Cette URL renvoie un message indiquant que vous êtes sur l'API.
* /Donation : Cette URL renvoie un message indiquant que vous êtes sur l'API de donation.
* /api/odd : Cette URL est utilisée pour obtenir la liste de tous les éléments "odd".
* /api/odd/:name : Cette URL est utilisée pour obtenir tous les projets associés à un élément "odd" spécifique en fonction de son nom.
* /api/project : Cette URL est utilisée pour obtenir la liste de tous les projets.
* /api/project/:id : Cette URL est utilisée pour obtenir les détails d'un projet spécifique en fonction de son ID.
* /api/:id_projet/Donation : Cette URL est utilisée pour obtenir les statistiques de don pour un projet spécifique en fonction de l'ID du projet.
* /api/donation/send/:id/:id_ut : Cette URL est utilisée pour soumettre un don pour un projet spécifique en fonction de l'ID du projet et de l'ID de l'utilisateur.


technologie utilisées :

* nodejs
* express
* postgresql
* sequelize

## Description des ressources : 


les ressources get :

*     /api/users : retourne la liste des utilisateurs.
*     /api/users/:id : retourne les informations d'un utilisateur.
*     /api/projects : retourne la liste des projets.
*     /api/projects/:id : retourne les informations d'un projet.
*     /api/projects/:id/messages : retourne la liste des messages d'un projet.
*     /api/projects/:id/messages/:id : retourne les informations d'un message.


les ressources post :

*     /api/users : créer un utilisateur.
*     /api/projects : créer un projet.
*     /api/projects/:id/messages : créer un message.


les ressources put :

*     /api/users/:id : modifier un utilisateur.
*     /api/projects/:id : modifier un projet.
*     /api/projects/:id/messages/:id : modifier un message.


les ressources delete :

*      /api/users/:id : supprimer un utilisateur.
*      /api/projects/:id : supprimer un projet.
*      /api/projects/:id/messages/:id : supprimer un message.


## Exemple de requêtes : 

requêtes pour recevoir les données des utilisateurs : 

```
this.http.get('http://localhost:8080/api/users')
    .subscribe((data) => {
        console.log(data);
    });
```

requêtes pour recevoir les données d'un utilisateur :

```
this.http.get('http://localhost:8080/api/users/1')
    .subscribe((data) => {
        console.log(data);
    });
```

requêtes pour recevoir les données des projets :

```
this.http.get('http://localhost:8080/api/projects')
    .subscribe((data) => {
        console.log(data);
    });
```

requêtes pour recevoir les données d'un projet :

```
this.http.get('http://localhost:8080/api/projects/1')
    .subscribe((data) => {
        console.log(data);
    });
```

requêtes pour recevoir les données des messages d'un projet :
 
```
this.http.get('http://localhost:8080/api/projects/1/messages')
    .subscribe((data) => {
        console.log(data);
    });
```

requêtes pour recevoir les données d'un message d'un projet :

```
this.http.get('http://localhost:8080/api/projects/1/messages/1')
    .subscribe((data) => {
        console.log(data);
    });
```


## Exemple de réponse des requêtes : 

données des utilisateur :

```
{
    "users": [
        {
            "id": 1,
            "firstname": "John",
            "lastname": "Doe",
            "email": "JohnDoe@example.com',
            "password": "123456"
        },
        {
            "id": 2,
            "firstname": "Jane",
            "lastname": "Doe",
            "email": "JaneDoe@example.com',
            "password": "123456"
        }
    ]
}
```


données d'un utilisateur : 

```
{
    "user": {
        "id": 1,
        "firstname": "John",
        "lastname": "Doe",
        "email": "JohnDoe@example.com',
        "password": "123456"
    }
} 
```


données des projets : 

```
{
    "projects": [
        {
            "id": 1,
            "title": "Project 1",
            "description": "Description of project 1",
            "goal": 1000,
            "current": 0,
            "userId": 1
        },
        {
            "id": 2,
            "title": "Project 2",
            "description": "Description of project 2",
            "goal": 1000,
            "current": 0,
            "userId": 1
        }
    ] 
} 
```


données d'un projet : 

```
{ 
    "project": { 
        "id": 1, 
        "title": "Project 1", 
        "description": "Description of project 1", 
        "goal": 1000, 
        "current": 0, 
        "userId": 1 
    } 
} 
```


données des messages d'un projet : 

```
{
    "messages": [
        { 
            "id": 1, 
            "content": "Message 1", 
            "projectId": 1
        },
        {
            "id": 2, 
            "content": "Message 2",
            "projectId": 1
        }
    ]
}
```


données d'un message d'un projet : 

```
{
    "message": {
        "id": 1,
        "content": "Message 1",
        "projectId": 1
    }
}
```