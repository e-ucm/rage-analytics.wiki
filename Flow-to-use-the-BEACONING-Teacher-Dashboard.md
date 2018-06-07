# Contents

* [Visualizations we want to see](#visualizations-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xapi-traces-required-for-the-analysis)
* [Tracker calls](#tracker-calls)

##  Visualizations we want to see

The complete description of the visualizations included in the BEACONING Teacher dashboard available can be seen on the [[BEACONING Teacher Dashboard wiki page | BEACONING Teacher Dashboard]]. As a recap, the visualizations are the following:

<img src="https://user-images.githubusercontent.com/19714314/39175727-9739a946-479a-11e8-862d-babd176a209d.png" width="550">
<img src="https://user-images.githubusercontent.com/19714314/39175738-9a1a304a-479a-11e8-80de-143ef0fc3d1a.png" width="300">
<img src="https://user-images.githubusercontent.com/19714314/39175741-9bf80644-479a-11e8-8867-b27c6c0b20b6.png" width="600">
<img src="https://user-images.githubusercontent.com/19714314/39175744-9d7194d6-479a-11e8-9de0-a0488cc9c2c8.png" width="370">
<img src="https://user-images.githubusercontent.com/19714314/39865462-7d69bdea-543c-11e8-9b74-6c7bcba1f31b.png" width="200">

1. Students List
1. Total Sessions
1. Games initialized/completed
1. Total Answers
1. Questions Answered
1. Percent of answers per minigame
1. Average Score of all students in all games
1. Average Score per student
1. Scores stacked per player
1. Game and Mini-Games progress per player
1. Average progress over time
1. Time to complete each activity
1. Heat map
1. Time to reach POI

The following sections summarize the process to obtain these visualizations from the end backwards, that is, from the visualizations we want to achieved, we go back to the analysis that need to be performed to obtain those visualizations, then to the Experience API (xAPI) traces that are required for those analysis and finally, the calls that developers need to make to the tracker and the specific parameters required in those calls to successfully obtain those xAPI traces.

To cover the needs of mini-games and meta-game for BEACONING, a custom index pattern has been created including **15 new variables**: _game_name, correct_answers, wrongs_answers, skipped_answer, total_questions, timeSpent, poiId, poiAverageSpeed, averageSpeed, poiDistance, distance, totalDistance, session_id, session_id.keyword_ and _location_.

## Analysis performed to obtain the visualizations

1. **Students List**:  
For each _progressed_ (Completable) trace, we update the _score_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Total Sessions**:  
The `results-sessionId` index stores how many times a completable (e.g. the game) has been initialized by the player. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Games initialized/completed**:  
The `results-sessionId` index stores how many times a game (completable) has been initialized and completed by the player.
1. **Total Answers**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_). 
1. **Questions Answered**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_). 
1. **Percent of answers per minigame**:  
The `results-sessionId` index stores how many times an alternative has been selected by the player. For each _selected_ (Alternative) trace, we count the different _responses_ made (group by _response_). 
1. **Average Score of all students in all games**:  
For each _progressed_ (Completable) trace, we update the _score_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Average Score per student**:  
For each _progressed_ (Completable) trace, we update the _score_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Scores stacked per player**:  
For each _progressed_ (Completable) trace, we update the _score_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Game and Mini-Games progress per player**:  
For each _progressed_ (Completable) trace, we update the _progress_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Average progress over time**:  
For each _progressed_ (Completable) trace, we update the _progress_ field to its latest value. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Time to complete each activity**:  
The `results-sessionId` index stores the activities (completables) completed by the player and the time taken to complete them.
1. **Heat map**:  
The `results-sessionId` index stores the progress in each completable (e.g. the location-based activity). The location is stored. For each trace, the name of the player is extracted from the `name` field and add if to the document `gameplayId`.
1. **Time to reach POI**:  
The `results-sessionId` index stores the progress made by the player and the time taken to reach each POI.

## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.

1. **Students List**: 
   * `verb`: completed
   * `object`: name of the completable
   * `result`:
     * `score`: value of score achieved
1. **Total Sessions**:  
   * `verb`: initialized
   * `object`: name of the full game
     * `definition`:
       * `type`: game
1. **Games initialized/completed**:  
   * `verb`: initialized or completed
   * `object`: name of the game
     * `definition`:
       * `type`: game
1. **Total Answers**:    
   * `verb`: completed
   * `object`: name of the mini-game
   * `result`:
     * `extensions`:
       * `correct_answers`: number of correct answers in mini-game
       * `wrong_answers`: number of wrong answers in mini-game
1. **Questions Answered**:  
   * `verb`: selected
   * `object`: name of the question
   * `result`:
     * `response`: answer in question
1. **Percent of answers per minigame**:  
   * `verb`: selected
   * `object`: name of the question
   * `result`:
     * `response`: answer in question
     * `success`: true if correct; false if incorrect
     * `extensions`:
       * `game_name`: name of the mini-game
1. **Average Score of all students in all games**:  
   * `verb`: completed
   * `object`: name of the game
   * `result`:
     * `score`: value of score achieved
1. **Average Score per student**:  
   * `verb`: completed
   * `object`: name of the game
   * `result`:
     * `score`: value of score achieved
1. **Scores stacked per player**:  
   * `verb`: completed
   * `object`: name of the game
   * `result`:
     * `score`: value of score achieved
     * `extensions`:
       * `game_name`: name of the mini-game
1. **Game and Mini-Games progress per player**:  
   * `verb`: progressed
   * `object`: name of the game
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
       * `game_name`: name of the mini-game
1. **Average progress over time**:  
   * `verb`: progressed
   * `object`: name of the game
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
1. **Time to complete each activity**:  
   * `verb`: completed
   * `object`: name of the game
   * `result`:
     * `extensions`:
       * `game_name`: name of the game
       * `time`: time spent in the completable
1. **Heat map**:  
   * `verb`: progressed
   * `object`: name of the game
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
       * `location`: location of the player
1. **Time to reach POI**:  
   * `verb`: progressed
   * `object`: name of the game
   * `result`:
     * `extensions`:
       * `progress`: value of progress achieved
       * `poiId`: identifier of POI
       * `time`: time to reach POI

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Students List**:  
`Tracker.T.Completable.Completed(CompletableId, Completed);` and `Tracker.T.setScore(score);` where score is a float value.
1. **Total Sessions**:  
`Tracker.T.Completable.Initialized(GameId, Completable.Game);`
1. **Games initialized/completed**:  
`Tracker.T.Completable.Initialized(GameId, Completed);` and `Tracker.T.Completable.Completed(GameId, Completed);`
1. **Total Answers**:  
`Tracker.T.Completable.Completed(MiniGameId, Completed);` and `Tracker.T.setVar(correct_answers, CorrectAnswersValue)` and `Tracker.T.setVar(wrong_answers, WrongAnswersValue)` where CorrectAnswersValue and WrongAnswersValue are the numbers of correct and incorrect answers in the mini-game.
1. **Questions Answered**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);`
1. **Percent of answers per minigame**:  
`Tracker.T.Alternative.Selected(questionId, response, Alternative.Question);` and `Tracker.T.setSuccess(success);` where success is a boolean value and `Tracker.T.setVar(game_name, gameName)` where gameName is a string with the name of the game.
1. **Average Score of all students in all games**:  
`Tracker.T.Completable.Completed(GameId, Completed);` and `Tracker.T.setScore(score);` where score is a float value.
1. **Average Score per student**:  
`Tracker.T.Completable.Completed(GameId, Completed);` and `Tracker.T.setScore(score);` where score is a float value.
1. **Scores stacked per player**:  
`Tracker.T.Completable.Completed(GameId, Completed);` and `Tracker.T.setScore(score);` where score is a float value and `Tracker.T.setVar(game_name, gameName)` where gameName is a string with the name of the game.
1. **Game and Mini-Games progress per player**:  
`Tracker.T.Completable.Progressed(GameId, Completable.Game, progress);` where progress is a float value and `Tracker.T.setVar(game_name, gameName)` where gameName is a string with the name of the game.
1. **Average progress over time**:  
`Tracker.T.Completable.Progressed(GameId, Completable.Game, progress);` where progress is a float value.
1. **Time to complete each activity**: `Tracker.T.Completable.Completed(GameId, Completable.Game);` and `Tracker.T.setVar(game_name, gameName)` where gameName is a string with the name of the game and `Tracker.T.setVar(time, timeValue)` where timeValue is the time spent in the completable.
1. **Heat map**:  
`Tracker.T.Completable.Progressed(GameId, Completable.Game, progress);` where progress is a float value and `Tracker.T.setVar(location, locationValue)` where locationValue is the location of the player.
1. **Time to reach POI**:  
`Tracker.T.Completable.Progressed(GameId, Completable.Game, progress);` where progress is a float value and `Tracker.T.setVar(poiId, poiIdenfier)` where poiIdentifier is the identifier of the POI and `Tracker.T.setVar(time, timeValue)` where timeValue is the time spent in the completable.