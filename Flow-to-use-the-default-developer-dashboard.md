# Contents

* [Visualizations we want to see](#visualization-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xAPI-traces-required-for-the-analysis)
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
1. **Number of times each completable has been completed**:
1. **Correct/Incorrect alternatives selected in questions**:
1. **Number of players**:
1. **Number of times each accessible has been accessed**:
1. **xAPI verbs use over time**:
1. **Total number of times each xAPI verb has been used**:
1. **Times each video has been seen or skipped**:
1. **Times in completables**:
1. **Traces received over time**:

## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.

1. **Number of times each cutscene has been accessed**:
1. **Number of times each completable has been completed**:
1. **Correct/Incorrect alternatives selected in questions**:
1. **Number of players**:
1. **Number of times each accessible has been accessed**:
1. **xAPI verbs use over time**:
1. **Total number of times each xAPI verb has been used**:
1. **Times each video has been seen or skipped**:
1. **Times in completables**:
1. **Traces received over time**:

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Number of times each cutscene has been accessed**:
1. **Number of times each completable has been completed**:
1. **Correct/Incorrect alternatives selected in questions**:
1. **Number of players**:
1. **Number of times each accessible has been accessed**:
1. **xAPI verbs use over time**:
1. **Total number of times each xAPI verb has been used**:
1. **Times each video has been seen or skipped**:
1. **Times in completables**:
1. **Traces received over time**: