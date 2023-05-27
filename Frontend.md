
# Frontend 

**[Angular]**

## 1. Justification du choix du framework JS

Dans le cadre de notre projet, il nous est demandé de développer une application en utilisant un framework. Pourquoi utiliser un framework ? Un framework est un ensemble de structures de travail créées à partir de langages de programmation. L'utilité de l'utilisation d'un framework réside dans le fait que le développement est plus rapide et si cela est géré correctement, la sécurité est également plus importante que lorsqu'on utilise le langage seul. Notre projet consiste à créer un site de financement participatif (crowdfunding). Pour cela, nous aurons besoin de langages de programmation Web. Nous avons déjà défini le framework backend qui est ExpressJS, maintenant nous devons définir le framework frontend à utiliser.

Voici une présentation de trois frameworks :

Angular c'est un framework open source développé par Google, très populaire auprès des développeurs Web. Les principaux avantages d'Angular sont :

- Sa structure et sa réutilisabilité : Angular structure son code avec des composants. Cela permet d'avoir un code propre et structuré, et un composant peut être réutilisé plusieurs fois.
- Sa communauté : Angular est développé par Google et est open source. Il possède une très grande communauté et est constamment mis à jour par ses membres. Il possède également une grande quantité de documentation.
- Prise en charge du développement mobile : Angular est compatible pour créer des applications Android et iOS.
- Angular possède une bibliothèque de fonctionnalités qui permet aux développeurs de gagner du temps pour le développement d'application.

### Les inconvénients d'Angular :
- Angular est le framework le plus lent parmi les trois présentés ici.
- Angular est également le plus difficile à apprendre par rapport aux autres frameworks.
- Si nous voulons migrer notre application web avec Angular d'une version à une autre, cela sera très difficile.


React est une bibliothèque JavaScript développée par Facebook. Elle est utilisée par de grandes institutions telles que Meta, Netflix, PayPal, Twitter, etc. Ses principaux avantages sont :

- Sa rapidité : React est le framework le plus rapide des trois présentés ici.
La prise en charge du développement mobile : React propose une bibliothèque de développement pour appareils mobiles appelée React Native.
- Sa facilité d'apprentissage : il est considéré comme le plus facile à apprendre des trois frameworks présentés ici.
- Sa popularité : de par sa popularité, React possède une grande documentation.

### Les inconvénients de React :

- React est une bibliothèque plutôt qu'un framework. Les développeurs doivent donc utiliser des bibliothèques tierces pour certaines fonctionnalités.
- Sa flexibilité : trop de flexibilité peut conduire à une incohérence du code. Les développeurs doivent donc veiller à maintenir un code cohérent et propre.


VueJS a été créé par Evan You en 2014 et fait partie des trois frameworks les plus populaires présentés ici. Ses avantages sont :

- Sa courbe d'apprentissage : VueJS est considéré comme plus facile à apprendre qu'Angular. Cela représente un avantage pour les nouveaux développeurs car cela leur permet de gagner du temps dans le développement d'une application.
- Sa légèreté : VueJS est très léger comparé aux autres frameworks.
- Sa rapidité : moins rapide que React mais plus rapide qu'Angular.

### Les inconvénients de VueJS : 

- comprennent une petite communauté par rapport aux deux autres frameworks présentés, ce qui peut entraîner moins d'innovations et de ressources disponibles.
- En outre, en raison de sa relative nouveauté, VueJS manque de plugins et propose moins de fonctionnalités que les autres.
- Enfin, sa documentation est moins complète que celle des deux autres frameworks, ce qui peut rendre l'apprentissage de VueJS plus difficile pour les développeurs débutants.

Pour notre projet, nous avons choisi d'utiliser Angular comme framework frontend. Nous avons opté pour ce choix pour plusieurs raisons. Tout d'abord, la structure de code basée sur des composants est parfaitement adaptée à nos besoins. En effet, notre site de financement participatif comprendra plusieurs cases représentant les différents projets, qui seront réutilisées plusieurs fois en tant que composants.

De plus, la grande communauté de développeurs travaillant avec Angular offre de nombreux avantages. Les plugins disponibles et la documentation abondante font d'Angular un outil très complet pour le développement de notre projet.

Enfin, nous avons également décidé d'utiliser ExpressJS comme framework backend et MongoDB comme base de données. L'utilisation de MEAN stack, une pile de technologies comprenant MongoDB, ExpressJS, Angular et Node.js, nous permettra de synergiser ces différents outils et d'optimiser le développement de notre application web.

## 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)
Pour la mise en page de notre site web, nous allons utiliser du SCSS. 
Il y a plusieurs raisons d'utiliser ce langage de mise en page. 
Tout d'abord, l'un des langages de mise en page que peut gérer Angular est le SCSS, 
ainsi que d'autres styles de CSS. Ensuite, le SCSS nous permet de coder plus proprement 
que le CSS seul, ce qui permet d'avoir un code encore plus structuré. Bien qu'il existe 
une librairie de mise en page qui utilise du CSS appelée Bootstrap, nous ne l'utiliserons 
pas dans la conception de notre projet. Bien que les librairies qu'elle propose soient très 
esthétiques et nous permettent de gagner du temps, nous pouvons vite nous trouver limités 
avec Bootstrap.Pour faire la mise en page de notre site web on va utiliser du scss.

## 3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

Tous les composants seront déclarés dans le dossier app, les contrôleur HTTP dans le dossier du même nom et les routes dans le dossier lui aussi éponyme

![Capture](https://github.com/TomJcb11/G-05-CrowdFunding/assets/113931682/04d58cc6-318d-4bd1-b8be-3e8155aafbd6)

## 4. Apparence

L'apercu du site à été retravaillé plusieurs fois et est encore susceptible de changer dans le futur. Voici la version actuelle avant le déploiement
[version dernière en date ( US Thomas)](https://github.com/TomJcb11/G-05-CrowdFunding/wiki/US-personelles#2-bilan-final-de-lus)
## 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]

### Notre politique UI 

Nous avons souhaité que l'interface du site (pas encore terminée à l'heure actuelle) soit épurée et légère. 

L'interfce est composée de plusieurs widget principaux que nous allons décrire sommairement ici:

* Navbar 

    * Le bouton HOME (avec le logo du site) qui vous ramène à la page d'acceuil du site.
    * Un menu contextuel (de type ascenseur) composé des intitulés suivants: 

        * Mon profil
        * Mes projets
        * Les projets auquels je participe
        * Connexion/déconnection 
    * Une searchbar pour chercher un projet de façon précise
    * Un menu contextuel composé des intitulés suivants: 
      
        * Les projets en tendances (projets actif avec bcp de followers)
        * un bouton qui ramène sur une page avec la liste des différents ODD 
* Project box

Le reste de la page du site sera composée de projets répartis sur 3-4 colonnes dépendant de la taille de l'écran, ces box présenteront les éléments suivants: 
    * Une image de contexte pour le projet
    * Le titre du projet
    * L'objectif de la collecte
    * Le statut du projet (une pastille de couleur pour l'état du projet) 
    * recherche de bénévoles : oui/non
    * lorsqu'on passe la souris sur le projet un descriptif apparait .
    
### Notre politique UX

l'idée est de faciliter l'utilisation du site pour un nouvel utilisateur par une série de fonctionnalités d'ordre pratique comme un affichage simple et clair de l'état des projets (objectif, statut,...). On veut éviter que notre utilisateur soit découragé par un site non-pratiquable.
