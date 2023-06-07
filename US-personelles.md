# Bilan des implémentations individuelles d'US

## US perso étudiant 1 [Jacob Thomas]

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://url_to_fill)
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)

_[Pour rappel : L'étudiant a individuellement analysé et rédigé une User story intéressante (non triviale) qui nécessite du backend et du frontend (non liée à la gestion de compte/inscription/connexion) et le wiki indique clairement quelle est sa US. ]_

[Pour chaque étudiant : 
- mettre le lien vers sa US personnelle
- mettre le lien vers le fichier de checklist déposé sur Teams, rempli par un autre étudiant qui a vérifié et validé la bonne rédaction complète de la US)]


### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

[Pour chaque étudiant, le lien vers sa vidéo déposée sur Teams qui présente sa US personnelle. L'étudiant dépose sur Teams une vidéo de présentation de sa US personnelle et fourni le lien dans le wiki. Ce peut être une vidéo très simple, enregistrée comme une réunion Teams par exemple. La vidéo ne doit pas dépasser 10 min.

Cette vidéo doit contenir : 

- 1) Faire une démo, montrer que ça fonctionne, ce que ça fait.
- 2) Montrer que la description de cette US se trouve dans le backlog et qu'elle semble bien complète
(ordre clair dans le backlog, titre, valeur, description, maquettes, scénarios de validation, découpe en tâches)"
- 3) Montrer que cette US se trouve dans votre gestionnaire de tâche, de manière claire, au bon endroit, avec la bonne personne assignée, complétée comme il se doit
- 4) Montrer les commits git liés à votre US, quand ils ont eu lieux, l'utilisateur qui les a réalisé, dans quelle branche, avec des noms clairs
- 5) Expliquer techniquement comment votre US fonctionne, si besoin avec des schémas, par exemple pour une fonctionnalité web : montrer le code du frontend intéressant, comment les actions sont gérées, comment l'information arrive au backend, comment le backend traite, comment la DB est utilisée, comment l'information revient, comment elle est traitée en front end pour mettre à jour, les api utilisées, la logique, etc...
- 6) Expliquer ce que vous avez réalisé pour le testing de votre fonctionnalité.
(test par un autre membre du groupe pour valider, mais surtout avec les outils pour automatiser les tests, ainsi que l'avis du client.) ]

### 3. Bilan

_[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]_

### 1. Analyse de l'US individuelle: Page d'acceuil du site

En tant qu'utilisateur du site je veux pouvoir visualiser depuis la page d'acceuil toutes les informations significatives afin de pouvoir naviguer dans le contenu du site toutefois ce dernier doit rester épuré et simple.


* Le logo présent sur toute les page du site et qui si on le clique nous ramène sur l'acceuil du site
* Un widget Searchbar qui permet de chercher de façon précise un projet
* Un bouton intitulé "Mes Projets" et qui nous redirige vers la page mes Projets (cfr. US personelle de Lucian)
* Un Bouton profil sui nous redirige vers un récapitulatif de vos informations (addresse e-mail de connexion, coordonées banquaires,.....) classiques dans une section profil
* Une NavBar reprenant les différents Tag (sous forme de boutons qui feront des requètes sur la db avec le filtre marqué sur le bouton) des Projets récupéré des 17 objectif de dévellopement durable de l'ONU (Pauvreté,Famine,...) afin d'afficher les projet appropriés
* 3 cadres par ligne  représentant chacun un projet. On voit le nom de ce projet ainsi que la somme objectifà récolter et son état( vert en cours/ rouge fermé car accomplit et gris fermé car pas assez actif. Deplus lorsqu'on place la souris ou que l'on clique sur un projet on peut voir sa descriptin un petit texte récapitulant la nature du projet. 

![Capture](https://user-images.githubusercontent.com/113931682/223861854-6a4eb2e3-028f-43d2-a355-831287e0a99d.PNG)
### 2. Bilan final de l'US

En tant qu'utilisateur du site, je veux pouvoir visualiser depuis la page d'accueil toutes les informations significatives afin de pouvoir naviguer dans le contenu du site. Toutefois, ce dernier doit rester épuré et simple.

L'interface présente une barre de navigation comprenant un logo servant de bouton d'accueil, un lien vers la section "Mes Projets" permettant d'afficher nos propres projets, ainsi qu'un menu offrant les options "Profil", "Paramètres" et "Connexion".

Une liste de tags est mise en place, regroupant les 17 objectifs de développement durable de l'ONU, afin de filtrer les projets affichés en fonction de leur pertinence.

Les projets sont présentés avec les éléments suivants : le nom du projet, l'objectif de collecte de fonds ainsi que l'état de la récolte, le statut du projet et une représentation visuelle correspondant à un cadenas pour les projets terminés, un "V" vert pour ceux en cours et une croix rouge pour ceux ne pouvant être poursuivis. De plus, la présence d'une silhouette indique si le projet est à la recherche de bénévoles.


![UStom1](https://github.com/TomJcb11/G-05-CrowdFunding/assets/113931682/99f4f64f-3e97-4c97-a092-cfabb771b9ca)
***


En cliquant sur l'un des tags correspondant aux objectifs de développement durable, vous serez présenté avec une sélection de projets en relation avec ce tag spécifique. Cette fonctionnalité vous permettra de filtrer et de personnaliser vos choix en affichant uniquement les projets pertinents liés à cet objectif particulier.



![UStom3](https://github.com/TomJcb11/G-05-CrowdFunding/assets/113931682/8fd73975-7772-4e75-87ab-94ec46ac7f0e)
***


Lorsque vous cliquez sur un projet, vous aurez accès à des informations détaillées le concernant. Vous pourrez ainsi explorer en profondeur les détails et la nature du projet. Si le projet est encore en cours, vous aurez la possibilité de participer en utilisant un bouton dédié spécifiquement à cette action. Cela vous offrira l'opportunité de vous engager activement dans le projet et de contribuer à sa réalisation.


![UStom2](https://github.com/TomJcb11/G-05-CrowdFunding/assets/113931682/7de1a7e0-8b96-4d4c-99c7-e0a5c32004c6)
![UStom4](https://github.com/TomJcb11/G-05-CrowdFunding/assets/113931682/4dd1a342-169f-452e-97a0-db5a01944843)

### 3. Partie Test

Dans la [partie dédiée aux test](https://github.com/TomJcb11/G-05-CrowdFunding/wiki/Testing#etudiant-1-jacob-thomas), vous trouverez un espace spécifiquement conçu pour effectuer des tests et des vérifications. Cette section vous permettra d'évaluer différentes fonctionnalités, de repérer d'éventuels problèmes et de vous assurer du bon fonctionnement du site. 




## US perso étudiant 2 [Delaunois Louis]

### 1. Analyse de la US individuelle
* Titre 
    * En tant que visiteur du site de crowdfunding, je souhaite pouvoir faire un don à un projet en utilisant différents modes de paiement tels que le virement bancaire ou le visionnage de publicités, afin de soutenir les projets qui me tiennent à cœur.

* Description :
    * Lorsque je visite le site de crowdfunding, je souhaite être en mesure de sélectionner le projet auquel je souhaite faire un don. Je veux pouvoir voir les options de don disponibles, y compris les modes de paiement proposés tels que le virement bancaire et le visionnage de publicités. Je veux pouvoir sélectionner le mode de paiement de mon choix et entrer le montant que je souhaite donner.

* Critères d'acceptation : 
    * Les visiteurs peuvent sélectionner le projet auquel ils souhaitent faire un don.
    * Les visiteurs peuvent voir les différentes options de don disponibles.
    * Les visiteurs peuvent sélectionner le mode de paiement de leur choix.
    * Les visiteurs peuvent entrer le montant qu'ils souhaitent donner.
    * Les paiements sont sécurisés et les informations personnelles des donateurs sont protégées.

* Importance : 
    * 5/5 

* Estimation de la complexité :
    * Je considère que cette fonctionnalité est de complexité modérée. Elle nécessite l'intégration de différents modes de paiement, la mise en place d'une interface utilisateur conviviale et la garantie de la sécurité des données des donateurs.

* Prérequis techniques : 
    * Intégration de différents modes de paiement tels que le virement bancaire et la publicité visionnée.
    * Interface utilisateur conviviale pour les donateurs.
    * Système de sécurité pour protéger les informations personnelles et les paiements des donateurs.
* Résumé
    * En résumé, l'objectif de cette user story est de permettre aux visiteurs du site de crowdfunding de faire un don à un projet en utilisant différents modes de paiement, tout en garantissant la sécurité de leurs informations personnelles et de leurs paiements. Cela nécessite l'intégration de différents modes de paiement, la mise en place d'une interface utilisateur conviviale et la garantie de la sécurité des données des donateurs
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

### 3. Bilan  
Voici premièrement la page correspondante à l'affichage d'un projet, sur laquelle se trouve le bouton 'faire un don' qui redirige vers ma page de donation.  
![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/120590260/1f5da987-97aa-45d2-8d6c-33f326be0f5c)  
Ensuite lors de l'interaction avec ce bouton, nous sommes redirigés vers la page permettant à l'utilisateur d'effectuer un don du montant de son choix. On peut également constater qu'à l'initialisation de la page, les données préexistantes relatives au projet sont actualisées. Ensuite, après avoir complété le formulaire, l'appui sur le bouton faire un don envoie les données vers le service s'occupant de cette fonctionnalité, et après avoir passé quelques conditions, si l'ensemble des données est correcte, les données sont ajoutés aux bons endroits dans la base de donnée. Si l'ajout se passe comme prévu, le Backend retourne un statut 200 (OK), et dès lors les données de la page sont actualisées en direct, et l'utilisateur est redirigé vers le menu principal. Le cas échéant, un message d'erreur s'affiche avec l'erreur en question, et l'utilisateur est invité a patienter ou réessayer.  
![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/120590260/29fba224-062a-423c-bf62-a890454ac2cf)  

## US perso étudiant 3 [Alex Apostolidis]

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://url_to_fill)
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)

### 2. Présentation de la US individuelle

En tant qu'utilisateur je souhaite pouvoir accéder a mon profil utilisateur afin de pouvoir modifier, consulter et supprimer mes données utilisateur sur le site.

- Description de la page :

Dans la partie haute du site on retrouve le logo, si on click sur le logo on est ramener sur la page d'acceuil. On a toujours la bar de recherche et le bouton "mes projets" qui ramène a la page des projets, et le logo de l'utilisateur qui le ramène sur son profil, et on a toujours le menu avec les bouton.

Sur la partie inférieur du site on est sur le profil de l'utilisateur. On y retrouve les éléments suivant (tout ce qui est décrit plus bas sera modifiable et/ou supprimable) :
- Sur le coin gauche son logo.
- Son identifiant qui lui servira a se connecter sur le site et le mot de passe également.
- Son nom de famille, son prénom, sa date de naissance, son numéro de téléphone, son adresse, son adresse mail et sa biographie.
- Ensuite sera préciser le moyen de paiement qu'il à configurer pour faire des dons a des projet.
- Tout en bas de ces information générales un bouton qui lui permettra de changé donc toutes ces informations décrite ci-dessus.
- Si il a cliquer sur ce bouton alors il pourra modifier son profil et le bouton sera remplacer par 2 autres bouton, un bouton de validation et un bouton d'annulation.
- En dessous de son logo un bouton lui permettra de supprimer son compte.
- Si l'utilisateur est en pleine modification de son profil et qu'il change de page alors sa modification sera annuler automatiquement.

![image2](https://user-images.githubusercontent.com/115076071/223875921-dff22dd2-0268-4ffe-8933-55e45f092896.png)
![image](https://user-images.githubusercontent.com/115076071/223875984-ac7e351d-e364-4221-8bfe-43707e8d82e6.png)
![image3](https://user-images.githubusercontent.com/115076071/223875994-99db99d3-3a9b-467d-923e-cc6c98f46160.png)

Comment elle intéragit avec la db :

Toutes les information de l'utilisateur son stocké sur la db, le site récupèrera donc ces information depuis la db pour les afficher sur son profil. Si l'utilisateur veut modifier ses information tant que il n'a pas valider la modification alors la db ne sera pas modifier.

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

### 3. Bilan

## US perso étudiant 4 Lucian Charlot

### 1. Analyse de la US individuelle
* Titre 
    * En tant que visiteur et créateur de projets du site de crowdfunding, je souhaite pouvoir voir mes propre projets, afin de potentiellement les modifier ou supprimer.

* Description :
    * Lorsque je visite le site de crowdfunding, je souhaite être en mesure de voir les projet quels projet jai créer, pouvoir modifier le modifier ou le supprimer.

* Critères d'acceptation : 
    * Les créateur de projets peuvent voir leurs diffèrent projets créé.
    * Les créateur de projets peuvent voir uniquement leurs diffèrent projets créé.
    * Les créateur de projets peuvent modifier les champs de leurs choix pour leurs diffèrent projets créé.
    * Les créateur de projets peuvent supprimer leurs diffèrent projets créé.


* Importance : 
    * 5/5 

* Estimation de la complexité :
    * Je considère que cette fonctionnalité est de complexité modérée. Elle nécessite de pouvoir faire des put et des delete vers la base de donnée, la mise en place d'une interface utilisateur conviviale et facile d'utilisation.

* Prérequis techniques : 
    * Intégration d'une page de modification des champs importants.
    * Intégration d'une suppression des projets souhaiter.
    * Intégration d'une vérification de suppression.
    * Interface utilisateur conviviale conviviale et facile d'utilisation.
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

Voici premièrement la page correspondante à l'affichage des projets créé par l'utilisateur 1.  

![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/91597965/91792c31-f1f2-411e-b004-c71fc980f7e2) 

En cliquant sur les 3 petits points en haut a droite du projet un menu apparait pour pouvoir modifier ou supprimer un projet.

![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/91597965/d285dd79-6947-4d31-a20a-54e53d8b5672)

Si on appuie sur "supprimer" une fenêtre de vérification apparait pour être sur que vous vouliez bien supprimer votre projet.

![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/91597965/892bf954-b530-4f57-84dc-b28b30df1e72)

En appuyant sur le bouton "modifier" on est redirigé vers la le formulaire de modification.

![image](https://github.com/TomJcb11/G-05-CrowdFunding/assets/91597965/1963e760-9b89-4227-b531-b6b758d10762)
 
Les modification seront alors envoyée a la base de donnée et vous serez rediriger vers la page de vos projets avec vos projets mis a jours.
### 3. Bilan  
L'US a été créée de manière assez fluide. La première difficulté a été de bien comprendre le fonctionnement d'Angular. l'affichage des projets en fonction du créateur ont été assez facile a implémenter. La deuxième difficulté a été de pouvoir récupéré les infos du projet en arrivant sur le formulaire de modification. Ensuite la modification vers la base de donnée ma pris pas mal de temps a réaliser. 
L'US fut intéressante a mettre en place car en plus de faire des simple get on a aussi du faire des put pour bien modifier notre base de donnée. 

## US perso étudiant 5 Perremans Emilien

* [lien vers la description de la US](https://url_to_fill)
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)

*En tant qu'utilisateur je souhaite pouvoir accéder à un chat global pour pouvoir discuter avec d'autres utilisateur et pouvoir avoir des idées pour crée mon propre projet, ensuite j'aimerais aussi pouvoir contacté en privé un créateur de projet en directe.

- Description de la page :
Dans la partie haute (nav barre) on retrouver un bouton chat qui nous permet d'ouvrir une pages différente qui nous envoi vers la messagerie instantané, avec un historique des messages envoyer. Il peut aussi voir les pseudos des personnes qui ont écrit dans la concertation afin de ne pas être perdu dans la lecture  
![Proto](https://user-images.githubusercontent.com/64018946/233186423-8323b0c7-493f-4761-a309-d6b4af1c3239.PNG)
![image](https://user-images.githubusercontent.com/64018946/233189355-3ecdae2a-ad3f-4bf2-994d-3b6ad8a6a096.png)

Dans la secondes pages l'utilisateur click sur un logo de message pour pouvoir communiqué avec le responsable de l'événement pour avoir plus de détail. 
![image](https://user-images.githubusercontent.com/64018946/233189613-7ab1eff1-9ddc-4a5c-90c6-6f3f1bfc2292.png)



### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

### 3. Bilan


