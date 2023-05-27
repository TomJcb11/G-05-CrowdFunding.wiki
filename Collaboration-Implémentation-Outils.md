# Organisation du groupe

L'équipe se tient en contact via des outils tels que Teams et Discord, et a mis en place des débriefings pré et post coaching. Les séances de travail sont essentiellement réalisées en appel, afin que chacun connaisse ses tâches et puisse communiquer ses avancées sur le projet.

# Outils utilisés

## Git 
Nous utilisons Git à laide de [GitHub](https://github.com/TomJcb11/G-05-CrowdFunding) et de GitHub Desktop pour l'avancement du code. Chaque personne a sa propre branche au sein du projet et quand nous avons fini nos tests et que tout fonctionne, nous pouvons merger notre branche à la branche main.

attention remarque : nous avons attendu un peu trop longtemps avant de merge nos branches ce qui nous a amené à résoudre d'importants conflits. Nous retiendrons donc pour la prochaine fois de merge plus souvent de plus petit morceau de code. 



## Gestionnaire de tâches
Le groupe utilise principalement [Trello](https://trello.com/b/bsMM6HTV/us) pour gérer ses tâches. Sur le Trello, nous pouvons retrouver les US et quelle personne se charge de la produire. De plus, nous avons des fiches liées aux coachings pour pouvoir suivre point par point l'avancée des prochains coachings.
Nous avons plusieurs types de fiches :
* les fiches **To Do**:<br>
    les choses qui sont encore à faire 
* les fiches **Doing**:<br>
    les choses que nous avons commencées et dont nous sommes en cours de réalisation
* les fiches **To Review**:<br>
    les choses que nous avons commencées, mais dont toute la réalisation n'a pas encore été validé ou rester à être validé 
* les fiches **To Test**:<br>
    les US terminés qui devront être testées  
* les fiches **Done**:<br>
    les choses que nous avons terminées et qui sont validées

## Gestionnaire de temps
Pour la gestion du temps, notre équipe a choisi l'application Clockify, car il nous apporte une gestion du temps détaillé, il permet des données précises sur les performances de l'équipe, l'avancement de chaque utilisateur et son développement. Il nous permet grâce à, ses graphiques mettre le point sur les zones ou l'équipe est en retard ou voir l'avancement même d'une tâche donnée. Très facile d'utilisation et à une extension sur Google chrome qui permet la prise en main et le démarrage du temps plus rapide.
Notre [Clockify](https://app.clockify.me/dashboard)

## Outils de communication et de partage
Pour les outils de communications, nous avons choisi principalement DISCORD pour sa grande popularité (nous étions certains que chaque personne avait un compte), il est accessible d'utilisation grâce à son interface utilisateur très interactive, ses fonctionnalités très polyvalente
(création de salon vocaux ou textuelles, partages de fichiers) il nous permet donc d'envoyer des photos, des fichiers et les liens utiles dont nous avons besoin. 
Pour tout ce qui est partagé et travaille partagé, nous avons utilisé GitHub pour sa grande facilité de partage de dossier, il nous permet de modifier chacun de son côté sans avoir à nous concerter. Il permet aussi de faire des appels de groupe et de partager nos écrans afin que tout le monde puissent voir l'avancement et ainsi facilite l'entraide entre coéquipier.

## Outils de développement

Pour ce projet, toute notre équipe utilise Visual Studio Code comme principal outil. Les raisons sont multiples :
Open source : il est totalement gratuit.
* Il offre une grande variété de thèmes et d'extensions pour répondre à nos besoins. De plus, on peut le personnaliser.
* Il est multiplateforme, ce qui signifie que si une personne utilise MAC OS ou LINUX, cela n'aura aucun impact sur le projet.
* La productivité : grâce à des fonctionnalités telles que la coloration syntaxique, l'autocomplétion, la navigation de code, la gestion de version intégrée et le débogage, nous sommes en mesure de travailler plus efficacement.
* Intégration avec d'autres outils : Visual Studio Code s'intègre bien avec d'autres outils de développement tels que Git, GitHub, etc. Cela nous permet de travailler plus facilement et plus efficacement.

Ensuite, nous utilisons l'extension GitHub Copilot pour ces raisons :
*La rapidité : il génère des lignes de code avec précision, ce qui nous permet de gagner du temps.
*La productivité : en nous aidant à coder, cela nous permet d'avancer plus rapidement dans notre travail.


## Autres outils

Nous utilisons également ChatGPT pour ces raisons :
* Les réponses rapides et précises.
* La disponibilité : cette IA nous permet de poser des questions à tout moment, 24h/24.
* La polyvalence : ChatGPT peut répondre à une grande variété de questions sur des sujets tels que les sciences, la technologie et bien d'autres.
* Tout en nous montrant le chemin à suivre pour arriver à notre but, ChatGPT nous permet également d'apprendre, car il nous explique tout de A à Z dans un langage très simple.


# Qualité du code

Pour la s'assurer de la qualité de notre code on a configurer un linter. Le linter utilisé pour notre projet est eslint, 2 configuration différente on été utiliser une pour le backend et une pour le frontend.

Voici la configuration du backend : 

Sur eslint : 
- Indentation avec tabulation
- Les strings sont en double guillemets
- Toujours point virgule à la fin

Convenue par le groupe : 
- Le code sera en anglais (variable, fonctions, etc...)
- Commenter en anglais également
- Chaque fonction devra être commenter

Voici la configuration du frontend : 

Sur eslint : 
- Indentation avec 4 espaces
- Les strings sont en simple guillemets
- Toujours point virgule à la fin

Pour ce qui est du reste le groupe a convenues les conventions que le backend.

> _[Explication des conventions de codage, description des outils de "linting" et de tout ce qui a été mis en place pour s'assurer de la qualité du code produit.]_