### The administration frontend ###

The [A2](https://github.com/e-ucm/a2) project has a administration view to manage the users, roles and applications. The user that logs into a2 must have the `admin` role in order to access these options. In the default installation, a `root` user with password `root` is created when the application is first launched (default admin user and password are configurable both in a2 and through docker-compose.yml environment variables).

![a2manage](https://cloud.githubusercontent.com/assets/5657407/10539189/282d4458-73fe-11e5-9232-4ccc2377a90f.png)

#### Users tab ####

In the users tab you can change the roles and other user information.

![userstab](https://cloud.githubusercontent.com/assets/5657407/10539331/257dfb5c-73ff-11e5-9bac-aeec8227f0df.png)

#### Roles tab ####

Roles and permissions can be changed in the roles tab.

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

More information about the applications can be found [here](https://github.com/e-ucm/a2/wiki/Applications).

#### Example of use ####

When a user logs in A2 with an username and password, A2 returns the information of the user including a token. The user will need this token (which includes the role information of the user) in order to make requests to the Back-end. Requests to the Back-end will use JSON Web Tokens (JWT) on the header. 

For instance, if a user with the role `developer` wants to create a new game for rage-analytics, the first step will be to [log-in](http://e-ucm.github.io/a2/#api-Login-Login) through a POST request to `http://your-ip:3000/api/login` with both the username and password on the request body. In response, the developer will receive back from the A2 the user information including the unique token. 

Then, the developer could [create a new game](http://e-ucm.github.io/rage-analytics-backend/#api-Games-PostGames) through a POST request to `http://your-ip:3000/api/proxy/gleaner/games` containing the tile of the game and whether the game is public or not. The header of this request has to contain the following information: an `Authorization` key with value `Bearer <token>`, where token is the token returned by A2 after log-in.
This information added to the header determines whether the user has permission to make the desired request or not, and therefore whether the request will be fulfilled or rejected.

Information on which permissions each role has by default can be seen from the [roles tab](http://localhost:3000/roles) in the admin view or in the [roles definition](https://github.com/e-ucm/rage-analytics-backend/blob/master/a-backend-roles.js).

