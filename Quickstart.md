Start by following the steps described in the [README.md](https://github.com/e-ucm/rage-analytics/blob/master/README.md) file.

If everything went successfully, you should have the docker containers up and running correctly with the following architecture.

![image](https://cloud.githubusercontent.com/assets/5658058/10453565/7c62f818-71ad-11e5-9b2c-bdd6fddf7aae.png)

### Trying the analytics platform ###

Check out the Signup page of the frontend (default route `http://localhost:3350/signup`) and create one account for a developer, teacher and student.

![9](https://cloud.githubusercontent.com/assets/5657407/10457705/b3f25f48-71c7-11e5-89ac-0e97ed3c077b.png)

To better understand the following steps we must explain each of the following roles:

1. The developer creates the games and knows how the game is programmed underneath. He knows how the xAPI statements are sent to the collector, what realtime data is being processed and where the game is located - the server that provides the HTML5 game files. He must configure the game with the `tracking code` provided when a new game is created, setting up the correct game host-link and creating an `analysis model` for the realtime dashboard.
2. The teacher creates/starts/closes classes for a specific game and manages the players that can join that class in order to see their data in real time.
3. The student plays the game and gets tracked.

#### Developer steps ####

1. Create a game and make it public.

![image](https://cloud.githubusercontent.com/assets/5658058/10462405/d14eac9c-71de-11e5-8917-fbf2d33d75e5.png)

2. Set up the provided [[Tracking code]], the game link and `collectorHost` values.

3. Define a [[Realtime analysis model]]

4. [[Add a game link]] where the students can play the game (this link will appear in the students view)


#### Teacher steps ####

1. Create a class for a game.

![image](https://cloud.githubusercontent.com/assets/5658058/10537265/d825ba24-73f0-11e5-918f-3daf47a119aa.png) 

2. [[Set up a class]].

3. Wait for the students to play the game in order to see the [[Real-time Dashboards]].

#### Student steps ####

1. Play the game available when you log in (if you want play in a class and it doesn't allow the anonymous users).


### The administration frontend ###

The [A2](https://github.com/e-ucm/a2) project has a administration view for manage the users, roles and the applications (for admin role).

![a2manage](https://cloud.githubusercontent.com/assets/5657407/10539189/282d4458-73fe-11e5-9232-4ccc2377a90f.png)

### Users tab

In the user tab you can change the roles and the info of each user.

![userstab](https://cloud.githubusercontent.com/assets/5657407/10539331/257dfb5c-73ff-11e5-9bac-aeec8227f0df.png)

### Roles tab

You can add new roles or edit the permissions of the current.

![rolesview](https://cloud.githubusercontent.com/assets/5657407/10539400/a09d39d8-73ff-11e5-8213-3cdbf8851372.png)

Each role has resources, the resource is the path that the user with the role can use. 
Each resource has permissions, the permission specifics what kind of petition with the resource the user can do : POST, PUT, DELETE, GET or * (all)

### Applications tab

You can add and edit the applications that use the [A2](https://github.com/e-ucm/a2) module.

![applicationsview](https://cloud.githubusercontent.com/assets/5657407/10539399/a09ce780-73ff-11e5-947e-8a5758593148.png)

For add a new application the admin has two options, the first is add the application by script, whrite it clicking in the "Raw" button, of using textfields and boxes with the "Wizard" button.

Each application has various fields:
* name
* prefix
* host
* roles
* anonymous
* autoroles
