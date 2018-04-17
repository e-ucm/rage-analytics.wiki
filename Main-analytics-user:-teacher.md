<img src="https://cloud.githubusercontent.com/assets/5657407/16461800/9ae669fc-3e2e-11e6-97f4-4e93f2c96dea.jpg" align="right" hspace="10" vspace="3"> 

# RAGE Analytics Wiki for Analytics Users: Teacher Role

## Analytics Users: Teacher Role Guidelines

1. If you do not have an account, sign up in the analytics front-end to create a teacher account with username, email and password, selecting _Teacher_ as role.
1. With your account created, log in the analytics front-end.
1. Choose the game to use from the list of available games (Figure 1).
1. Create a new class by using the _Create a new Class_ form which needs a class name or select an already-created class (Figure 1).
1. Create a new activity by using the _Create a new Activity_ form which needs a activity name, a game and a class, or select an already-create activity (Figure 1).

![main teacher](https://user-images.githubusercontent.com/19714314/30171677-eb2a41b6-93f2-11e7-80f9-55ee2cf76f6f.png)

**Figure 1**.: Teachers page to access available games, create classes and activities.

6. Open the activity to start tracking students’ information (initial state for the activity will be _Closed_, see Figure 1).
7. If required, LTI can be configured from the class main view by typing the secret (Figure 2).
8. If more teachers are involved in a class, they can be added from the class main view (Figure 2).

![class view](https://user-images.githubusercontent.com/19714314/30171690-ef9199fc-93f2-11e7-9317-fc9217ebcd08.png)

**Figure 2**.: Class view where activities can be created, teachers can be added and LTI can be configured.

9. The activity main view (Figure 3) provides information about the game (link and tracking code) in the _Information_ tab.

![activity information](https://user-images.githubusercontent.com/19714314/30171696-f4aa0e1a-93f2-11e7-9d74-c856c28aabb5.png)

**Figure 3**.: Information tab of the activity with information about the game including tracking code.

10. In the _Students_ tab (Figure 4), teachers may allow (or disallowed, by default) anonymous users. A complete class may be added by uploading a class file. Also, specific students can be added to the activity.

![activity students](https://user-images.githubusercontent.com/19714314/30171705-f9f1ef28-93f2-11e7-826a-1533de32b165.png)

**Figure 4**.: Students tab of the activity where teachers can allow anonymous users or include students or a complete class.

11. In the _Real Time_ tab (Figure 5), teachers will receive real time information tracked during the activity.

* First, teachers can see the number of Alerts and Warnings triggered in the activity for each student.
* Below, they can see the [[teacher visualizations | Default visualizations teacher]].

![activity real time](https://user-images.githubusercontent.com/19714314/30171707-fb4906b8-93f2-11e7-86f5-8a7c49c1cf5a.png)

**Figure 5**.: Real time tab of the activity where teachers can see alerts, warnings and visualizations displayed with the information tracked from students.

## API Usage

After creating a game, log in as teacher, and you create a class.

* For creating a class you have to make a post with the class name as body `` {“name”: “activityname”, “gameId”: “ID”, “versionId”: “ID”, “classId”: “ID”} `` to https://analytics.beaconing.eu/api/proxy/gleaner/activities/  
* Once you have the activity, you have to start the activity sending a post request to https://analytics.beaconing.eu/api/proxy/gleaner/activities/:activityId/:event. Here event can be start or end.