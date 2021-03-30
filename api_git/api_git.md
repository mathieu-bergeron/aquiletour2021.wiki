<!-- :nmap <tab> :w !markdown2 % > api_git.html; sh ~/bin/rafraichir_firefox.sh<enter><enter> -->

# API module Git
     
## Types de messages

1. Tableau de bord `== msg ==>` Module Git
    * un *message* vers le module Git
    * POST à `/_git_api` avec le JSON du message (dans le body)
    * réponse: 200 OK

```diff
+ Pourrait retourner d'autres codes HTTP, s'il y a eu un probleme avec la demande.
+ Exemple: 500 Acces a la DB impossible, 304 Entree existe deja (ajout) ou n'existe pas (retrait), etc
+ Peut contenir une description dans le Body (304 n'a pas de Body)
```

1. Tableau de bord `<== msg ==` Module Git
    * un *message* vers le tableau de bord
    * POST à `/_messages/http/` avec le JSON du message (dans le body)
    * réponse: 200 OK
    
```diff
+ OK
```

1. Tableau de bord `== req ==>` Module Git
    * une *requête* vers le module Git
    * POST à `/_git_api` avec le JSON du message (dans le body)
    * réponse: 200 OK + dans le body:
        * le JSON d'un modèle

```diff
+ Ici aussi les reponses HTTP pourraient etre differentes de 200
+ En fait, pourquoi faire la difference entre un message et une requete... c'est la meme chose.
```

## Messages

### `RegisterExercise` 


* Tableau de bord `== msg ==>` Module Git
* Envoyé à chaque fois qu'un prof ajoute un exercice de type Git au calendrier de cours
* JSON du message

    <pre>
    {
        "_C": "RegisterExercise",
        "courseId": "mathieu.bergeron/StruDon",
        "exercisePath": "/TP1/Exercice 1"
        "sourceFolderPath": "/tp01/exercice01",
        "completionKeywords": "Exercice 1",
    }
    </pre>

```diff
! courseId devrait etre le numero du cours (420-ZF5).  Il faut aussi specifier la session et le groupe
- Le module Git ne fera pas la gestion des templates des cours.
- Si tu veux utiliser des templates de cours tu enverras une serie d'ajout d'exercices lorsque le prof le clonera pour un groupe particulier.
# La modification du template ne doit pas avoir d'impact sur les cours deja crees.
+ Dans le cas de depots pour chaque etape, on aura?
+       "exercisePath": "Etape 1/TP1/Exercice 1"
+       "depotPath": "Etpae 1"
+       "sourceFolderPath": "/tp01/ex01",
+ Si on a un depot associe a "Etape 1".  Je dois savoir si le code est dans le depot principal ou un sous-depot
# Pour le completion Keyword, ce sera un match exact au debut du commentaire du Commit.
@@ TOUTES LES OPERATIONS SUR LES EXERCICES DEMANDENT DE RECHARGER TOUTES LES DONNEES, car les informations sur les commit peuvent changer
```

### `DeRegisterExercise` 

* Tableau de bord `== msg ==>` Module Git
* Comme `RegisterExercise`, mais pour supprimer l'exercice

```diff
+ ModifyExercise ? Si le prof modifie le sourceFolder par exemple?
+ Il faut l'ancienne et la nouvelle description de l'exercice
```

### `RegisterRepo` 


* Tableau de bord `== msg ==>` Module Git
* Envoyé à chaque fois qu'un étudiant ajoute une URL Git dans son calendrier de cours
* JSON du message

    <pre>
    {
        "_C": "RegisterRepo",
        "courseId": "nicolas.leduc/IntroProg",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "bob.berancourt",
        "exercisePath": "/Semaine 01/Atelier 1/Exercice 4"
        "repoUrl": "https://github.com/test/test.git",
    }
    </pre>

```diff
+ courseId devrait etre le sigle du college (420-ZC6)
+ l'ID de l'etudiant devrait etre son numero de DA
+ Le reste est OK
```

### `DeRegisterRepo` 

* Tableau de bord `== msg ==>` Module Git
* Comme `RegisterRepo`, mais pour supprimer le dépôt

```diff
+ OK, mais s'il y a un historique d'associe, tout sera perdu
+ Seulement pour le prof?  Peut permettre de reutiliser le meme depot d'une session a l'autre
```

### `OnClone` 

* Tableau de bord `<== msg ==` Module Git
* Envoyé après avoir cloné un dépôt
* JSON du message

    <pre>
    {
        "_C": "OnClone",
        "courseId": "nicolas.leduc/IntroProg",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "bob.berancourt",
        "exercisePath": "/Semaine 01/Atelier 1/Exercice 4"
    }
    </pre>

```diff
+ courseId doit etre le code du cours
+ studentId est le numero de DA (7 chiffres?)
+ exercicePath?  Celui associe au depot tu veux dire? ( / pour depot a la racine ) 
+ Car le clone n'est pas associe a un exercice particulier
```

### `OnCloneFailed` 

* Tableau de bord `<== msg ==` Module Git
* Envoyé si cloner un dépôt a échoué
* JSON du message

    <pre>
    {
        "_C": "OnCloneFailed",
        "courseId": "nicolas.leduc/IntroAlgo",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
        "exercisePath": "/Semaine 01/Atelier 1/Exercice 4"
    }
    </pre>

```diff
+ courseID...
+ Le reste est OK
```

### `OnNewCommits` 

* Tableau de bord `<== msg ==` Module Git
* Envoyé après un pull
* JSON du message

    <pre>
    {
        "_C": "OnNewCommits",
        "courseId": "mathieu.bergeron/StruDon",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
		"commits": [
			{
				"_C": "Commit",
				"exercisePath": "/Étape 1/Atlier 4/Exercice 2",
				"modifiedFiles": [
					"/src/atelier4/Exercise2.java",
					".project"
				],
				"estimatedEffort": 34,
				"commitMessage": "Blah Blah",
				"timeStamp": "1615215942"
			},
			{
				"_C": "Commit",
				"exercisePath": "/Étape 2/Atelier 2/Exercice 4",
				"modifiedFiles": [
					"/atelier2/src/atelier2/Exercise4.java",
					".project"
				],
				"estimatedEffort": 34,
				"commitMessage": "Blah Blah",
				"timeStamp": "1615215942"
			}
		]
    }
    </pre>

```diff
+ courseId...
+ Je propose d'ajouter les commitId (40 Hex) et le lastCommitId afin de savoir si le tableau de bord n'en a pas manque
+ L'effort sera pour chaque fichier
+ L'exercicePath est pour chaque fichier (Ex: .project ne fait pas partie de l'exercice 2)
+ Je peux ajouter le message resume du Commit
+ On pourrait indiquer si c'est un commit final d'un exercice?
```

### `OnExerciseCompleted` 

* Tableau de bord `<== msg ==` Module Git
* Envoyé après un pull si un des commentaires de commit match les `completionKeywords` d'un exercice
* JSON du message

    <pre>
    {
        "_C": "OnExerciseCompleted",
        "courseId": "mathieu.bergeron/StruDon",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
        "exercisePath": "/TP1/Exercice 1"
    }
    </pre>

```diff
+ courseId...
+ ExercicePath est celui a partir de la racine du calendrier? (cas des sous-depots)
+ OK pour le reste
```

### `GetCommitsForPath` 

* Tableau de bord `== req ==>` Module Git
* JSON de la requête

    <pre>
    {
        "_C": "GetCommitsForPath",
        "courseId": "mathieu.bergeron/StruDon",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
        "exercisePath": "/TP1/Exercice 1"
    }
    </pre>

* NOTE:
     * `/` : tous les commits
     * `/TP1` : les commits des exercices dont le chemin commence par `/TP1`

* Réponse: un modèle `CommitListModel`

```diff
+ courseId...
+ ExercicePath a partir de la racine du calendrier?
+ / tous les commits de quel depot? Seulement depot principal ou tous les sous depots?
```

### `GetCommitsForPathAndTimePeriod` 

* Tableau de bord `== req ==>` Module Git
* JSON de la requête

    <pre>
    {
        "_C": "GetCommitsForPathAndTimePeriod",
        "courseId": "mathieu.bergeron/StruDon",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
        "exercisePath": "/TP1/Exercice 1",
        "fromDate" : 1615215942,
        "toDate" : 1615216442
    }
    </pre>

* Réponse: un modèle `CommitListModel`

```diff
+ Meme commentaire que precedent
```

### `GetLateStudents`

* Tableau de bord `== req ==>` Module Git
* JSON de la requête

    <pre>
    {
        "_C": "GetLateStudents",
        "courseId": "mathieu.bergeron/StruDon",
        "semesterId": "H2021",
        "groupId": "01",
        "studentId": "1234500",
        "exercisePath": "/TP1/Exercice 1",
        "deadline": 1615215942
    }
    </pre>

* Réponse: un modèle `LateStudentsModel`

```diff
+ courseId...
- Pas de studentId dans cette requete :)
+ Exercice path de la racine du calendrier?
```

### `GetStudentSummaries`

* Tableau de bord `== req ==>` Module Git
* JSON de la requête

        <pre>
        {
            "_C":"GetStudentSummaries",
            "courseId": "nicolas.leduc/IntroProg",
            "semesterId": "H2021",
            "groupId": "01",
            "exercisePath": "/Semaine 01/Atelier 1/Exercice 4"
        }
        </pre>

* Réponse: un modèle `StudentSummariesModel`

```diff
+ courseID...
+ Exercice path de la racine du calendrier?
```

## Modèles

### `CommitListModel`

<pre>
{
	"_C": "CommitListModel",
    "courseId": "nicolas.leduc/IntroProg",
    "semesterId": "H2021",
    "groupId": "01",
    "studentId": "1234500",
	"fromDate": 16152151235,
	"toDate": 1615215942,
	"commits": {
		"_C": "ObservableCommitList",
		"value": [
			{
				"_C": "Commit",
				"exercisePath": "/etape1/atelier4/exercice2",
				"modifiedFiles": [
					"/src/atelier4/Exercise2.java",
					".project"
				],
				"estimatedEffort": 34,
				"commitMessage": "Blah Blah",
				"timeStamp": 1615215942
			},
			{
				"_C": "Commit",
				"exercisePath": "/etape1/atelier1/exercice3",
				"modifiedFiles": [
					"/src/atelier2/Exercise3.java",
					"REAMDE.md"
				],
				"estimatedEffort": 2,
				"commitMessage": "Blih blih",
				"timeStamp": 1715215942
			}
		]
	}
}
</pre>

```diff
+ courseId...
+ Je propose d'ajouter les commitId (40 Hex)
+ L'effort sera pour chaque fichier
+ L'exercicePath est pour chaque fichier (Ex: .project ne fait pas partie de l'exercice 2)
+ Je peux ajouter le message resume du Commit
+ On pourrait indiquer si c'est un commit final d'un exercice? avec le exercicePath correspondant
```

### `LateStudentsModel`

<pre>
{
    "_C":"LateStudentsModel",
    "semesterId":"H2021",
    "groupId":"01",
    "exercisePath":"/etape1/atelier4/exercice5",
    "deadline": 1615215942
    "studentIds": ["1234567","7654321"]
}
</pre>

```diff
+ Il manque le courseId :)
+ On identifie les etudiants sans commit ou sans commit final ou les 2?
```

### `StudentSummariesModel`

<pre>
{
    "_C":"StudentSummariesModel",
    "semesterId":"H2021",
    "groupId":"01",
    "exercisePath":"/etape1/atelier4/exercice5",
    "summaries": [
        {
            "_C":"StudentSummary",
            "studentId":"1234567",
            "lastCommit": 1615215123,
            "exerciseCompleted: true
        },
        {
            "_C":"StudentSummary",
            "studentId":"7654321",
            "lastCommit": 1615215123,
            "exerciseCompleted: false
        }
    ]
}
</pre>

```diff
+ courseId
+ Devrait-on fournir des infos par rapport au deadline?
+ lastCommitBeforeDeadline, exerciceCompletedBeforeDeadLine
```