After configuring the basic information, we can define **alerts and warnings**:

1. An `Alert` is a message that requires immediate action from the teacher. It has the following fields:
    * `Message`: a string to be displayed if the `Value` is higher than the `Maximum difference` field.
    * `Value`: a JavaScript expression that should return a numeric value.
    * `Maximum difference`: a numeric field  to be compared to the `Value` field.
2. A `Warning` is a message displayed when a condition is satisfied. It is considered to be less urgent than an alert and might not require immediate action from the teacher. E.g. you can have a seconds variable obtained from tracked information from the game and display the message `This user has been inactive for at least two minutes` when the condition `seconds > 120 && seconds < 1800` is satisfied. A warning has the following fields:
    * `Message`: a string to be shown when the condition is satisfied.
    * `Condition`: a JavaScript expression returning `true` or `false`.

The `developer` can access and modify this information through the configuration view:

![firstaidgame_analysis_config](https://cloud.githubusercontent.com/assets/19714314/19113812/995e0ed0-8b0b-11e6-8040-6416b00a7b78.png)

**Figure 1**.: warnings set-up example for the default real-time analysis.

The `teacher` will then receive the corresponding warnings and alerts in the visualizations view, on top of the [[visualizations for teachers | Default visualizations teacher]]:

![alertas_general](https://user-images.githubusercontent.com/19714314/29449118-ce498e8e-83f9-11e7-946f-fd4fb6b45306.png)

**Figure 2**.: teachers obtain alerts and warnings information for each student at real-time.

To obtain more information of a single `student`, the `teacher` may click on the `student`'s name to see the descriptions of the alerts and warnings:

![alertas_general_usuario](https://user-images.githubusercontent.com/19714314/29449120-ce6fb960-83f9-11e7-8541-6c2d460253c3.png)

**Figure 3**.: teachers can obtain user-specific information clicking on a single user. Descriptions of the user's alerts and warning will be shown.
