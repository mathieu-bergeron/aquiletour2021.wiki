# Sprint hors-série

Entre le jalon02 et le jalon03

## Démo du jalon02

Il faut se connecter avec ce lien, sinon vous verrez pas tout!

* http://mon-implication.ca/?nojs&userId=bob&authToken=bobToken

## Nouveau nom du site: `aiguilleur.ca`!


## Objectifs

* Marwane: 
    * Compléter le message `AddStudentCsv` avec un `queueId`
        * à obtenir d'un Url comme `/csv?queueId=3C6`
    * En réaction à un message `AddStudentCsv`
        * parser le `.csv` de ColNet (`message.getCsvString()`)
        * modifier les bons modèles en conséquence
* Joseph: 
    * continuer à ajuster les espacements 
    * finaliser les modals de connexion
    * vérifier l'affichage mobile sur un vrai téléphone
        * ouvrir le port 8080 dans le pare-feu (ou déactiver temporairement le pare-feu)
        * ouvrir `IP_ORDI:8080` sur le téléphone (connecté WIFI de la maison)
* Benjamin: 
    * reconception dans Ntro: 
        * Placer `Ntro` et `InitializationTask` dans le paquet `services`
            * mettre les méthodes `register` en package-private
        * Utiliser la forme `Ntro.service()` pour tous les services:
            * `Ntro.jsonParser()` plutôt que `JsonParser`
            * `Ntro.localStore()` plutôt que `LocalStore`
            * `Ntro.networkStore()` plutôt que `NetworkStore`
            * `Ntro.memoryStore()` plutôt que `MemoryStore`
            * `Ntro.collections()` plutôt que `NtroCollections`
            * etc.
    * ajouter ~10 méthodes courantes de jQuery à HtmlElement et HtmlElements
        * p.ex. `insertAfter` et `animate`
    * au passage?
        * modeler HtmlElement plutôt sur JQuery (une collection par défaut)?
        * supporter les lambdas?
* `mbergeron`: 
    * dette technique: sérialisation Json 
    * messages client-serveur + continuer chargements dynamique des modèles
* `mroussel`: 
    * Serveur SMTP directement sur serveur OVH
    * Docker postfix utilise le serveur OVH comme relais
        * la config est copié de ~/.aquiletour/XXX.conf
        * (autrement dit, c'est secret à chaque usager, c'est pas dans le Git)
    * Acheter `aiguilleur.ca`
* `nleduc`: 
    * module Git: gestions des tâches


## Pas de rencontres ou d'élu de la semaine

* Nicolas est disponible pour des questions sur le `csv` ou Docker
* Mathieu est disponible pour des questions par Teams
