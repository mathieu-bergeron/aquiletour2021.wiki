

## Spec du `MessageFactory`

1. Chaque client doit pouvoir envoyer un message
    * en JavaFx, on veut envoyer un message à partir de n'importe quel Thread
1. Quand c'est une tâche
    * "recevoir" un message équivaut à débloquer la tâche de reception et exécuter vers l'avant
    * si la tâche est déjà débloquée, on relance vers l'avant quand même
1. Sur le Backend, il pourrait y avoir un seul récepteur pour ce message
    * le Thread Backend qui traite les messages un après l'autre
1. S'il n'y a pas de recepteur dans le MessageFactory, on relait le message au serveur

NOTE: le cas difficile est sur le serveur:

1. Un message comme `ShowQueueMessage` doit uniquement être acheminé au récepteur
   de la requête en cours
    * donc le récepteur est spécifique au `rootController` de cette requête
1. Un message comme `AddCourse` doit être envoyer au Backend
    * il pourrait aussi être reçu via un WebSocket

### Solution possible?

1. On a un `GlobalMessageFactory` qui est unique au processus (que ça soit serveur ou client)
    * donc partagé entre tous les thread
1. On a un `LocalMessageFactory` qui est à l'intérieur du thread courant
1. Quand le thread courant est créé (ou quand le `rootController` est créé), on enregistre le `LocalMessageFactory` auprès du
  `GlobalMessageFactory`
    * IMPORTANT: il faut absolument le détuire ensuite!
1. Dans une vue, quand on fait `LocalMessageFactory.getInstance()`, ça retoure
   le factory qui est spécifique au thread courant
1. Quand le `LocalMessageFactory` est capable de recevoir le message, ça s'arrête là
1. Sinon, c'est transféré au `GlobalMessageFactory` qui peut relayer p.ex. à un autre thread

NOTE: 

* La Spec du `MessageFactory` est liée à la notion de thread qu'il faut définir pour le Backend
    * le `NtroRootController` s'exécute dans le Thread principal (du client ou de la requête)
    * le `NtroBackend` s'exécute dans son propre Thread (dans un `NtroWorkerThread`?)
        * méthode `runLater()` pour mettre en file d'attente
        * notion de priorité? les messages d'abord (car le client attend) et ensuite les runnable

NOTE:

* il faut être compatible avec l'API `Web Workers` si on veut que ça fonctionne via JSweet


## TODO) `NtroTask` avec file d'attente de message

1. Comme ça on pourrait recevoir plusieurs messages dans le graphe
    * et exécuter équivaut à consommer un seul message


