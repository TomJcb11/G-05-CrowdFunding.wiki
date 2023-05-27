# Architecture 

_[Schéma représentant l'architecture de l'application Web]_  
  
![image](https://user-images.githubusercontent.com/120590260/225329089-c6d5e67f-024f-406f-b448-42b85d5055be.png)

_[Explication textuelle du schéma]_  
  
L'utilisateur interagit avec le FrontEnd (ANGULAR) via L'interface du site. L'ensemble des requête est géré par le BackEnd qui communique lui avec une API. Cette API fait jonction entre FRONT et BACKend. Le BackEnd (Express) lui, reçoit les requêtes et interagit avec la base de donnée (PostgreSQL) afin qu'elle lui renvoie les données demandées, ou les stocke.  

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

![image](https://user-images.githubusercontent.com/120590260/225546524-3060baf9-849a-44ae-ac0a-b91eb366c9f2.png)

3. Fonctionnement  

Cfr. détails du schéma 

# Base de données 

[PostgreSQL] dérivé de MySQL mais en mieux
## Différences entre MongoDB, MySQL et Cassandra
* Type de base de données : MongoDB et Cassandra sont des bases de données NoSQL, tandis que MySQL est une base de données SQL relationnelle.
* Structure de données : MongoDB stocke des données sous forme de documents BSON (JSON binaire) dans des collections, tandis que Cassandra stocke des données dans des colonnes de familles de colonnes et MySQL utilise des tables avec des relations entre elles.
* Schéma de données : MongoDB et Cassandra ont des schémas de données souples, ce qui signifie que les champs de données peuvent être ajoutés ou modifiés à tout moment. MySQL a un schéma de données rigide qui nécessite une définition de schéma initiale pour chaque table.
* Scalabilité : MongoDB et Cassandra peuvent facilement évoluer en ajoutant simplement des nœuds à un cluster existant, tandis que MySQL nécessite une architecture de mise à l'échelle plus complexe.
* Performances : MongoDB est conçu pour être très performant pour les opérations de lecture et d'écriture de données, tandis que Cassandra est souvent considéré comme plus performant pour les opérations de lecture et MySQL pour les opérations de jointure. Cependant, les performances peuvent varier en fonction de la configuration et de la taille des données.
* Requêtes : MongoDB prend en charge des requêtes riches en fonctionnalités avec une syntaxe similaire à SQL, tandis que Cassandra utilise une syntaxe de requête basée sur CQL (Cassandra Query Language) et MySQL utilise une syntaxe de requête SQL standard.
* Pourquoi MongoDB est mieux pour notre projet
## Pour notre projet de site de crowdfunding, MongoDB serait un meilleur choix pour plusieurs raisons :

* Flexibilité : MongoDB est bien adapté pour stocker des données non structurées telles que des vidéos, des images et des documents, ce qui est pertinent pour notre projet où chaque projet peut avoir des contenus différents associés.
* Évolutivité : MongoDB est facilement évolutif et peut être déployé sur des clusters de serveurs pour gérer des charges de travail plus importantes. Cela signifie que notre site de crowdfunding peut facilement croître au fil du temps sans avoir à changer de base de données.
* Performances : MongoDB est conçu pour être très performant pour les opérations de lecture et d'écriture de données, ce qui est important pour notre site de crowdfunding où les utilisateurs peuvent fréquemment ajouter ou modifier des informations sur les projets.
* Écosystème : MongoDB est livré avec un écosystème de logiciels et de bibliothèques connexes qui peuvent nous aider à créer et à maintenir notre site de crowdfunding.


### Changement de structure 
Suite à une analyse nous avons convenu que le modèle relationel était plus approprié pour un site web comme le notre 
nous partirons donc sur PostgreSQL qui est une version préférée à MySQL
ci joint une petite analyse du pourquoi on préfèrera PSQL ( Nous avons choisi de laisser l'analyse à des fins d'archivage) 

1. Modèle relationnel et intégrité des données :

PostgreSQL est une base de données relationnelle qui offre un modèle de données structuré et une intégrité des données plus rigoureuse. Cela signifie que vous pouvez définir des relations entre les tables, garantir l'intégrité référentielle et appliquer des contraintes de validation sur les données. Cela facilite la gestion des données complexes et assure la cohérence des informations dans votre application.

2. Performance et extensibilité :

PostgreSQL est connu pour ses performances élevées et sa capacité à gérer de gros volumes de données. Il est optimisé pour les opérations transactionnelles et les requêtes complexes, ce qui en fait un choix solide pour les sites web de grande envergure, tels que les réseaux sociaux. De plus, PostgreSQL offre des fonctionnalités avancées telles que la réplication, la partitionnement et le clustering, qui permettent de faire évoluer votre application pour gérer efficacement la croissance du trafic et des utilisateurs.

3. Fonctionnalités avancées et extensibilité :

PostgreSQL dispose d'un large éventail de fonctionnalités avancées, telles que les fonctions stockées, les déclencheurs, les vues matérialisées, les index avancés, les opérations géospatiales, etc. Ces fonctionnalités offrent une flexibilité et une puissance supplémentaires pour implémenter des fonctionnalités spécifiques à votre réseau social, comme la recherche avancée, la recommandation d'amis, la gestion des flux d'activités, etc. De plus, PostgreSQL bénéficie d'une communauté active qui développe régulièrement de nouvelles extensions et fonctionnalités pour étendre les capacités de la base de données.

4. Diagrammes 

(version Beta susceptible de changer dans le futur)

![image](https://user-images.githubusercontent.com/115076071/225457526-f42d43f4-5653-46e0-abef-8c8fb32cc47f.png)

explication :

Projet :

- Un projet peut avoir plusieurs contribution mais peut ne pas en avoir, par contre une contribution aura forcément un projet mais sera associé a 1 seul projet.
- Un projet est associé a 1 et 1 seul ODD, mais une ODD peut être associé a plusieur projet mais peu n'être associé a aucun projet.
- Un projet aura forcément 1 et 1 seul status, mais un status peut avoir de 0 à n projet.
- Un projet peut avoir plusieur commentaire, mais un commentaire sera associé a 1 seul projet.

Utilisateur :

- Un utilisateur peut ne pas contribuer a un projet mais il peut aussi contribuer a plusieur, une contribution sera associé a 1 seul utilisateur.
- Un utilisateur peut poster plusieur commentaire, mais un commentaire appartiendra a 1 seul utilisateur.
- Un utilisateur n'aura qu'un seul moyen de paiement, mais un moyen de paiement peut avoir plusieur utilisateur.
- Un utilisateur possède un seul pays, mais un pays peut avoir plusieurs utilisateur.
