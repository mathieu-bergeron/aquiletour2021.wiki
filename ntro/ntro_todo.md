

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

## TODO) `NtroTask` avec file d'attente de message

1. Comme ça on pourrait recevoir plusieurs messages dans le graphe
    * et exécuter équivaut à consommer un seul message


