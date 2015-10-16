Start by following the steps described in the [readme](https://github.com/e-ucm/rage-analytics/blob/master/README.md) file; this will get docker and docker-compose installed, download the required docker containers, and attempt to launch them. 

If you run into problems, the delays in the [launch script](https://github.com/e-ucm/rage-analytics/blob/master/launch-all.sh#L83) are probably too low for your system. You can download and edit this file to increase them, and bring all containers down and relaunch them by running the updated script; or you can relaunch failed containers manually; use `docker-compose up <service-names>`. Beware: if you relaunch a container `A` that is being linked from another running container `B`, the link will be broken, and will only be restored if you stop and relaunch `B`.

Once all docker containers are up and running correctly, you should have something similar to the following architecture:

![docker containers and dependencies in rage-analytics](https://cloud.githubusercontent.com/assets/2271676/10543524/d4dd656e-741e-11e5-87b0-9018a9b251e2.png)

### Trying the analytics platform ###

Check out the Signup page of the Frontend (default route `http://localhost:3350/signup`) and create one account for a developer, a teacher and a student (you can select what type of account to create by choosing the correct icon on top of the "create my account" button).

![9](https://cloud.githubusercontent.com/assets/5657407/10457705/b3f25f48-71c7-11e5-89ac-0e97ed3c077b.png)

Roles are defined as follows:

1. A **developer** creates and registers games. The developer programs the game to send information on user interactions, via xAPI statements (using the [tracker library](https://github.com/e-ucm/rage-analytics-tracker) to simplify and automate the process). Developers also configure the real-time analytics that will be performed on incoming statements, and can configure the game with the `tracking code` provided when a new game is created, setting up the correct game host-link and creating an `analysis model` for the real-time dashboard.
2. A **teacher** creates, starts and closes _classes_ (which group game-play sessions for a particular version of the game, a particular set of student players, and during a limited time-period) for a game and manages the players that can join that class in order to see their data in real time.
3. A **student** plays the game and gets tracked.

#### Developer steps ####

1. Create a game and make it public. ![image](https://cloud.githubusercontent.com/assets/5658058/10462405/d14eac9c-71de-11e5-8917-fbf2d33d75e5.png)

2. Set up the provided [[Tracking code]], the game link and `collectorHost` values.

3. Define a [[Realtime analysis model]]

4. [[Add a game link]] where the students can play the game (this link will appear in the students view)

#### Teacher steps ####

1. Create a class for a game. ![image](https://cloud.githubusercontent.com/assets/5658058/10537265/d825ba24-73f0-11e5-918f-3daf47a119aa.png) 

2. [[Set up a class]].

3. Wait for the students to play the game in order to see the [[Real-time Dashboards]].

#### Student steps ####

1. Play the game, available when you log in.

### The administration frontend ###

The [A2](https://github.com/e-ucm/a2) project has a administration view to manage the users, roles and the applications. The user that logs into a2 must have the `admin` role in order to access these options. In the default installation, a `root` user with password `root` is created when the application is first launched (default admin user and password are configurable both in a2 and through docker-compose.yml environment variables).

![a2manage](https://cloud.githubusercontent.com/assets/5657407/10539189/282d4458-73fe-11e5-9232-4ccc2377a90f.png)

#### Users tab ####

In the users tab you can change the roles and other user information.

![userstab](https://cloud.githubusercontent.com/assets/5657407/10539331/257dfb5c-73ff-11e5-9bac-aeec8227f0df.png)

#### Roles tab ####

The roles and permissions can be changed from here.

![rolesview](https://cloud.githubusercontent.com/assets/5657407/10539400/a09d39d8-73ff-11e5-8213-3cdbf8851372.png)

Each role has resources, the resource is the path that the user with the role can access. 
Each resource has permissions, the permission specifies what kind of request the user can do at a given resource: POST, PUT, DELETE, GET or * (all). More info. can be found [here](https://github.com/e-ucm/a2/wiki/Roles).

#### Applications tab ####

You can add and edit the applications that use the [A2](https://github.com/e-ucm/a2) module.

![applicationsview](https://cloud.githubusercontent.com/assets/5657407/10539399/a09ce780-73ff-11e5-947e-8a5758593148.png)

To add a new application the admin has two options, (1) add the application from a script (`Raw` button), or (2) using text-fields and boxes (`Wizard` button).

The registered applications has the following fields:

* Name, the application name (irrelevant).
* Prefix, a word used to differentiate between applications resources if they have the same roles. The application prefix must be a unique string.
* Host, the application host. The host must also be unique within all the applications.
* Roles needed by the applications in order to work properly.
* Resources, the role resources.
* Permissions, the resource permissions.
* Routes allowing unidentified requests, routes accessible without authentication. This can be a useful feature for applications that want to receive requests to some routes by not authenticated users.
* Auto-roles, an array of roles that can be used to Sign Up the users.

More info. about the applications can be found [here](https://github.com/e-ucm/a2/wiki/Applications).