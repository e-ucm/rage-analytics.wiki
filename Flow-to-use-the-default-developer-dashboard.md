# Contents

* [Visualizations we want to see](#visualizations-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xapi-traces-required-for-the-analysis)
* [Tracker calls](#tracker-calls)

##  Visualizations we want to see

The complete description of the visualizations included in the default dashboard available for `developers` can be seen on the [[developer dashboard wiki page | Default visualizations developer]]. As a recap, the visualizations are the following:

<img src="https://cloud.githubusercontent.com/assets/19714314/19185210/e976c63e-8c80-11e6-9fc7-a45b12ccb8fe.png" width="270">
<img src="https://cloud.githubusercontent.com/assets/19714314/19185212/eadfa950-8c80-11e6-9bc0-50b6ffd04ff9.png" width="270">
<img src="https://cloud.githubusercontent.com/assets/19714314/19185214/ec7cfd6c-8c80-11e6-9129-f152f4813f7c.png" width="370">

1. Number of times each cutscene has been accessed
1. Number of times each completable has been completed
1. Correct/Incorrect alternatives selected in questions
1. Number of players
1. Number of times each accessible has been accessed
1. xAPI verbs use over time
1. Total number of times each xAPI verb has been used
1. Times each video has been seen or skipped
1. Times in completables
1. Traces received over time

The following sections summarize the process to obtain these visualizations from the end backwards, that is, from the visualizations we want to achieved, we go back to the analysis that need to be performed to obtain those visualizations, then to the Experience API (xAPI) traces that are required for those analysis and finally, the calls that developers need to make to the tracker and the specific parameters required in those calls to successfully obtain those xAPI traces.

## Analysis performed to obtain the visualizations

From the xAPI traces collected, information about the version of the game and the game-play of the student is added (a student can have multiple game-plays). Also, information from the xapi-seriousgames JSON structure is extracted. This information is [transformed](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js) to a simple JSON document that is then analyzed by the RAGE Analytics Real-time.

The real-time analysis uses two indices: `sessionId` containing the traces for the Kibana visualizations (each trace will contain a `timestamp` field with a correct formatted trace) and `results-sessionId` containing the gameplay state per player. The previous JSON is sanitized to obtain the the document used by Kibana to create the visualizations.

1. **Number of times each cutscene has been accessed**:  
The `results-sessionId` index stores how many times an accessible (e.g. cutscene) has been accessed by the player. For each _accessed_ (Accessible) trace, we count the amount of different _targets_ have been made (group by _target_).
1. **Number of times each completable has been completed**:  
The `results-sessionId` index stores how many times a completable has been initialized or completed by the player. For each _completed_ (Completable) trace, we count the amount of different _targets_ have been made (group by _target_).
1. **Correct/Incorrect alternatives selected in questions**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_).
1. **Number of players**:  
The `results-sessionId` index stores how many times a completable (e.g. the game) has been initialized by the player. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Number of times each accessible has been accessed**:  
The `results-sessionId` index stores how many times an accessible has been accessed by the player. For each _accessed_ (Accessible) trace, we count the amount of different _targets_ have been made (group by _target_).
1. **xAPI verbs use over time**:  
For each trace received, we extract the fields _gameplayId_ and _event_ (xAPI verb). Then, we extract the field _timestamp_ and add it to the document per 'gameplayId' (player).
1. **Total number of times each xAPI verb has been used**:  
For each trace received, we extract the fields _gameplayId_ and _event_ (xAPI verb).
1. **Times each video has been seen or skipped**:  
The `results-sessionId` index stores how many times an accessible has been accessed or skipped by the player. For each _accessed_ or _skipped_ (Accessible) trace, we count the amount of different _targets_ have been made (group by _target_).
1. **Times in completables**:  
The `results-sessionId` index stores the completables completed by the player and the time taken to complete them.
1. **Traces received over time**:  
For each trace received, we extract the fields _gameplayId_ and _event_. Then, we extract the field _timestamp_ and add it to the document per 'gameplayId' (player).

## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.

1. **Number of times each cutscene has been accessed**:
   * `verb`: accessed
   * `object`: name of the cutscene
     * `definition`:
       * `type`: cutscene
1. **Number of times each completable has been completed**:
   * `verb`: completed
   * `object`: name of the completable
1. **Correct/Incorrect alternatives selected in questions**:
   * `verb`: selected
   * `object`: name of the alternative (question)
   * `result`:
     * `success`: true if correct; false if incorrect
1. **Number of players**:
   * `verb`: initialized
   * `object`: name of the full game
     * `definition`:
       * `type`: game
1. **Number of times each accessible has been accessed**:
   * `verb`: accessed
   * `object`: name of the accessible
1. **xAPI verbs use over time**:
   * `verb`: any xAPI verb
1. **Total number of times each xAPI verb has been used**:
   * `verb`: any xAPI verb
1. **Times each video has been seen or skipped**:  
   * `verb`: accessed or skipped
   * `object`: name of the accessible (video)
     * `definition`:
       * `type`: cutscene
1. **Times in completables**:  
   * `verb`: completed
   * `object`: name of the completable
   * `result`:
     * `extensions`:
       * `time`: time spent in the completable
1. **Traces received over time**:
   * Any valid trace received.

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Number of times each cutscene has been accessed**:  
`Tracker.T.Accessible.Accessed(cutsceneId, Accessible.Cutscene);`
1. **Number of times each completable has been completed**:
`Tracker.T.Completable.Completed(CompletableId, Completable.Completable);`  
The general type is Completable.Completable; this can be particularized for other types of completables (e.g. Completable.Level or Completable.Quest).
1. **Correct/Incorrect alternatives selected in questions**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);` and `Tracker.T.setSuccess(success);` where success is a boolean value.
1. **Number of players**:  
`Tracker.T.Completable.Initialized(GameId, Completable.Game);`
1. **Number of times each accessible has been accessed**:  
`Tracker.T.Accessible.Accessed(cutsceneId, Accessible.Accessible);`  
The general type is Accessible.Accessible; this can be particularized for other types of accessibles (e.g. Accessible.Screen or Accessible.Cutscene).
1. **xAPI verbs use over time**:  
Any valid call made to the tracker with a valid xAPI verb.
1. **Total number of times each xAPI verb has been used**:  
Any valid call made to the tracker with a valid xAPI verb.
1. **Times each video has been seen or skipped**:  
`Tracker.T.Accessible.Accessed(videoId, Accessible.Cutscene);` and  
`Tracker.T.Accessible.Skipped(videoId, Accessible.Cutscene);`  
As videos can be skipped, they are of type Accessible.Cutscene.
1. **Times in completables**:  
`Tracker.T.Completable.Completed(CompletableId, Completable.Completable);` and `Tracker.T.setVar(time, timeValue)` where timeValue is the time spent in the completable. 
The general type is Completable.Completable; this can be particularized for other types of completables (e.g. Completable.Level or Completable.Quest).
1. **Traces received over time**:  
Any valid call made to the tracker.