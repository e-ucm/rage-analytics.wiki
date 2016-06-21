Start by following the steps described in the [readme](https://github.com/e-ucm/rage-analytics/blob/master/README.md) file; this will get docker and docker-compose installed, download the required docker containers, and attempt to launch them. 

If you run into problems, the delays in the [launch script](https://github.com/e-ucm/rage-analytics/blob/master/launch-all.sh#L83) are probably too low for your system. You can download and edit this file to increase them, and bring all containers down and relaunch them by running the updated script; or you can relaunch failed containers manually; use `docker-compose up <service-names>`. Beware: if you relaunch a container `A` that is being linked from another running container `B`, the link will be broken, and will only be restored if you stop and relaunch `B`.

Once all docker containers are up and running correctly, you should have something similar to the following architecture:

![docker containers and dependencies in rage-analytics](https://cloud.githubusercontent.com/assets/5658058/14140714/fb5b18d8-f67a-11e5-9b9c-41efd9277ee1.png)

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

3. Define a [[Realtime analysis model]].

4. Define an [[Analysis]] model.

4. [[Add a game link]] where the students can play the game (this link will appear in the students view)

5. Wait for the people to play the game in order to see the [[OpenLRS Dashboards]].

#### Teacher steps ####

1. Create a class for a game. ![image](https://cloud.githubusercontent.com/assets/5658058/10537265/d825ba24-73f0-11e5-918f-3daf47a119aa.png) 

2. [[Set up a class]].

3. Wait for the students to play the game in order to see the [[Real-time Dashboards]].

#### Student steps ####

1. Play the game, available when you log in.

### Other info ###

If you want know how to manage users, roles and applications by the A2 interface you can see the [[A2 Admin view]]
