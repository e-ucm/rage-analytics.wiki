## Overview

Some default visualizations are registered when the system starts. The default visualizations use the default index (also registered when the system starts) to query data from Elasticsearch and display the data in a predefined format. The default visualizations can be found in the [default visualizations file](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/kibana/defaultVisualizations.js).

## Teacher visualizations

The `teacher` has the following set of default visualizations:

* Bar chart showing for each video the number of times it has been seen and skipped by players.
* Line chart of progress of players per time.
* Total number of sessions registered.
* Bar chart showing for each user the number of correct and incorrect alternatives selected in multiple-choice questions.

![teacher_visualizations_1](https://cloud.githubusercontent.com/assets/19714314/19185206/e555ec9c-8c80-11e6-8f3a-f52d69967257.png)
**Figure 1**.: default visualizations for teacher include: videos seen and skipped by players; progress of players over time; total number of sessions; and correct and incorrect alternatives selected by each player in multiple-choice questions.

* Bar chart showing the total number of correct and incorrect alternatives selected by players in each multiple-choice question.
* Bar chart showing for each completable the maximum, minimum and mean time of completion by players.
* Bar chart showing the score achieved by players in the different completables.
* Pie chart showing the games completed.

![teacher_visualizations_2](https://cloud.githubusercontent.com/assets/19714314/19185207/e674bad6-8c80-11e6-8969-542e747cc08d.png)
**Figure 2**.: default visualizations for teacher include: correct and incorrect alternatives selected in multiple-choice questions; maximum, minimum and mean times of completion of each completable; score achieved by players in completables; and number of games completed.

* Bar chart showing for each player the progress achieved in the different completables of the game as well as in the total game.
* Bar chart showing the alternatives selected in each multiple-choice question.

![teacher_visualizations_3](https://cloud.githubusercontent.com/assets/19714314/19185208/e7a07706-8c80-11e6-96b6-0a3a96f314cc.png)
**Figure 3**.: default visualizations for developer include: progress of players in completables and game; and alternatives selected in multiple-choice questions.

You can also check out the [[default visualizations for developers | Default visualizations developer]].
