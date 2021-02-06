# Jalon 02

## Pages et actions

### Racine

* `/` : 
    * **si connecté**: se comporter comme `/dashboard`
    * **sinon**: page de connexion (pas de menu)
* `/?userId=ID&authToken=TOKEN` : 
    * se connecter comme l'usager `ID` s'il existe
    * **sinon**: se comporter comme `/`

### Tableau de bord

* `/dashboard` : 
    * liste de cours selon l'usager courant
    * **si étudiant**:
        * une carte pour chaque cours avec:
            * titre du cours
            * **si rendez-vous**: 
                * texte: *j'ai rendez-vous à XXX*
            * **sinon prof disponible**: 
                * texte: *prof disponible à XXX*
                * bouton *je prends rendez-vous*
            * **sinon**: 
                * texte: *prof non-disponible*
    * **si prof**:
        * une carte pour chaque cours-groupe avec:
            * titre du cours (lien vers la file d'attente)
            * numéro du groupe
            * le nombre de rendez-vous pour ce cours-groupe
* `/dashboard?askForAppointment` : 
    * créer un rendez-vous
    * revenir à dashboard

### File d'attente

* `/queue?queueId=ID` : 
    * la liste de billets pour la file `ID`

## Base de données

## Logique de l'application

## asdf

