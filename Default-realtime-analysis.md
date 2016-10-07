A realtime analysis model is defined by the developer for each game. The realtime analysis model is used by the default analysis to define how realtime data will be visualized (in real-time dashboards during a class).

When the xAPI statements are sent to the [rage-analytics real-time](https://github.com/e-ucm/rage-analytics/wiki/Real-time-Overview) module they are [transformed](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L34) to keep the gameplay state for each player, with the following format:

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

The realtime analysis model can only be defined by a `developer` since only game developers know what variables and xAPI statements are sent from the game. 

To define a realtime analysis model that is compatible with the default analysis we must configure the field `Alias`, i.e. the name a given player will receive.

Now that we have configured the basic information we can start defining as many warning and alerts as we want:

1. A `Warning` is a message displayed when a condition is satisfied. It is considered to be less urgent than an alert and might not require immediate action from the teacher. E.g. you can have a seconds variable obtained from tracked information from the game and display the message `This user has been inactive for at least two minutes` when the condition `seconds > 120 && seconds < 1800` is satisfied. A warning has the following fields:
    * `Message` string to be shown when the condition is satisfied.
    * `Condition` a JavaScript expression returning `true` or `false`.
2. An `Alert` is a message that requires immediate action from the teacher.
    * `Message` string to be displayed if the `Value` is higher than the `Maximum difference` field.
    * `Value` a JavaScript expression that should return a numeric value.
    * `Maximum difference` a numeric field compared to the `Value` field.

The `developer` can access and modify this information through the configuration view:

![firstaidgame_analysis_config](https://cloud.githubusercontent.com/assets/19714314/19113812/995e0ed0-8b0b-11e6-8040-6416b00a7b78.png)

**Figure 1**.: warnings set-up example for the default realtime analysis.

The `teacher` will then receive the corresponding warnings and alerts in the visualizations view:

![users_table](https://cloud.githubusercontent.com/assets/19714314/19113815/9a75f292-8b0b-11e6-9722-27bf30bb2330.jpg)

**Figure 2**.: teachers obtain alerts and warnings information for each student at real-time.
