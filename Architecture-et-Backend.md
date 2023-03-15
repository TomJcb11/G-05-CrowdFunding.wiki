# Architecture 

_[Schéma représentant l'architecture de l'application Web]_
![image](https://user-images.githubusercontent.com/120590260/225329089-c6d5e67f-024f-406f-b448-42b85d5055be.png)

_[Explication textuelle du schéma]_  

_[ Toute information technique utile au projet.]_

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent.  Le schéma est clair et légendé. 
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent. 
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.  
]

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

Nous avons choisi ExpressJS car notre application doit effectuer de nombreuses requêtes en lecture et écriture. Il est donc nécessaire que le thread ne soit pas bloqué et que les requêtes soient asynchrones. La rapidité et les performances du langage sont essentielles car la page d'accueil sera modifiée en temps réel avec l'apparition de nouveaux projets. La communauté active est également un avantage car nous trouverons suffisamment de documentation pour nos besoins, et le langage est constamment amélioré et mis à jour avec la communauté. En outre, ExpressJS n'est pas un logiciel propriétaire, ce qui signifie que toutes les fonctionnalités sont entièrement gratuites.

2. Organisation du code

![image](https://user-images.githubusercontent.com/115076071/225433558-b5197040-188c-4199-ac51-64f0b4c21794.png)

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

[Technologie choisie]

1. Justification du choix 
## Différences entre MySQL et MongoDB

- **Type de base de données :** MySQL est une base de données relationnelle, tandis que MongoDB est une base de données NoSQL.
- **Structure de données :** MySQL stocke des données dans des tables avec des relations prédéfinies, tandis que MongoDB stocke des données sous forme de documents JSON dans des collections.
- **Schéma de données :** MySQL a un schéma de données rigide, ce qui signifie que les champs de données doivent être définis à l'avance, tandis que MongoDB a un schéma de données souple, ce qui signifie que les champs de données peuvent être ajoutés ou modifiés à tout moment.
- **Scalabilité :** MySQL peut être évolutif, mais nécessite souvent des modifications de schéma pour supporter des charges de travail plus importantes, tandis que MongoDB peut facilement évoluer en ajoutant simplement des nœuds à un cluster existant.
- **Performances :** MySQL est généralement plus lent que MongoDB pour des opérations de lecture et d'écriture de données en raison de son architecture relationnelle, tandis que MongoDB est conçu pour être très performant pour les opérations de lecture et d'écriture de données.

## Pourquoi MongoDB est mieux pour notre projet

Pour notre projet de site de crowdfunding, MongoDB serait un meilleur choix pour plusieurs raisons :

- **Flexibilité :** MongoDB est bien adapté pour stocker des données non structurées, ce qui est pertinent pour notre projet où chaque projet peut avoir des contenus différents associés.
- **Évolutivité :** MongoDB est facilement évolutif et peut être déployé sur des clusters de serveurs pour gérer des charges de travail plus importantes. Cela signifie que notre site  peut facilement croître au fil du temps sans avoir à changer de base de données.
- **Performances :** MongoDB est conçu pour être très performant, ce qui est important pour notre site où les utilisateurs peuvent fréquemment ajouter ou modifier des informations sur les projets.
- **Écosystème :** MongoDB est livré avec un écosystème de logiciels et de bibliothèques connexes qui peuvent nous aider à créer et à maintenir notre site.

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
