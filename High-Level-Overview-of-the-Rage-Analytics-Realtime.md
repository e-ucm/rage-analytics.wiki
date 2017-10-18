A High Level Overview of the data model for the Backend 2.0 infrastructure is represented in the following figure:

![image1](https://user-images.githubusercontent.com/5658058/31728693-450e109a-b42d-11e7-9da9-d1aa36114606.png)

**IN:**

A flow of traces conform the input of the analysis with the following format:

```json
{

  “statement”: “xAPI statement object collected”,

   “gameId”: “identifier of the game in case is needed for the analysis”,

   “versionId”: “identifier of the version in case is needed for the analysis”,

   “classId”: “identifier of the class in case is needed for the analysis”,

   “activityId”: “identifier of the activity in case is needed for the analysis”,

   “gameplayId”: “identifier of the player gameplay in case is needed for the analysis”,

   “session”: “the current attempt count of the gameplay”,

   “out”: “flattened JSON object from the xAPI Statement”

}
```

**OUT:**

The output of the default analysis is composed by two streams:

**Historical Traces Logs:**

List of traces with the same format as the IN flow but with an additional field “stored”:

```json
{

  “statement”: “xAPI statement object collected”,

   “gameId”: “identifier of the game in case is needed for the analysis”,

   “versionId”: “identifier of the version in case is needed for the analysis”,

   “classId”: “identifier of the class in case is needed for the analysis”,

   “activityId”: “identifier of the activity in case is needed for the analysis”,

   “gameplayId”: “identifier of the player gameplay in case is needed for the analysis”,

   “session”: “the current attempt count of the gameplay”,

   “out”: “flattened JSON object from the xAPI Statement”,

   “stored”: “timestamp of the moment the document has been stored”

}
```

**Current Gameplay State:**

        List of documents, one document per player. A snapshot of the current state (aggregated core xAPI Serious Games Profile attributes)  of the behaviour of each player is stored with the following format:

```
{
        "gameplayId": "123432234...",
        "name": "wild-grey-fox",
        "progressed": { // progressed xAPI verb
            "level": { // level xAPI activity type
                "DolorToracico": {
                    "progress": 1
                }
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": {
                    "progress": 1
                }
            }
        },
        "selected": { // selected xAPI verb
            "menu": { // menu xAPI activity type
                "Inicio": {
                    "Atragantamiento": 1,
                    "Inconsciente": 1,
                    "DolorToracico": 1
                }
            },
            "alternative": { // alternative xAPI activity type
                "ComoAsistir": {
                    "DolorToracico": 1
                }
            },
            "question": { // question xAPI activity type
                "INCQueSucede": {
                    "Un hombre está inconsciente en el suelo": 1,
                    "Hay un tio tirado en el suelo": 1
                }
            }
        },
        "initialized": { // initialized xAPI verb
            "level": { // level xAPI activity type
                "Atragantamiento": 1,
                "Inconsciente": 1,
                "DolorToracico": 1
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": 3
            }
        },
        "interacted": { // interacted xAPI verb
            "non-player-character": { // non-player-character xAPI activity type
                "Persona": 2,
                "Victima": 7
            }
        },
        "accessed": { // accessed xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1
            },
            "area": { // area xAPI activity type
                "FinAtragantamiento": 1
            }
        },
        "skipped": { // skipped xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1
            }
        },
        "completed": { // completed xAPI verb
            "level": { // level xAPI activity type
                "DolorToracico": {
                    "success": true,
                    "score": 0.4
                }
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": {
                    "success": true,
                    "score": 0.6666667
                }
            }
        }
},
{
        "gameplayId": "3214325345...",
        // Player 2 data...
        ... 
},

// Another player's data...
...
```

Real Time Analysis per Activity associated to a Game

As a final remark we should note that the real-time analysis is executed every time we create a new activity. An activity is a high level abstraction managed by the teacher. An activity is links a game with a class, e.g. “my students participate in this activity playing a specific game”. To better understand what high level abstractions the teacher manages as well as the developer, please check the below figure:

![image2](https://user-images.githubusercontent.com/5658058/31728694-452d4f5a-b42d-11e7-9ab7-d7a6e9b61cc6.png)

For further details, check the in-depth [Low Level Backend 2.0 Overview](https://www.google.com/url?q=https://docs.google.com/document/d/1cGfj8lEn_qUbfjavE8dreGlfs77y2j3VLsZ1nnufUUA/edit&sa=D&ust=1508344658417000&usg=AFQjCNG6Tk6shv3JdagneG6mQiY1oY6jDA) 
