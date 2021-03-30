<!-- :nmap <tab> :w !markdown2 % > api_git.html; sh ~/bin/rafraichir_firefox.sh<enter><enter> -->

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
- Test de couleur
+ vert
= couleur
```

### `DeRegisterExercise` 

* Tableau de bord `== msg ==>` Module Git
* Comme `RegisterExercise`, mais pour supprimer l'exercice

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

### `DeRegisterRepo` 

* Tableau de bord `== msg ==>` Module Git
* Comme `RegisterRepo`, mais pour supprimer le dépôt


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
