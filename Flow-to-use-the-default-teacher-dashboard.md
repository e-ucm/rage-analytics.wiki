# Contents

* [Visualizations we want to see](#visualization-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xAPI-traces-required-for-the-analysis)
* [Tracker calls](#tracker-calls)

##  Visualizations we want to see

The complete description of the visualizations included in the default dashboard available for `teachers` can be seen on the [[teacher dashboard wiki page | Default visualizations teacher]]. As a recap, the visualizations are the following:

<img src="https://user-images.githubusercontent.com/19714314/29449126-d306d242-83f9-11e7-886c-fdf000c3797b.PNG" width="270">
<img src="https://user-images.githubusercontent.com/19714314/29449125-d305e120-83f9-11e7-9179-04da147278a2.PNG" width="270">
<img src="https://user-images.githubusercontent.com/19714314/29449124-d305d176-83f9-11e7-9670-dfcddd887adc.PNG" width="370">

1. Videos seen/skipped
1. Progress of players per time
1. Number of players
1. Correct/Incorrect options in questions
1. Correct/Incorrect alternatives selected in questions
1. Times in completables
1. Score achieved in completables
1. Number of games completed
1. Progress in completables
1. Alternatives selected in questions

The following sections summarize the process to obtain these visualizations from the end backwards, that is, from the visualizations we want to achieved, we go back to the analysis that need to be performed to obtain those visualizations, then to the Experience API (xAPI) traces that are required for those analysis and finally, the calls that developers need to make to the tracker and the specific parameters required in those calls to successfully obtain those xAPI traces.

## Analysis performed to obtain the visualizations

From the xAPI traces collected, information about the version of the game and the game-play of the student is added (a student can have multiple game-plays). Also, information from the xapi-seriousgames JSON structure is extracted. This information is [transformed](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js) to a simple JSON document that is then analyzed by the RAGE Analytics Real-time.

The real-time analysis uses two indices: `sessionId` containing the traces for the Kibana visualizations (each trace will contain a `timestamp` field with a correct formatted trace) and `results-sessionId` containing the gameplay state per player. The previous JSON is sanitized to obtain the the document used by Kibana to create the visualizations.
 
1. **Videos seen/skipped**:  
The `results-sessionId` index stores how many times an accessible has been accessed or skipped by the player. For each _accessed_ or _skipped_ (Accessible) trace, we count the amount of different _targets_ have been made (group by _target_).
1. **Progress of players per time**:  
The `results-sessionId` index stores the progress in each completable (e.g. the game). The gameplay state is updated: for each _progressed_ (Completable) trace, we update the _progress_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Number of players**:  
The `results-sessionId` index stores how many times a completable (e.g. the game) has been initialized by the player. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Correct/Incorrect options in questions**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_). For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Correct/Incorrect alternatives selected in questions**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_).
1. **Times in completables**:  
The `results-sessionId` index stores the completables completed by the player and the time taken to complete them.
1. **Score achieved in completables**:  
For each _progressed_ (Completable) trace, we update the _score_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Number of games completed**:  
The `results-sessionId` index stores how many times a completable has been completed by the player.
1. **Progress in completables**:  
The gameplay state is updated: for each _progressed_ (Completable) trace, we update the _progress_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Alternatives selected in questions**:  
The `results-sessionId` index stores for how many times an alternative has been selected. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_). 


## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.

1. **Videos seen/skipped**: 
   * `verb`: accessed or skipped
   * `object`: name of the accessible (video)
     * `definition`:
       * `type`: cutscene
1. **Progress of players per time**:
   * `verb`: progressed
   * `object`: name of the full game
     * `definition`:
       * `type`: game
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
1. **Number of players**:
   * `verb`: initialized
   * `object`: name of the full game
     * `definition`:
       * `type`: game
1. **Correct/Incorrect options in questions**:
   * `verb`: selected
   * `object`: name of the alternative (question)
   * `result`:
     * `success`: true if correct; false if incorrect
1. **Correct/Incorrect alternatives selected in questions**:
   * `verb`: selected
   * `object`: name of the alternative (question)
   * `result`:
     * `success`: true if correct; false if incorrect
1. **Times in completables**:
   * `verb`: initialized and completed
   * `object`: name of the completable
   * `result`:
     * `extensions`:
       * `time`: time spent in the completable
1. **Score achieved in completables**:
   * `verb`: completed
   * `object`: name of the completable
   * `result`:
     * `score`: value of score achieved
1. **Number of games completed**:
   * `verb`: completed
   * `object`: name of the full game
     * `definition`:
       * `type`: game
1. **Progress in completables**:
   * `verb`: progressed
   * `object`: name of the completable
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
1. **Alternatives selected in questions**:
   * `verb`: selected
   * `object`: name of the alternative (question)
   * `result`:
     * `response`: alternative selected

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Videos seen/skipped**:  
`Tracker.T.Accessible.Accessed(videoId, Accessible.Cutscene);` and  
`Tracker.T.Accessible.Skipped(videoId, Accessible.Cutscene);`  
As videos can be skipped, they are of type Accessible.Cutscene.
1. **Progress of players per time**:  
`Tracker.T.Completable.Progressed(GameId, Completable.Game, progress);` where progress is a float value.
As progress is tracked in the whole game we use the type Completable.Game.
1. **Number of players**:  
`Tracker.T.Completable.Initialized(GameId, Completable.Game);`
1. **Correct/Incorrect options in questions**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);` and `Tracker.T.setSuccess(success);` where success is a boolean value.
1. **Correct/Incorrect alternatives selected in questions**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);` and `Tracker.T.setSuccess(success);` where success is a boolean value.
1. **Times in completables**:  
`Tracker.T.Completable.Completed(CompletableId, Completable.Completable);` and `Tracker.T.setVar(time, timeValue)` where timeValue is the time spent in the completable.
The general type is Completable.Completable; this can be particularized for other types of completables (e.g. Completable.Level or Completable.Quest).
1. **Score achieved in completables**:  
`Tracker.T.Completable.Completed(CompletableId, Completed);` and `Tracker.T.setScore(score);` where score is a float value.
1. **Number of games completed**:  
`Tracker.T.Completable.Completed(GameId, Completed);`
1. **Progress in completables**:  
`Tracker.T.Completable.Progressed(CompletableId, Completable.Completable, progress);` where progress is a float value.
The general type is Completable.Completable; this can be particularized for other types of completables (e.g. Completable.Level or Completable.Quest).
1. **Alternatives selected in questions**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);`