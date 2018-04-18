<img src="https://cloud.githubusercontent.com/assets/5657407/16461800/9ae669fc-3e2e-11e6-97f4-4e93f2c96dea.jpg" align="right" hspace="10" vspace="3"> 

# RAGE Analytics Wiki for Analytics Users: Teacher Role

## Analytics Users: Teacher Role Guidelines

1. If you do not have an account, sign up in the [[analytics front-end | Front end Overview]] to create a teacher account. For that teachers have to provide a _username_, _email_ and _password_, and select _Teacher_ as the type account. Finally, teachers have to click on “_Create My Account_” to create the account (see Figure 1).

![signup](https://cloud.githubusercontent.com/assets/5657407/10457705/b3f25f48-71c7-11e5-89ac-0e97ed3c077b.png)

**Figure 1**.: Analytics System Sign Up page.

2. After creating the teacher account, teachers can login in the [[analytics front-end | Front end Overview]].
3. After login in the Analytics System, teachers can access the **teacher main view**. In this view, teachers have an overview of their activities, public games and their classes (see Figure 2). On the left bottom part of this view, teachers can see the list of public games available for them (that have been published by developers). From this view, teachers can create activities and classes:

    *  To create a new **activity**, teachers can use the _Create a new Activity_ form on the top of the page. To create an activity, teachers have to provide an activity name, the game they want to use in the activity (one from the game of public games) and a class from the list of previously created classes by the teacher. Then teachers have to click on “_New activity_”. The activity will then appear on the list of created activities below.

    *  To create a new **class**, teachers can use the _Create a new Class_ form on the right bottom part. To create a class, teachers have to provide a class name and click on the “_New class_” button. The class will then appear on the list of created classes below. See how to [[set up a class]] for further information.

![main teacher](https://user-images.githubusercontent.com/19714314/30171677-eb2a41b6-93f2-11e7-80f9-55ee2cf76f6f.png)

**Figure 2**.: Analytics System main page for teachers. On this page, teachers can access the list of available games, and create classes and activities.

As seen on Figure 2, the initial state of activities is “_Closed_”. To start collecting information from students, teachers have to click on the state that will change to “_Opened_”.

4. Clicking on a class from the teacher main view, teachers can access the **class main page** (see Figure 3). From this page, if required, [[LTI]] can be configured by typing the secret (see top right part) and clicking on “_Configure Lti_”. Also, if more teachers are involved in the same class, they can be added from this view (see top bottom part) by typing their username and clicking on “_+_”.
5. From this page, activities can also be created for this class providing an activity name and the game teachers want to use in the activity (one from the game of public games). The activity is created after clicking on “_New activity_”. The activity will then appear on the list of created activities below.

![class view](https://user-images.githubusercontent.com/19714314/30171690-ef9199fc-93f2-11e7-9317-fc9217ebcd08.png)

**Figure 3**.: Analytics System class main page. On this page, activities can be created, teachers can be added to a class and LTI can be configured.

6. Clicking on an activity (either from the teacher main page or from the class main page), teachers can access the **activity main page** (see Figures 4, 5 and 6). This page has three tabs: 

    * **_Information tab_** (see Figure 4): this tab provides information about the game used in the activity. It includes the link to the game (if it has been [[added by developers | adding game links]]) and the [[tracking code]].
    * **_Students tab_** (see Figure 5): teachers can allow (or disallow, as they are by default) anonymous users by ticking on “_Allow anonymous users_”. A complete class may be added by uploading a class file and clicking on “_Add class_”. Also, specific students can be added to the activity by providing the username of the student and clicking on “_Add student_”.
    * **_Real-time tab_** (see Figure 6): on this tab, teachers receive the information obtained from the students data, collected at real-time during the activity.
      * On the top part of the page, teachers can see the number of Alerts and Warnings triggered in the activity for each student. Clicking on a specific student provides details of the alerts and warnings that student has triggered. 
      * On the bottom part of the page, teachers can see the default set of [[teacher visualizations | Default visualizations teacher]].

![activity information](https://user-images.githubusercontent.com/19714314/30171696-f4aa0e1a-93f2-11e7-9d74-c856c28aabb5.png)

**Figure 4**.: Analytics System activity main page. On the information tab of the activity, teachers can find information about the game including tracking code.

![activity students](https://user-images.githubusercontent.com/19714314/30171705-f9f1ef28-93f2-11e7-826a-1533de32b165.png)

**Figure 5**.: Analytics System activity main page. On the students tab of the activity, teachers can allow anonymous users or include students or a complete class.

![activity real time](https://user-images.githubusercontent.com/19714314/30171707-fb4906b8-93f2-11e7-86f5-8a7c49c1cf5a.png)

**Figure 6**.: Analytics System activity main page. On the real time tab of the activity, teachers can see alerts, warnings and visualizations displayed with the information tracked from students.

## API Usage

After creating a game, log in as teacher, and you create a class.

* For creating a class you have to make a post with the class name as body `` {“name”: “activityname”, “gameId”: “ID”, “versionId”: “ID”, “classId”: “ID”} `` to https://analytics.beaconing.eu/api/proxy/gleaner/activities/  
* Once you have the activity, you have to start the activity sending a post request to https://analytics.beaconing.eu/api/proxy/gleaner/activities/:activityId/:event. Here event can be start or end.