### Deprecation Warning

_Options related to adding and configuring game analytics are  currently being revised, to improve integration with the new [Kibana](https://www.elastic.co/products/kibana)-based dashboards_. 

***

A realtime analysis model is defined by the developer for each game. The realtime analysis model is used by the default analysis to define how realtime data will be visualized (in [[real time dashboards]] during a class).

When the xAPI statements are sent to the [rage-analytics-realtime](https://github.com/e-ucm/rage-analytics-realtime) module they are [transformed](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L34) to keep the gameplay state for each player, with the following format:

```javascript
{

        "progressed": { // progressed xAPI verb
            "level": { // level xAPI activity type
                "Atragantamiento": {
                    "progress": 1
                },
                "Inconsciente": {
                    "progress": 1
                },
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
                },
                "ResumenAT": {
                    "ResumenVideoHeimlich": 1,
                    "Inicio": 1,
                    "ResumenVideoIniciarTos": 1
                },
                "ResumenINC": {
                    "Inicio": 1
                },
                "ResumenDT": {
                    "Inicio": 1
                }
            },
            "alternative": { // alternative xAPI activity type
                "IniciarTos": {
                    "Incorrect": 2,
                    "VideoInciarTos": 1
                },
                "ColocacionHeimlich": {
                    "ManosHeimlich": 1
                },
                "ManosHeimlich": {
                    "ManosPechoHeimlich": 1
                },
                "ManosPechoHeimlich": {
                    "VideoHeimlich": 1
                },
                "FormasEstimular": {
                    "Incorrect": 1,
                    "VideoEstimular": 1
                },
                "DondeCabeza": {
                    "DondeMirar": 1,
                    "DondeCabeza": 3
                },
                "DondeMirar": {
                    "VideoMirarOirSentir": 1
                },
                "Posiciones": {
                    "Incorrect": 2,
                    "VideoCambiarPosicion": 2
                },
                "ComoAsistir": {
                    "DolorToracico": 1
                }
            },
            "question": { // question xAPI activity type
                "ATNombreManiobra": {
                    "Heimlich": 1
                },
                "NumeroEmergencias": {
                    "112": 1
                },
                "INCQueSucede": {
                    "Un hombre está inconsciente en el suelo": 1,
                    "Hay un tio tirado en el suelo": 1
                },
                "INCAyuda": {
                    "No hace falta  se como proceder": 1
                },
                "DTQueSucede": {
                    "¡Un hombre se está cogiendo el pecho y no puede respirar!": 1
                },
                "DTAyuda": {
                    "No es necesario  se como proceder": 1
                },
                "INCQueHacerSilla": {
                    "Recostar en el suelo": 1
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
                "Victima": 7,
                "Telefono": 2,
                "PersonaParada": 9,
                "PersonaSentada": 3
            }
        },
        "accessed": { // accessed xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1,
                "VideoHeimlich": 1,
                "ResumenVideoIniciarTos": 1,
                "ResumenVideoHeimlich": 1,
                "VideoEstimular": 1,
                "VideoCambiarPosicion": 2,
                "VideoMirarOirSentir": 1
            },
            "area": { // area xAPI activity type
                "FinAtragantamiento": 1,
                "Final": 1,
                "MensajeBuenTrabajo": 1
            }
        },
        "skipped": { // skipped xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1,
                "VideoHeimlich": 1,
                "ResumenVideoIniciarTos": 1,
                "VideoEstimular": 1,
                "ResumenVideoHeimlich": 1,
                "VideoMirarOirSentir": 1,
                "VideoCambiarPosicion": 2
            }
        },
        "completed": { // completed xAPI verb
            "level": { // level xAPI activity type
                "Atragantamiento": {
                    "success": true,
                    "score": 0.9
                },
                "Inconsciente": {
                    "success": true,
                    "score": 0.7
                },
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
}
```


![image](https://cloud.githubusercontent.com/assets/5658058/10462894/7c3b3a56-71e1-11e5-9789-ef352a36162d.png)

**Figure 1**.: An example realtime analysis model for the default realtime analysis.

The realtime analysis model can only be defined by a `developer` since only game developers know what variables and xAPI statements are sent from the game. 

To define a realtime analysis model that is compatible with the default analysis we must configure the following fields in a JavaScript-like language:

1. `Alias` is the name a given player will receive.
2. `Score` how the player's score is computed. A good practice is to track a variable called `score` so that you can easily set up this value like this `this.var.score`.
3. `Max Score` is the maximum achievable score (used to compute a score percentage).
4. `Progress` How the progress of the player is computed (should be a float value between 0 and 1).

Now that we have configured the basic information we can start defining as many warning and alerts as we want.

1. A `Warning` is a message displayed when a condition is satisfied. It is considered to be less urgent than an alert and might not require inmediate action from the teacher. E.g. you can have an `inactivity` variable (measured in seconds) tracked from the game and display the message `This user might be inactive` when the condition `this.var.inactivity > 60` is satisfied. Has the following fields:
    * `Message` string to be shown when the condition is satisfied (true).
    * `Condition` a JavaScript expression returning `true` or `false`.
2. An `Alert` is a message that requires inmediate action from the teacher.
    * `Message` string to be displayed if the `Value` is higher than the `Maximum difference` field.
    * `Value` a JavaScript expression that should return a numeric value.
    * `Maximum difference` a numeric field compared to the `Value` field.
