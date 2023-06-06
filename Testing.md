# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 

[Idem] 

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Etudiant 1 Jacob Thomas

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

### Jasmine Testing - Unit and Integration Tests

#### Test 1: should create the navbar
- Technology: Jasmine
- Objective: Vérifie si le composant Navbar a été créé avec succès.
- Raison: S'assurer que le composant est initialisé correctement.
- Type de test: Test unitaire
- Entrée: -
- Sortie attendue: Le composant Navbar existe.

#### Test 2: should render the home component
- Technology: Jasmine
- Objective: Vérifie si le composant Home est rendu dans le Navbar.
- Raison: Vérifier que le composant Home est inclus correctement dans le Navbar.
- Type de test: Test unitaire
- Entrée: -
- Sortie attendue: Le composant Home est rendu dans le Navbar.

#### Test 3: should navigate to "/my-project" when "Mes Projets" link is clicked
- Technology: Jasmine
- Objective: Vérifie si la navigation vers "/my-project" est déclenchée lors du clic sur le lien "Mes Projets".
- Raison: S'assurer que la navigation se produit correctement lorsque le lien est cliqué.
- Type de test: Test unitaire
- Entrée: Clic sur le lien "Mes Projets"
- Sortie attendue: La navigation vers "/my-project" est déclenchée.

#### Test 4: should render the dropdown component
- Technology: Jasmine
- Objective: Vérifie si le composant Dropdown est rendu dans le Navbar.
- Raison: Vérifier que le composant Dropdown est inclus correctement dans le Navbar.
- Type de test: Test unitaire
- Entrée: -
- Sortie attendue: Le composant Dropdown est rendu dans le Navbar.

#### Test 5: should show the dropdown options on mouse enter
- Technology: Jasmine
- Objective: Vérifie si les options du dropdown sont affichées lors du survol de la souris.
- Raison: Vérifier que les options du dropdown sont visibles lorsqu'on survole le menu.
- Type de test: Test d'intégration
- Entrée: Événement de survol de la souris (mouseenter)
- Sortie attendue: Les options du dropdown sont affichées.

#### Test 6: should hide the dropdown options on mouse leave
- Technology: Jasmine
- Objective: Vérifie si les options du dropdown sont masquées lorsqu'on quitte le survol de la souris.
- Raison: S'assurer que les options du dropdown sont cachées lorsque l'utilisateur quitte le survol du menu.
- Type de test: Test d'intégration
- Entrée: Événement de quitter le survol de la souris (mouseleave)
- Sortie attendue: Les options du dropdown sont masquées.



## Etudiant 2 Alex Apostolidis

### Création de projet

#### Les tests unitaires

Création de projet avec un envoie d'objet à l'api : 

- Technologie : Jasmine
- Objectif : Vérifié si des entrées valides on été rentré si elles sont envoyées à l'api
- Raison : Que un utilisateurs puisse crée un projet
- Entrée : nom du projet (string), description du projet (string), objectif à atteindre du projet (integer), date de fin du projet (date), photo du projet (suite d'octet)
- Sortie attendue : nom du projet (string), créateur du projet (integer) --> auto complété, description du projet (string), status_projet (integer) --> auto complété, objectif à atteindre du projet (integer), photo du projet (suite d'octet), date de fin du projet (date)

Dans ce test des informations sont auto complété car ce sera des valeurs que l'utilisateur ne doit pas entrée.

Création de projet avec un mauvais envoie d'objet à l'api : 

- Technologie : Jasmine 
- Objectif : Vérifié que l'objet n'est pas envoyé à l'api si les entrées ne sont pas valides
- Raison : Avoir une base de données cohérente et structurée afin que le reste du site ne crash pas
- Entrée : nom du projet (undefined), description du projet (string), objectif à atteindre du projet (integer), date de fin du projet (date), photo du projet (suite d'octet)
- Sortie attendue : Throw Error ('Missing fields')

#### Les test d'intégration 

Connexion au site avec un envoie d'objet à l'api : 

- Technologie : Jasmine
- Objectif : Vérifié que l'utilisateur puisse se connecter correctement au site et qu'un jwt est stocké dans les cookies et son id
- Raison : Afin que l'utilisateur puisse utilisé correctement le site web
- Entrée : email (string), password (string)
- Sortie attendue : stockage du jwt dans les cookie et l'id également, redirection vers la home page

Laisse un champ vide dans le formulaire : 

- Technologie : Jasmine
- Objectif : Vérifié que le site web ne laisse pas l'utilisateur laisser des champs vides
- Raison : Gardée une base de données structurée et cohérente afin de ne pas faire crash le reste du site
- Entrée : email (vide), password (string)
- Sortie attendue : vérifie si la classe ng-invalide est présente sur le champ si oui envoie true


## Etudiant 3 Louis Delaunois  
> [fichier de test](frontend/src/app/donation/donation.component.spec.ts)

| Numéro du Test | Description | Valeurs d'Input | Valeurs d'Output | Technologie de Test |
| -------------- | ----------- | --------------- | ---------------- | ------------------ |
| 1 | Le composant doit être créé correctement | N/A | Vérifie si le composant a été créé | Jasmine, Angular Testing Utilities |
| 2 | `getStats` doit être appelé lors de l'initialisation du composant (ngOnInit). Les variables `count` et `recolte_projet` du composant doivent être mises à jour avec les valeurs retournées par la fonction `getStats` | N/A | `count`: 5, `recolte_projet`: 500 | Jasmine, Angular Testing Utilities |
| 3 | La soumission du formulaire avec une réponse de statut 200 doit appeler `submitDonation` et réinitialiser le formulaire. Le routeur doit naviguer vers "/" | `montant_don`: 100, `message_don`: 'Great work!', `mode_paiement`: 'Paypal' | `montant_don`: 0, `message_don`: '', `mode_paiement`: 'Bancontact' | Jasmine, Angular Testing Utilities |
| 4 | La soumission du formulaire avec une réponse de statut qui n'est pas 200 doit appeler `submitDonation` et réinitialiser le formulaire | `montant_don`: 100, `message_don`: 'Great work!', `mode_paiement`: 'Paypal' | `montant_don`: 0, `message_don`: '', `mode_paiement`: 'Bancontact' | Jasmine, Angular Testing Utilities |
| 5 | `getStats` doit être appelé pour rafraîchir les statistiques après la soumission du formulaire. Les variables `count` et `recolte_projet` du composant doivent être mises à jour avec les nouvelles valeurs retournées par la fonction `getStats` | `montant_don`: 100, `message_don`: 'Great work!', `mode_paiement`: 'Paypal' | `count`: 10, `recolte_projet`: 1000 | Jasmine, Angular Testing Utilities |

## Etudiant 4

