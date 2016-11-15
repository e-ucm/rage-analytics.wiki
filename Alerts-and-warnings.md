Once we have configured the basic information, we can start defining as many warning and alerts as we want:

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

To obtain more information of a single student, the `teacher` may click on the student's name to see the descriptions of the student's alerts and warnings:

![warning and alerts general and user](https://cloud.githubusercontent.com/assets/19714314/20304488/c9f02426-ab30-11e6-8c0f-6486db07f402.png)

**Figure 3**.: teachers can obtain user-specific information cliking on a single user. Descriptions of the user's alerts and warning will be shown.