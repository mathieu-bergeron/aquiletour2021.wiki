# API module Git

## Types de messages

1. Tableau de bord `== msg ==>` Module Git
    * un *message* vers le module Git
    * POST à `/_git_api` avec le JSON du message (dans le body)
    * réponse: 200 OK

1. Tableau de bord `<== msg ==` Module Git
    * un *message* vers le tableau de bord
    * POST à `/_messages/http/` avec le JSON du message (dans le body)
    * réponse: 200 OK

1. Tableau de bord `== req ==>` Module Git
    * une *requête* vers le module Git
    * POST à `/_git_api` avec le JSON du message (dans le body)
    * réponse: 200 OK + dans le body:
        * le JSON d'un modèle

## Modèles

## Messages
