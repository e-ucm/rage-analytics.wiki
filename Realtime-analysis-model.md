A realtime analysis model is defined by the developer for each game. The realtime analysis model is used to define how to visualize the realtime data (realtime dashboards during a class).

When the xAPI statements are sent to the [rage-analytics-realtime](https://github.com/e-ucm/rage-analytics-realtime) module they are [transformed](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/gleaner/realtime/topologies/RealtimeTopology.java#L30) to keep the gameplay state for each player, with the following format.

```json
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

An example of a realtime analysis model can be seen here:

![image](https://cloud.githubusercontent.com/assets/5658058/10462894/7c3b3a56-71e1-11e5-9789-ef352a36162d.png)

We're configuring the following information:

1. `Alias` is the name a given player will receive.
2. `Score` how the player's score is computed. A good practice is to track a variable called `score` so that you can easily set up this value like this `this.var.score`.
3. `Max Score` is the maximum achievable score (used to compute a score percentage).
4. `Progress` How the progress of the player is computed (should be a float value between 0 and 1).
