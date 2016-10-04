### The administration frontend ###

The [A2](https://github.com/e-ucm/a2) project has a administration view to manage the users, roles and applications. The user that logs into A2 must have the `admin` role in order to access these options. In the default installation, a `root` user with password `root` is created when the application is first launched (default admin username and password are configurable both in A2 and through docker-compose.yml environment variables).

The administration view has three main tabs (users, applications and roles) detailed below.

![a2manage](https://cloud.githubusercontent.com/assets/5657407/10539189/282d4458-73fe-11e5-9232-4ccc2377a90f.png)

#### Users tab ####

The users tab allows you to change the role of a user, as well as other user information.

![userstab](https://cloud.githubusercontent.com/assets/5657407/10539331/257dfb5c-73ff-11e5-9bac-aeec8227f0df.png)

#### Applications tab ####

This tab allows to add and edit the applications used by the [A2](https://github.com/e-ucm/a2) module, which include the [frontend](https://github.com/e-ucm/rage-analytics-frontend), [backend](https://github.com/e-ucm/rage-analytics-backend) and [kibana](https://github.com/e-ucm/kibana).

![applicationsview](https://cloud.githubusercontent.com/assets/5657407/10539399/a09ce780-73ff-11e5-947e-8a5758593148.png)

To add a new application the admin has two options: (1) add the application from a script (`Raw` button) or
 (2) use text-fields and boxes (`Wizard` button).

The registered applications have the following fields:

* Name: a name given to the application.
* Prefix: a word used to differentiate between applications resources if they have the same roles. The application prefix must be a unique string.
* Host: the application host. The host must also be unique within all the applications.
* Roles: needed by the applications in order to work properly. They include:
  * Resources: the role resources.
  * Permissions: the resource permissions.
* Routes allowing unidentified requests: routes accessible without authentication. This can be a useful feature for applications that want to receive requests to some routes by not authenticated users.
* Auto-roles, an array of roles that can be used to Sign Up the users.

More information about the applications can be found [here](https://github.com/e-ucm/rage-analytics/wiki/Applications).

#### Roles tab ####

Roles and permissions can be changed in the roles tab.

![rolesview](https://cloud.githubusercontent.com/assets/5657407/10539400/a09d39d8-73ff-11e5-8213-3cdbf8851372.png)

Each role has resources i.e. paths that the user with the role can access. Each resource has permissions which specify the kind of request the user can perform at a given resource: POST, PUT, DELETE, GET or * (all). More info. can be found [here](https://github.com/e-ucm/rage-analytics/wiki/Roles).

