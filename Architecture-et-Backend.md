# Architecture 

_[Schéma représentant l'architecture de l'application Web]_
![image](https://user-images.githubusercontent.com/120590260/225329089-c6d5e67f-024f-406f-b448-42b85d5055be.png)

_[Explication textuelle du schéma]_
L'utilisateur utilise l'interface du site en entrant et recevant des données. Le tout est géré et communique avec le FrontEnd (Angular). Ce FrontEnd envoie lui les requêtes du client vers une API RESTfull, qui fait jonction entre le FrontEnd et le Backend (NodeJS). Le BackEnd quant à lui interagit avec une base de donnée (MySQL) pour aller chercher ou stocker les données demandées.
# Backend

**[Express.js]**


|                | **Express.js** | **ASP.NET** | **Ruby on Rails** |
| -------------- | -------------- | ----------- | ----------------- |
| Langage de programmation | JavaScript | C# ou Visual Basic | Ruby |
| Architecture | Orienté middleware | Orienté objet | Orienté objet |
| Base de données | Compatible avec une large gamme de bases de données | Compatible avec une large gamme de bases de données | Compatible avec une large gamme de bases de données |
| Caractéristiques | Minimaliste, flexible, rapide, idéal pour les API RESTful et les applications web en temps réel | Robuste, sécurisé, idéal pour les applications web complexes et les applications d'entreprise | Facile à utiliser, rapide à développer, idéal pour les applications web complexes |
| Communauté | Très active | Active | Active |
| Avantages | - Simple et facile à utiliser pour les développeurs débutants. <br> - Rapide et performant pour les applications web en temps réel. <br> - Compatible avec une large gamme de bases de données. | - Robuste et sécurisé pour les applications web complexes et les applications d'entreprise. <br> - Compatible avec une large gamme de bases de données. <br> - Large écosystème et grande communauté de développeurs. | - Rapide à développer grâce à ses conventions et sa facilité d'utilisation. <br> - Idéal pour les applications web complexes. <br> - Compatible avec une large gamme de bases de données. |
| Inconvénients | - Trop minimaliste pour les applications web complexes. <br> - Peut nécessiter l'ajout de nombreux modules pour obtenir toutes les fonctionnalités souhaitées. <br> - La flexibilité peut entraîner un code difficile à maintenir. | - Lourd et complexe pour les projets simples. <br> - Peut nécessiter une configuration supplémentaire pour obtenir toutes les fonctionnalités souhaitées. <br> - Le langage C# peut être difficile à apprendre pour les débutants. | - Moins performant que certaines autres technologies. <br> - Les conventions peuvent être restrictives pour certains projets. <br> - Le framework peut être lourd pour les projets simples. |

1. Justification du choix 

En définitive nous allons utiliser Express.js pour sa simplicité (on conserve du javascript) et sa modulabilité (grande quantité de module à disposition) sans négliger les performances.

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

[Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
