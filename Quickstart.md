# Contents

* **[Installation](#installation)**
* **[Trying the analytics platform](https://github.com/e-ucm/rage-analytics/wiki/Quickstart#trying-the-analytics-platform)**
	* [Developer steps](#developer-steps)
	* [Teacher steps](#teacher-steps)
	* [Student steps](#student-steps)
* **[Further information](#other-info)**


## Installation

Start by following the steps described in the [[installation guide | Installation Guide]]; this will get docker and docker-compose installed, download the required docker containers, and attempt to launch them. 

Once all docker containers are up and running correctly, you should have something similar to the following architecture:

![architecture-3-style-unified-and-updated pptx 5](https://cloud.githubusercontent.com/assets/19714314/19107320/eae01d18-8aeb-11e6-9ae6-a39cb1986d1c.png)
**Figure 1**.: docker containers and dependencies.

![architecture-3-style-unified-and-updated pptx 6](https://cloud.githubusercontent.com/assets/19714314/19107323/ed5aba4e-8aeb-11e6-9a20-3bbe39d35a21.png)
**Figure 2**.: docker containers architecture and flow of use from clients through A2 to storage back-ends and analysis modules.

Notice that after installation, a .env file is generated inside the rage-analytics folder containing a random `root` _user_ and _password_ (if you cannot find the file, it may be hidden by default).

## Trying the analytics platform

Check out the Sign up page of the [[Analytics Front-end | Front end overview]]: its default route is `http://localhost:3000/api/proxy/afront/signup`. [[A2 | A2 overview]] can be found at `http://localhost:3000`; all other RAGE Analytics services should be accessed using this prefix. At the sign-up page you may create one account for a developer, a teacher and a student, selecting the type of account by choosing the corresponding icon.

![9](https://cloud.githubusercontent.com/assets/5657407/10457705/b3f25f48-71c7-11e5-89ac-0e97ed3c077b.png)

**Figure 3**.: front-end sign-up page. _Access to this page should only be available to properly authorized users in production environments_

[[Roles | A2 Roles]] are defined as follows:

1. A `developer` creates and registers games. The developer programs the game to send information on user interactions, via [[xAPI statements | Experience API (xAPI) Statements]] (using the [[tracker]] to simplify and automate the process). Developers also configure the [[real-time analytics | real time overview]] that will be performed on incoming statements, and can configure the game with the [[tracking code]] provided when a new game is created, [[setting up the correct game host-link | adding game links]] and creating an analysis model for the real-time dashboard.
2. A `teacher` creates, starts and closes _classes_ (which group game-play sessions for a particular version of the game, and a particular set of student players, during a limited time-period) for a game and manages the players that can join that class in order to see their data in real time.
3. A `student` plays the game and gets tracked.

### Developer steps

1. Create a game (see Figure 4) and **make it public** for teachers to see it, otherwise only you as a developer will be able to see the game (see Figure 5). 

2. Set up the provided [[Tracking code]], the game link and `collectorHost` values.

3. Define a [[real-time analysis model | Default-realtime-analysis]].

4. Define an [[analysis | Analysis Configuration]] model.

5. [[Add a game link|Adding-game-links]] where the students can play the game (this link will appear in the students view)

6. Wait for the people to play the game in order to see the [[default set of visualizations for developers | Default visualizations developer]].

![image](https://cloud.githubusercontent.com/assets/5658058/10462405/d14eac9c-71de-11e5-8917-fbf2d33d75e5.png)

**Figure 4**.: developers can add a new game from the front-end. 

![image](https://user-images.githubusercontent.com/19714314/30171636-d13309f0-93f2-11e7-89c4-9ac70ef35447.png)

**Figure 5**.: developers need to make games public for teachers to be able to see them.

### Teacher steps

1. Create a class for a game (see Figure 6). 

2. [[Set up a class]].

3. Wait for the students to play the game in order to see the [[real-time dashboards | Default visualizations teacher]].

![image](https://cloud.githubusercontent.com/assets/5658058/10537265/d825ba24-73f0-11e5-918f-3daf47a119aa.png) 

**Figure 6**.: teachers can set-up a new class from the front-end.

### Student steps

1. Play the game, available when you log in or, without log in, with the game provided by teachers (in this case, teachers will need to allow anonymous users to track data from).

## Other info

If you want to know how to manage users, [[roles | A2 roles]] and [[applications | A2 applications]] by the [[A2 | A2 Overview]] interface you can see the [[administration view | A2 Admin view]].
