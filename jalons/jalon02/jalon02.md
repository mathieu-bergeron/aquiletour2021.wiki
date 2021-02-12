# Jalon02

## Vue d'ensemble

* On a 7 jalons

* On met en ligne une nouvelle version à chaque jalon

* Plan de match pour l'instant:
    * jalon01: prototype en ligne
    * jalon02: billetterie minimalement fonctionnelle
    * jalon03: ajout de la connexion usager + améliorer la billetterie
    * jalon04: ajout du calendrier de cours
    * jalon05: intégration du module Git
    * jalon06: config prod finale (p.ex. mongoDB, https)
    * jalon07: finition (+ écrire rapports de stage)

## Objectifs du jalon02

* Marwane: 
    * le code Java pour les pages ci-bas
    * tests Selenium pour le comportement ci-bas
* Joseph: le code HTML/CSS pour les pages ci-bas
* Benjamin: billets pour l'implantation et le débogage Ntro 
* `m̀bergeron`: modèles et logique d'application
* `mroussel`: déployer un serveur SMTP et configurer le DNS
* `nleduc`: 
    * données de tests + dépôt Git de tests
    * tester les webhook de GitHub, GitLab, AzureDevOps, etc.


## Pages et actions

### `aquiletour.ca` ou `/`

* **si non-connecté**:
    * page d'accueil avec slideshow qui sert de petit tutoriel
        * *cliquer ici pour mes cours*
        * *cliquer ici pour mes cours*
* **si connecté**:
    * se comporte comme `/mescours`

### `/mescours`

* Liste des cours pour l'usager connecté
* **si prof**:
    * bouton *Ajouter un cours*
* **si étudiant**:
    * une carte pour chaque cours avec:
        * titre du cours
        * *si rendez-vous*: 
            * texte: *j'ai rendez-vous à XXX*
        * *prof disponible*: 
            * texte: *prof disponible à XXX*
            * bouton *je prends rendez-vous*
        * *sinon*: 
            * texte: *prof non-disponible*

### `/billetteries`

* Liste des profs avec billetterie ouverte
    * pour chaque prof, on peut cliquer pour voir quelle billetterie est ouverte
* Triée par les billetteries les plus occupées
* Un peu d'info pour chaque billetterie
    * nom du cours, nom du prof
    * nombre de billets répondus à date

### `/billetteries/IdDuCours`

* Liste des billets pour le cours `IdDuCours`
* Pour chaque billet
    * nom et prénom de l'étudiant
* **si prof**: 
    * bouton X pour effacer le billet
        * `/billetteries/IdDuCours?delete=Id`
    * bouton || (flèche haut/bas) pour déplacer le billet
        * `/billetteries/IdDuCours?move=Id1&before=Id2`
        * `/billetteries/IdDuCours?move=Id1&after=Id2`
    * bouton pour fermer la billetterie
        * `/billetteries/IdDuCours?close`

### `/usagers`

* Liste d'usager avec rôle (prof ou étudiant)
* Pour chaque usager
    * ajouter l'usager à une billetterie en particulier (avec dropdown de la liste de billetterie)
        * `/usagers?addUser=Id&to=IdDuCours`

### Bouton *connexion*

* Lance la bande-dessinée de connexion (faite à partir de modal)

<center>
<img width="75%" src="/mathieu-bergeron/aquiletour2021/wiki/jalons/jalon02/connexion.png"/>
</center>


## Base de données

## Logique de l'application


## Idées pour plus tard

* Récompenser l'utilisation de la billetterie avec des trophées
    * prof et étudiant qui répondent le plus
    * commentaires sur les billets les plus appréciés
        * p.ex. mon commentaire sur l'atelier 2 a été aimé 

* PAS DE DOWNVOTE


