# Contents

* [Visualizations we want to see](#visualization-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xAPI-traces-required-for-the-analysis)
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
1. Time Picker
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

## Analysis performed to obtain the visualizations

1. **Students List**:  
1. **Total Sessions**:  
1. **Games initialized/completed**:  
1. **Time Picker**:  
1. **Total Answers**:  
1. **Questions Answered**:  
1. **Percent of answers per minigame**:  
1. **Average Score of all students in all games**:  
1. **Average Score per student**:  
1. **Scores stacked per player**:  
1. **Game and Mini-Games progress per player**:  
1. **Average progress over time**:  
1. **Time to complete each activity**:  
1. **Heat map**:  
1. **Time to reach POI**:  

## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.

1. **Students List**:  
1. **Total Sessions**:  
1. **Games initialized/completed**:  
1. **Time Picker**:  
1. **Total Answers**:  
1. **Questions Answered**:  
1. **Percent of answers per minigame**:  
1. **Average Score of all students in all games**:  
1. **Average Score per student**:  
1. **Scores stacked per player**:  
1. **Game and Mini-Games progress per player**:  
1. **Average progress over time**:  
1. **Time to complete each activity**:  
1. **Heat map**:  
1. **Time to reach POI**:  

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Students List**:  
1. **Total Sessions**:  
1. **Games initialized/completed**:  
1. **Time Picker**:  
1. **Total Answers**:  
1. **Questions Answered**:  
1. **Percent of answers per minigame**:  
1. **Average Score of all students in all games**:  
1. **Average Score per student**:  
1. **Scores stacked per player**:  
1. **Game and Mini-Games progress per player**:  
1. **Average progress over time**:  
1. **Time to complete each activity**:  
1. **Heat map**:  
1. **Time to reach POI**:  


