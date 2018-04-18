<img src="https://cloud.githubusercontent.com/assets/5657407/16461800/9ae669fc-3e2e-11e6-97f4-4e93f2c96dea.jpg" align="right" hspace="10" vspace="3"> 

# RAGE Analytics Wiki for Analytics Users: Developer Role

## Analytics Users: Developer Role Guidelines

1. If you do not have an account, sign up in the [[analytics front-end | front end overview]] to create a developer account with _username_, _email_ and _password_, selecting _Developer_ as role.
1. With your account created, log in the [[analytics front-end | front end overview]].
1. Once you are logged, in the developer homepage (Figure 1), you can create games by using the _Create a new Game_ form, which needs a game name.

![developer](https://user-images.githubusercontent.com/19714314/30171616-c105b6a4-93f2-11e7-879e-10c5d0ffa921.png)

**Figure 1**.: Developer home page with form to create games.

4. After creating a game, the game configuration page with information as the _[[Tracking Code]]_ will be displayed (Figure 2).

![game guide](https://user-images.githubusercontent.com/19714314/30171621-c656735a-93f2-11e7-881e-83c93044aac8.png)

**Figure 2**.: Information about a game for developers including tracking code.

5. In the information tab you have the _[[Tracking Code]]_ and a small form to add more developers to your game, so they can manage the game too.
6. The [[Alerts and Warnings]] setup has more specific configuration. Here you can set up certain assertions to trigger alerts or warnings when something happen. All the variables are analyzed for each player. For example:

* If you want to trigger a warning when one of your learners fails a Game (Figure 3), you have to add a warning like this:

```javascript
( this.completed.level.MyGame.score < 0.5 )
```  
![warnings](https://user-images.githubusercontent.com/19714314/30171626-cb2738f6-93f2-11e7-9e57-e46dc97344fd.png)

**Figure 3**.: Warnings configuration requires a message and a condition.

* If you want to trigger a warning when something more complex happens, like, for example, a student that has failed more than the half of the alternatives (minimum 5 answers given), you have to add a warning like this:

```javascript
( function(res){
    var incorrects = 0, corrects = 0;
    for(var i in res.selected.alternative){
        for(var j in res.selected.alternative[i]){
            if(j == "Incorrect")
                incorrects += res.selected.alternative[i][j];
            else
                corrects += res.selected.alternative[i][j];
        }
    }
    return (incorrects + corrects) > 5 && incorrects > corrects;
}(this) )

```  

7. Also, in the [[Alerts and Warnings]] Setup, you have a check-box that allows you to set the game as public game (Figure 4), so the teachers can create activities for their classes using this game. **If you do not active this option, the game will be only accessible to you as developer. Teachers will not be able to use it.**

![public game](https://user-images.githubusercontent.com/19714314/30171636-d13309f0-93f2-11e7-89c4-9ac70ef35447.png)

**Figure 4**.: Option to make the game public.

8. Analytics setup tab (Figure 5) allows the developer to manage complex details about how the traces are going to be analyzed. As this is considered advanced configuration, we recommend you to read the [[Analysis Configuration wiki page | Analysis Configuration]].

![analytics setup](https://user-images.githubusercontent.com/19714314/30171652-dccc1928-93f2-11e7-8a65-6198e2cca873.png)

**Figure 5**.: Analytics setup page.

9. Finally, you have the [[default visualizations for developers | Default visualizations developer]] (Figure 6):

![developer real time](https://cloud.githubusercontent.com/assets/19714314/19185210/e976c63e-8c80-11e6-9fc7-a45b12ccb8fe.png)

**Figure 6**.: Some of the default visualizations for developers.

## API Usage

APIs are available for [creating a game](http://e-ucm.github.io/rage-analytics-backend/#api-Games-PostGames) and for [creating a game version](http://e-ucm.github.io/rage-analytics-backend/#api-Games-PostVersions).

There are two possibilities:

1. You can create only 1 game, and send all the traces to this game. The problem with this is that you have to make sure you tag every trace with an extension of, for example, which minigame has sent this trace. This way the Kibana dashboard will be a little bit of a mess unless you filter the traces.
2. On the other hand, you can create a game for each game, and for each minigame. This way every dashboard will be useful by itself, with no need to filter:
  * If you decide to do this, you have to provide each tracking code to each minigame.
  * Remember also you have to create an activity for each minigame and class.
