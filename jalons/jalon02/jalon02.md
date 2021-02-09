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


## Gérer la connexion

<center>
<img width="75%" src="/mathieu-bergeron/aquiletour2021/wiki/jalons/jalon02/connexion.png"/>
</center>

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

### Racine

`/` : 

* *si connecté*: se comporter comme `/dashboard`
* *sinon*: page de connexion (pas de menu)


`/?userId=ID&authToken=TOKEN` : 

* se connecter comme l'usager `ID` s'il existe
* *sinon*: page de connexion avec message d'erreur

### Tableau de bord

`/dashboard` : 

* *si pas connecté*: se comporte comme `/`
* menu + liste de cours selon l'usager courant
* *si étudiant*:
    * une carte pour chaque cours avec:
        * titre du cours
        * *si rendez-vous*: 
            * texte: *j'ai rendez-vous à XXX*
        * *prof disponible*: 
            * texte: *prof disponible à XXX*
            * bouton *je prends rendez-vous*
        * *sinon*: 
            * texte: *prof non-disponible*
* *si prof*:
    * une carte pour chaque cours-groupe avec:
        * titre du cours 
        * numéro du groupe
        * le nombre de rendez-vous pour ce cours-groupe
    * cliquer sur la carte ouvre la file d'attente
        * le prof devient disponible

`/dashboard?askForAppointment` : 

* créer un rendez-vous
* revenir à dashboard

### File d'attente

`/queue/COURSE_ID/GROUP_ID` : 

* menu + la file d'attente pour un cours-groupe
* *si connecté ET prof propriétaire*:
    * possibilité d'effacer et déplacer les rendez-vous

`/queue/COURSE_ID/GROUP_ID?delete=ID`:

* retirer un rendez-vous

`/queue/COURSE_ID/GROUP_ID?move=ID_A&before=ID_B` : 

`/queue/COURSE_ID/GROUP_ID?move=ID_A&after=ID_B` : 

* déplacer un rendez-vous 

Pour toute modification aux rendez-vous:

* recalculer les heures de rendez-vous
* mettre à jour les modèles des étudiants affectés

## Base de données

## Logique de l'application

