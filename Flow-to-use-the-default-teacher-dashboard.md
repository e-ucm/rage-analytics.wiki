###  Visualizations we want to see

The complete description of the visualizations included in the default dashboard available for `teachers` can be seen on the [[teacher dashboard wiki page | Default visualizations teacher]]. As a recap, the visualizations are the following:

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

### Analysis performed to obtained the visualizations

1. Videos seen/skipped:
1. Progress of players per time:
1. Number of players:
1. Correct/Incorrect options in questions:
1. Correct/Incorrect alternatives selected in questions:
1. Times in completables:
1. Score achieved in completables:
1. Number of games completed:
1. Progress in completables:
1. Alternatives selected in questions:

### xAPI traces required for the analysis

All traces have _actor_: player id.

1. Videos seen/skipped: 
   * _verb_: accessed or skipped
   * _object_: name of the accessible (video)
1. Progress of players per time:
   * _verb_: progressed
   * _object_: name of the full game
     * objectType: serious-game
   * _result_:
     * _progress_: value of progress achieved
1. Number of players:
   * _verb_: initialized
   * _object_: name of the full game
     * _objectType_: serious-game
1. Correct/Incorrect options in questions:
   * _verb_: selected
   * _object_: name of the alternative (question)
   * _result_:
     * _success_: true if correct; false if incorrect
1. Correct/Incorrect alternatives selected in questions:
   * _verb_: selected
   * _object_: name of the alternative (question)
   * _result_:
     * _success_: true if correct; false if incorrect
1. Times in completables:
   * _verb_: initialized and completed
   * _object_: name of the completable
1. Score achieved in completables:
   * _verb_: completed
   * _object_: name of the completable
   * _result_:
     * _score_: value of score achieved
1. Number of games completed:
   * _verb_: completed
   * _object_: name of the full game
     * _objectType_: serious-game
1. Progress in completables:
   * _verb_: progressed
   * _object_: name of the completable
   * _result_:
     * _progress_: value of progress achieved
1. Alternatives selected in questions:
   * _verb_: selected
   * _object_: name of the alternative (question)
   * _result_:
     * _response_: alternative selected

### Tracker calls

1. Videos seen/skipped:  
`Tracker.T.accessible.Accessed(videoId, Accessible.Cutscene);` and  
`Tracker.T.accessible.Skipped(videoId, Accessible.Cutscene);`
1. Progress of players per time:  
`Tracker.T.completable.Progressed(SeriousGameId, Completable.Serious-Game, progress);`
1. Number of players:  
`Tracker.T.completable.Initialized(SeriousGameId, Completable.Serious-Game);`
1. Correct/Incorrect options in questions:  
`Tracker.T.alternative.Selected(questionId, response, Alternative.Question);`
1. Correct/Incorrect alternatives selected in questions:  
`Tracker.T.alternative.Selected(questionId, response, Alternative.Question);`
1. Times in completables: for instance, if completable is of type quest:  
`Tracker.T.completable.Initialized(CompletableId, Completable.Quest);` and  
`Tracker.T.completable.Completed(CompletableId, Completable.Quest);`
1. Score achieved in completables:  
`Tracker.T.completable.Completed(CompletableId, Completed);`
1. Number of games completed:  
`Tracker.T.completable.Completed(SeriosuGameId, Completed);`
1. Progress in completables: for instance, if completable is of type quest:  
`Tracker.T.completable.Progressed(CompletableId, Completable.Quest, progress);`
1. Alternatives selected in questions:  
`Tracker.T.alternative.Selected(questionId, response, Alternative.Question);`

