Upgrading a complex and big system such as RAGE Analytics is quite a challenging effort because of the dependencies between multiple modules exchanging information with specific formats for specific versions of the modules, which may vary with a new release. Furthermore, the format of the flowing data is prone to change as we identify limitations of our initial design and new functionalities are required. 

For this reasons, since the data model of the traces and the data model of the modules (e.g. games, classes, sessions, players, etc.) may change between versions, it's important to be conscious about possible conflicts when upgrading the RAGE Analytics system.

The following docummentation aims to highlight the major area of interest (data models) that are subject to changes from our experience when new releases are made. Also, to guide the reader if a system upgrade is required to be conscious that there might be some breaking changes, and their consequences.

The main factor to consider when upgrading the RAGE Analytics system is the amount of data the old version has.
Depending on how much data the system that is going to be upgraded has we might need to do some major changes or not worry at all. We have layed out the three possible cases hierarchically.

### CASE 1 - Upgrading RAGE Analytics without data always works!

By the way, if you have a clean (but old version of RAGE Analytics) system install (without any data) and want to upgrade to the latest stable release in order to enjoy the latest features and bugfixes you are free to do it without any problems!

### CASE 2 - Upgrading RAGE without traces data!

This case is when we have deployed our RAGE Analytics instance and played with the dashboard but there hasn't been any clients sending data to the system (e.g. from the tracker clients).

This means that maybe some user accounts have been created with different roles (a developer, a teacher, and a student) and the developer might have played around in the system creating a new game.

* If a teacher hasn't created any content for the system, only the developer then a full upgrade of the RAGE Analytics can be performed without problems.

* On the other hand, if the teacher has created some content then:

  * The teacher has created atleast new `Class` for the given game and (optionally) a new `Session` for the given class (previously created by the teacher). If the `Class` concept is available, this means that the version of the RAGE Analytics system has you have has the latest data model changes. In this case you are free to upgrade your system without conflicts or problems.
  * The teacher has created a `Session` for the given game created by the developer, but there is no such thing as a `Class` inbetween. In this case, it means the the version of your RAGE Analytics infrastructure is a very old one, you have two options:
    * (RECOMMENDED) Upgrade the system and lose the `Session`. This is recommended since there shouldn't be any relevant data within that system because no traces have been sent yet (if this is not the case, check out CASE 3). When the system is upgraded, the teacher should be able to create a new `Class` for the given game and then a new `Session` for that given class.
    * (NOT RECOMMENDED: REQUIRES ADVANCED KNOWLEDGE OF DOCKER AND MONGODB) Upgrade the system and, if you don't want to lose the `Session` (which shouldn't have any value at all since no data has gone through the system yet, if this is not the case go to CASE 3) you should:
      1. Create a new MongoDB collection called `classes` inside `analytics-backend` database
      2. Add a new document, for each `Session` that you have (only one session in this example) with the following format: 
```json 
{
    "_id" : ObjectId("new unique MongoDB id"),
    "gameId" : ObjectId("the Mongo DB Object Id of the game the session belongs to"),
    "versionId" : ObjectId("the Mongo DB Object Id of the game version the session belongs to"),
    "name" : "New Class Name",
    "created" : ISODate("2017-04-03T12:45:47.297Z"),
    "authors" : [ 
        "username of the teacher that created the class"
    ],
    "teachers" : [ 
        "username of the teacher that created the class"
    ],
    "students" : []
}
```
and update the `Session` document corresponding to the session of this example with the field `"classId" : ObjectId("same Mongo DB Object Id that the previous class was created with")`

These changes related to creating a new `Class` are necessary due to changes on the [Backend - Classes pull request](https://github.com/e-ucm/rage-analytics-backend/pull/78)



