
***
# Liste des utilisateurs
* Administrateur : 
  *  Utilisateur ayant tous les accès aux fonctionnalités publiques type : 
      * accès au compte
      * don
      * chat
  *  et privées type : 
      * administration et gestion du site 
      * modification / suppression / ajout sur tout élément du site.

* Visiteur - donateur : 
  * Utilisateur ayant accès aux fonctionnalités basiques destinées à permettre l'utilisation du site, type : 
     * se connecter / s'inscrire
     * rechercher et participer à un projet de crowdfunding
     * réaliser des dons de plusieurs manières différentes
     * accéder aux chats liés aux projets auxquels il à décidé de participer
     * accéder à un sommaire des projets auxquels il participe
     * accéder à la page d'aide relative au site
     * accéder à l'onglet de gestion de son compte personnel

* Visiteur - Gestionnaire de projet(s) : 
  * Utilisateur semblable aux donateur, il possède les mêmes droits et devoirs que celui-ci. En plus de cela, il peut également avoir accès à la gestion des projets dont il est lui même l'organisateur, type : 
     * gérer les participants
     * modifier toute information relative au projet
     * interagir avec le chat du projet d'un point de vue "modérateur" 
     * avoir accès à des informations privées relatives au projet uniquement disponibles pour les organisateurs (et admins du site)

# Utilisateurs Type /Personna
## Marie 21 ans, investie en développement durable

Voici Marie une jeune femme de 21 ans qui souhaite s'investir dans le développement durable, elle cherche à participer de manière active et est prête à partir en tant que benévole. Elle veut utiliser correctement le site sans chercher/exploiter les failles du site.

![image](https://user-images.githubusercontent.com/113931682/223987368-5c78f895-3638-41c0-b288-27f7bec6b237.png)

## Jules 75 ans, organisateur

Voici Jules, un pensionné qui organise des événements humanitaire et qui souhaite trouver des donateurs. Il veut utiliser le site correctement  afin lancer ses projets .
![grampasimpson_1](https://user-images.githubusercontent.com/113931682/223988951-f9b654ba-f00f-442b-868e-4218d5945c37.jpeg)

## Kévin 14 ans, troll

Voici Kévin, pas particulièrement intéressé il souhaite juste s'amuser en perturbant un projet (exploitations de failles, messages intempestifs,...).

![A-6944730-1548288292-5343](https://user-images.githubusercontent.com/113931682/223989925-efe18aed-7536-4183-8c8d-49ee30aac4f3.jpeg)

## Tony 40 ans, escroc

Voici Tony, un escroc qui souhaite se faire un maximum d'argent peu importe la provenance.
Il n'hésitera pas à lancer de faux projets afin d’escroquer des gens
![a0caef29cb55b1eb50a24d7e116921ec](https://user-images.githubusercontent.com/113931682/223991292-034fa612-e7fe-463b-bc26-27abbfbef671.png)

# User Stories

_[Toutes les User Stories utiles pour réaliser l'application._


_Elles doivent être nommées comme demandées et TRIEES PAR ORDRE DE PRIORITE, chacune avec un code/numéro unique._
_Les plus prioritaire doivent être bien décrites comme demandée._
_ATTENTION : si vous désirez décrire, voire même encoder les user story ailleurs dans un outil par exemple, il faut **mettre ici le lien** pour y accéder.]_

_[Pour les US persos : Indiquer le nom de l'étudiant responsable]_
***


1. En tant qu’utilisateur de la plateforme, je voudrais pouvoir créer mon propre projet (et en devenir l’administrateur), afin de lui permettre de récolter des fonds ou de rencontrer des bénévoles. 
Importance: 5/5
***
2. En tant qu'utilisateur je souhaite pouvoir accéder a mon profil utilisateur afin de pouvoir modifier, consulter et supprimer mes données utilisateur sur le site.
Importance: 4/5
***
3. En tant qu’utilisateur de la plateforme, je souhaiterais pouvoir marquer mon accord avec un projet via un système de like (pas de dislike). De même que de signaler un projet qui selon moi na rien à faire sur la plateforme (contenu indésirables ou pas sérieux), afin d’avoir les projets les plus constructifs et utiles possible.
Importance: 2/5
***
4. En tant qu’utilisateur, si je vois un projet sur la plateforme qui attire mon attention je voudrais pouvoir m’y abonner afin d’avoir accès à son actualité, aux modifications, aux différentes actions entreprises par les admins et les bénévoles.
Importance: 3/5
***
5. En tant qu’administrateur d’un projet, mon objectif étant de récolter des fonds, je voudrais donner la possibilité aux utilisateurs de la plateforme de soutenir de plusieurs façons le projet afin de faire avancer le projet d'un point de vue financier : 
  * via un terminal de paiement (p/ex PayPal) pour les utilisateurs qui souhaitent payer directement. 
  * Pour ceux ne voulant/pouvant pas payer directement mais qui souhaitent aider et soutenir le projet il sera possible de regarder des publicités volontairement d’où l’argent récolté serait injecté dans le projet. 
Importance: 5/5
***
6. En tant qu’utilisateurs qui décide de soutenir un projet, je souhaite être sûr que le projet est toujours bien en cours et que ma contribution servira bien les intérêt que j’ai choisi de soutenir afin d'assurer la qualité des services de la plateforme. Pour ce faire l’administrateur devra régulièrement donner des nouvelles de son projet sous peine de le voire fermer et de ne plus recevoir de dons.
Importance: 4/5
***
7. En tant qu’utilisateurs, je ne souhaite pas devoir me balader dans trop de menus, l’idéal étant d’avoir une vision des projets suivis, des projets en tendances (régulièrement actifs), de nos propre projets si l’on en possède et de la possibilité de trouver de nouveaux projets via une recherche afin d'avoir une utilisation fluide et claire du site et de ses services.
Importance: 2/5
***
8. En tant que visiteur je voudrais consulter ce qui à été fait dans un projet aujourd’hui clôturé (objectif atteint ou non), voir son historique, son journal, ses informations, afin de se tenir au courant de ce qui a été fait.
Importance: 3/5
***
9. En tant qu'administrateur d’un projet, une fois l’objectif de mon projet atteint je voudrais pouvoir clôturer le projet , (si un projet est dormant il sera arrêté aussi automatiquement), afin que tous les utilisateurs soient au courant de l’état du projet.
Importance: 4/5
***
10. En tant qu’administrateur je souhaite donner la possibilité aux intéressés de devenir bénévoles pour m’aider sur le terrain dans le cadre du projet, via un formulaire présent dans chaque projet pour postuler en tant que bénévole, afin d’améliorer l’efficacité et d’accélérer le déroulement du projet.
Importance: 4/5
***
11. En tant qu’utilisateur je souhaite pouvoir rechercher un projet sur base de son thème (ici destiné au développement durable selon les thèmes de l’ONU) afin de pouvoir chercher directement parmi les différents projets celui que je souhaite. 
Importance: 2/5
***
12. En tant qu’utilisateur, je ne souhaite pas voir des contenus explicite (contenu choquant, à caractère sexuel, …) donc lors de la création d’un projet, ce dernier sera analysé avant d’être publié pour tout le monde, afin de ne pas porter préjudice à l'intégrité morale des utilisateurs.
Importance: 2/5
***
13. En tant que nouvel utilisateur pas encore inscrit/connecté il vous sera demandé de vous inscrire/connecter. Le compte doit posséder une adresse e-mail sur laquelle la personne devra être joignable et un numéro de téléphone vérifié afin d’éviter d’être saturé par des comptes inactifs/inutiles/robots/etc. 
Importance: 5/5
***
14. En tant que personne allant sur la plateforme une fois inscrit vous serez par défaut un utilisateur, ensuite d’un projet à un autres vous pouvez être :
  * Administrateur : vous avez lancé votre propre projet félicitation et êtes donc le seul à pouvoir éditer votre projet (à l’exception du chat destiné à tout le monde)
  * Visiteur : vous soutenez le projet de quelqu’un d’autre 
***
15. En tant que visiteur, je souhaite avoir accès à un chat dédié à chaque projet afin de pouvoir discuter de mes idées, des conseils afin d’enrichir le projet auquel je participe.
Importance: 3/5
***
16. En tant qu’administrateur, je souhaite pouvoir ajouter, à la liste déjà existante de mots interdits, des mots que je ne souhaite pas voir dans mon chat. Afin de permettre un échange dans les meilleures conditions.
Importance: 3/5
***
17. En tant qu’administrateur je souhaite avoir la possibilité de réduire au silence (momentanément) une personne qui à un comportement inadéquat voire l’exclure en dernier recours si besoin afin d'assurer une bonne communication dans le chat et sur le projet.
Importance: 1/5
***
18. En tant qu’utilisateur, je souhaite pouvoir télécharger une copie du journal du projet choisit afin de pouvoir la conserver, l’imprimer, etc.
Importance: 4/5
***
19. En tant qu’administrateur si vous laissez 3 de vos projets être mis en sommeil de force, il ne vous sera dès lors plus possible de lancer un nouveau projet, vous pourrez toutefois toujours être visiteurs d’autres projets. Cela afin de ne pas créer trop de projets inutiles, abandonnés ou pas sérieusement suivis, et de ne pas engorger la DB.
Importance: 1/5
***
20. En tant qu’administrateur je souhaite voir la liste des visiteurs, bénévoles, actionnaires de mon projet afin de pouvoir gérer les éventuels troubles, contacter les gens par e-mail, gérer mon projet d'une manière efficace.
Importance: 2/5
***
21. En tant qu’administrateur je souhaite lors de la création de mon projet pouvoir éditer, personnaliser la page de mon projet afin d'en assurer la bonne visibilité et de lui donner un côté attractif, cela en : 
  * Important une photo 
  * Définissant un titre
  * Un objectif
  * Un statut (en cours/ terminé/ mis en sommeil)
Importance: 5/5
***
22. En tant qu'utilisateurs du site je souhaite avoir une page d'acceuil simple et épurée dans laquelle je retrouve tous les outils necéssaires comme des boutons pour nous rediriger vers l'acceuil, le profil, mes projets, 


[Pour rappel :
 
- La page "Analyse des besoins" du wiki reprend la liste des User Stories, sous forme "en tant que …, je souhaite… afin de…
- Chaque titre d'US est associée à un lien vers sa description complète (sur le wiki ou le gestionnaire de tâches)
- Le nom de l'auteur de l'US est clairement indiqué dans le backlog
- Les US sont estimées en terme de valeur pour le client.
- Les US sont numérotées et prioritisées dans le backlog. Il faut pouvoir voir toutes les US dans une liste ordonnées.
- Les US contienne un titre de forme : "en tant que …"
- Un nombre significatif d'US parmi les plus prioritaires possèdent une description complète.
- Une US analysée comporte : un nom correct, une description textuelle claire et complète accompagnée de maquettes, les critères d'acceptation ( ainsi - qu'une découpe en tâche technique avant de l'implémenter).
- L'apparence de l'interface utilisateur de la US est précisée : emplacement/navigation, layout, maquettes, …
- Les dépendances techniques de la US sont précisées : prérequis, endpoints API, tables de la DB, librairies utilisées, …
- Les US sont estimées en terme de complexité (par exemple, durée estimée en heure)
- Les US sont bien découpées. (Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.) ]