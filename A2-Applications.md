## Overview

Applications are different services used by this module to manage their users authentication and authorization. For instance, the Analytics [[back-end | Back end Overview]] or the [[front-end | Front end Overview]] are applications that this module uses. In order to use them, they have to be registered (hooked up) correctly.

From the [[administration view | A2 Admin view]] in A2 we can see the list of configured applications:

![applications list](https://cloud.githubusercontent.com/assets/19714314/19187337/2898ee64-8c8b-11e6-8cb4-6508f1c22612.png)
**Figure 1**.: A2 allows to see the list of configured applications and their information.

## Details

To register an application a set of fields must be specified: a `prefix` that identifies the application (e.g. `gleaner`) to avoid problems between applications routes; a `host` base route for their services (e.g. `http://localhost:3300/api/`) and the [[roles | A2 Roles]], resources and permissions needed (in the example of the [[back-end | Back end Overview]] there are `students`, `teachers` and `developers`). An application can also pass routes that are not protected (unidentified users can access them). 

All this [information](https://github.com/e-ucm/a2/blob/master/routes/applications.js#L82) about the application is needed by this module in order to be able to correctly forward the requests received to the correct application. The registered applications have the following fields:

* _Name_: a name given to the application.
* _Prefix_: a word used to differentiate between applications resources if they have the same roles. The application prefix must be a unique string.
* _Host_: the application host. The host must also be unique within all the applications.
* _Roles_: needed by the applications in order to work properly. They include:
  * _Resources_: the role resources.
  * _Permissions_: the resource permissions.
* _Routes_ allowing unidentified requests: routes accessible without authentication. This can be a useful feature for applications that want to receive requests to some routes by not authenticated users.
* _Auto-roles_, an array of roles that can be used to Sign Up the users.

When an application is hooked up we can make request from a [[front-end | front end overview]] (or client) to the application across this module. This way the application will have [[authentication and authorization | A2 Overview]]. Also, all applications used by the module will have the same users' database, so any user of the [[back-end | back end overview]] can use the same account in other registered applications.