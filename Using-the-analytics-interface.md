## Step by step guide
Once the analytics server is installed and the framework running, you can start working with all the features it provides. Those features are divided for two roles: _[Developer](#developer)_ and _[Teacher](#teacher)_. Notice that although the interface is aim to be used for both roles, its use is mainly for programmers. 

### Developer

1. If you do not have an account, sign up in the analytics front-end to create a developer account with username, email and password, selecting _Developer_ as role.
1. With your account created, log in the analytics front-end.
1. Once you’re logged, in the developer homepage (Figure 1), you can create games by using the _Create a new Game_ formulary, which needs a game name.

![developer](https://user-images.githubusercontent.com/19714314/30171616-c105b6a4-93f2-11e7-879e-10c5d0ffa921.png)

**Figure 1**.: Developer home page with formulary to create games.

4. After creating a game, the game configuration page with information as the _Tracking Code_ will be displayed (Figure 2).

![game guide](https://user-images.githubusercontent.com/19714314/30171621-c656735a-93f2-11e7-881e-83c93044aac8.png)

**Figure 2**.: Information about a game for developers including tracking code.

5. In the information tab you have the _Tracking Code_ and a small form to add more developers to your game, so they can manage too the game.
6. The Alerts and Warnings setup has more specific configuration. Here you can set up certain assertions to trigger alerts or warnings when something happen. All the variables are analyzed for each player. More information in [[Alerts and warnings]]. For example:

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

7. Also, in the Alerts and Warning Setup, you have a checkbox that allows you to set the game as public game (Figure 4), so the teachers can create activities for their classes using this game. **If you don’t active this option, the game will be only accessible to you as developer. Teachers won't be able to use it.**

![public game](https://user-images.githubusercontent.com/19714314/30171636-d13309f0-93f2-11e7-89c4-9ac70ef35447.png)

**Figure 4**.: Option to make the game public.

8. Analytics setup tab (Figure 5) allows the developer to manage complex details about how the traces are going to be analyzed. As they are considered advanced configuration, we recommend you to read the wiki [[Analysis Configuration]].

![analytics setup](https://user-images.githubusercontent.com/19714314/30171652-dccc1928-93f2-11e7-8a65-6198e2cca873.png)

**Figure 5**.: Analytics setup page.

9. Finally, you have developer visualizations (Figure 6):

![developer real time](https://user-images.githubusercontent.com/19714314/30171672-e734df30-93f2-11e7-9656-dc4012e17abf.png)

**Figure 6**.: Developer visualizations tab.

### Teacher

1. If you do not have an account, sign up in the analytics front-end to create a teacher account with username, email and password, selecting _Teacher_ as role.
1. With your account created, log in the analytics front-end.
1. Choose the game to use from the list of available games (Figure 7).
1. Create a new class by using the _Create a new Class_ formulary which needs a class name or select an already-created class (Figure 7).
1. Create a new activity by using the _Create a new Activity_ formulary which needs a activity name, a game and a class, or select an already-create activity (Figure 7).

![main teacher](https://user-images.githubusercontent.com/19714314/30171677-eb2a41b6-93f2-11e7-80f9-55ee2cf76f6f.png)

**Figure 7**.: Teachers page to access available games, create classes and activities.

6. Open the activity to start tracking students’ information (initial state for the activity will be _Closed_, see Figure 7).
7. If required, LTI can be configured from the class main view by typing the secret (Figure 8).
8. If more teachers are involved in a class, they can be added from the class main view (Figure 8).

![class view](https://user-images.githubusercontent.com/19714314/30171690-ef9199fc-93f2-11e7-9317-fc9217ebcd08.png)

**Figure 8**.: Class view where activities can be created, teachers can be added and LTI can be configured.

9. The activity main view (Figure 9) provides information about the game (link and tracking code) in the _Information_ tab.

![activity information](https://user-images.githubusercontent.com/19714314/30171696-f4aa0e1a-93f2-11e7-9d74-c856c28aabb5.png)

**Figure 9**.: Information tab of the activity with information about the game including tracking code.

10. In the _Students_ tab (Figure 10), teachers may allow (or disallowed, by default) anonymous users. A complete class may be added by uploading a class file. Also, specific students can be added to the activity.

![activity students](https://user-images.githubusercontent.com/19714314/30171705-f9f1ef28-93f2-11e7-826a-1533de32b165.png)

**Figure 10**.: Students tab of the activity where teachers can allow anonymous users or include students or a complete class.

11. In the _Real Time_ tab (Figure 11), teachers will receive real time information tracked during the activity.

* First, teachers can see the number of Alerts and Warnings triggered in the activity for each student.
* Below, they can see the [[teacher visualizations | Default visualizations teacher]].

![activity real time](https://user-images.githubusercontent.com/19714314/30171707-fb4906b8-93f2-11e7-86f5-8a7c49c1cf5a.png)

**Figure 11**.: Real time tab of the activity where teachers can see alerts, warnings and visualizations displayed with the information tracked from students.

## API Usage

### Developer

APIs are available for [creating a game](http://e-ucm.github.io/rage-analytics-backend/#api-Games-PostGames) and for [creating a game version](http://e-ucm.github.io/rage-analytics-backend/#api-Games-PostVersions).

There are two possibilities:

1. You can create only 1 game, and send all the traces to this game. The problem with this is that you have to make sure you tag every trace with an extension of, for example, which minigame has sent this trace. This way the Kibana dashboard will be a little bit of a mess unless you filter the traces.
2. On the other hand, you can create a game for each game, and for each minigame. This way every dashboard will be useful by itself, with no need to filter:
  * If you decide to do this, you have to provide each tracking code to each minigame.
  * Remember also you have to create an activity for each minigame and class.

### Teacher

After creating a game, log in as teacher, and you create a class.

* For creating a class you have to make a post with the class name as body `` {“name”: “activityname”, “gameId”: “ID”, “versionId”: “ID”, “classId”: “ID”} `` to https://analytics.beaconing.eu/api/proxy/gleaner/activities/  
* Once you have the activity, you have to start the activity sending a post requesto to https://analytics.beaconing.eu/api/proxy/gleaner/activities/:activityId/:event. Here event can be start or end.





