### Deprecation Warning

_Options related to adding and configuring game analytics are  currently being revised, to improve integration with the new [Kibana](https://www.elastic.co/products/kibana)-based dashboards_. 

***

A realtime analysis model is defined by the developer for each game. The realtime analysis model is used by the default analysis to define how realtime data will be visualized (in [[realtime dashboards|Game Analytics Dashboard: Real time analytics]] during a class).

When the xAPI statements are sent to the [rage-analytics-realtime](https://github.com/e-ucm/rage-analytics-realtime) module they are [transformed](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/gleaner/realtime/topologies/RealtimeTopology.java#L30) to keep the gameplay state for each player, with the following format.

```javascript
{
               "var": {            // Each 'var updated' statement ends up here.
                   "score": 296,
                   "hasPickedValuableItem": true,
                   "timeSpentInLevel": 1820000,
                   "alias": "somePlayerAlias"
               },
               "zone": "zone7",    // The last 'zone' statement
               "interact": {       // Interactions counting
                   "tutorialButton": 2,
                   "helpButton": 9
               },
               "choice": {         // Choices counting
                   "preferredFood": {
                       "pizza": 4
                  },
                   "favouriteItem": {
                       "healthPotion": 9,
                       "rusticSword": 4
                   }
               }
}
```


![image](https://cloud.githubusercontent.com/assets/5658058/10462894/7c3b3a56-71e1-11e5-9789-ef352a36162d.png)

**Figure 1**.: An example realtime analysis model for the default realtime analysis.

The realtime analysis model can only be defined by a `developer` since only game developers know what variables and xAPI statements are sent from the game. 

To define a realtime analysis model that is compatible with the default analysis we must configure the following fields in a JavaScript-like language:

1. `Alias` is the name a given player will receive.
2. `Score` how the player's score is computed. A good practice is to track a variable called `score` so that you can easily set up this value like this `this.var.score`.
3. `Max Score` is the maximum achievable score (used to compute a score percentage).
4. `Progress` How the progress of the player is computed (should be a float value between 0 and 1).

Now that we have configured the basic information we can start defining as many warning and alerts as we want.

1. A `Warning` is a message displayed when a condition is satisfied. It is considered to be less urgent than an alert and might not require inmediate action from the teacher. E.g. you can have an `inactivity` variable (measured in seconds) tracked from the game and display the message `This user might be inactive` when the condition `this.var.inactivity > 60` is satisfied. Has the following fields:
    * `Message` string to be shown when the condition is satisfied (true).
    * `Condition` a JavaScript expression returning `true` or `false`.
2. An `Alert` is a message that requires inmediate action from the teacher.
    * `Message` string to be displayed if the `Value` is higher than the `Maximum difference` field.
    * `Value` a JavaScript expression that should return a numeric value.
    * `Maximum difference` a numeric field compared to the `Value` field.
