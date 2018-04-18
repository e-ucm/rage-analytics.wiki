Upgrading a complex and big system such as RAGE Analytics is quite a challenging effort because of the dependencies between multiple modules exchanging information with specific formats for specific versions of the modules, which may vary with a new release. Furthermore, **the format of the flowing data is prone to change as we identify limitations of our initial design and new functionalities are required**. 

For these reasons, since the data model of the traces and the data model of the modules (e.g. games, classes, sessions, players, etc.) may change between versions, **it is important to be aware of possible conflicts when upgrading the RAGE Analytics system**.

The following documentation aims to highlight the major area of interest (data models) that are subject to changes from our experience when new releases are made. Also, it aims to **guide the reader if a system upgrade is required** to be conscious that there might be some breaking changes, and their consequences.

## Automatic

We have been working hard on developing an automatic upgrading module designed to perform all the different cases detailed below automatically. 

If you have been updating manually the rage-analytics images (specially [[rage-analytics-backend | Back end Overview]] and/or [[A2 | A2 Overview]]) there is a high chance that you might need to upgrade your data (if available).

To execute the automatic upgrade, you have to:

1. Log into rage-analytics-backend with a shell: `./rage-analytics.sh shell back`
2. Execute the upgrade script from the docker container: `npm run upgrade` which will perform all the steps described below automatically. The current version of the databases (ElasticSearch and MongoDB) will be detected and the necessary steps to perform the upgrading will be triggered.
3. Wait until the upgrade finishes successfully (it might take a couple of minutes) depending on the amount of raw data available in the databases (ElasticSearch and MongoDB)
4. If the update could not be performed, the automatic upgrading has an automatically triggered reverting system in case something goes wrong during the upgrade, which will guarantee a certain layer of security in case the automatic upgrade module fails.

## Manual

The main factor to consider when upgrading the RAGE Analytics manually system is the amount of data the old version has.
Depending on how much data the system that is going to be upgraded has we might need to do some major changes or not worry at all. We have laid out the three possible cases hierarchically.

### CASE 1 - Upgrading RAGE Analytics without data always works!

By the way, if you have a clean (but old version of RAGE Analytics) system install (without any data) and want to upgrade to the latest stable release in order to enjoy the latest features and bug-fixes you are free to do it without any problems!

### CASE 2 - Upgrading RAGE without traces data!

This case is when we have deployed our RAGE Analytics instance and played with the dashboard [[front-end | front end overview]] but there has not been any clients sending data to the system (e.g. from the tracker clients).

This means that maybe some user accounts have been created with different [[roles | A2 roles]] (a developer, a teacher, and a student).

If the developer has not created any game, your are free to upgrade the RAGE Analytics System to the latest stable release.

If the developer has played around in the system creating a new game we must upgrade the index attribute of two of our visualization templates, since they conflict with the recent changes. This is done accessing the ElasticSearch 5 endpoint and performing the following two request per each game created (in this example only one game) to the index `.games<GAME_ID_OBTAINED_FROM_THE_FRONTEND_URL>`:

```json
POST <ELASTICSEARCH_REST_ENDPOINT>/.games<GAME_ID_OBTAINED_FROM_THE_FRONTEND_URL>/visualization/TotalSessionPlayers-Cmn

{
  "title" : "TotalSessionPlayers-Cmn",
  "visState" : "{\"title\":\"Total Session Players\",\"type\":\"metric\",\"params\":{\"handleNoResults\":true,\"fontSize\":60},\"aggs\":[{\"id\":\"1\",\"type\":\"cardinality\",\"schema\":\"metric\",\"params\":{\"field\":\"name.keyword\",\"customLabel\":\"SessionPlayers\"}}],\"listeners\":{}}",
  "uiStateJSON" : "{}",
  "description" : "",
  "version" : 1,
  "kibanaSavedObjectMeta" : {
    "searchSourceJSON" : "{\"index\":\"57604f53f552624300d9caa6\",\"query\":{\"query_string\":{\"query\":\"*\",\"analyze_wildcard\":true}},\"filter\":[]}"
  },
  "author" : "_default_",
  "isTeacher" : true,
  "isDeveloper" : true
}

```
```json
POST <ELASTICSEARCH_REST_ENDPOINT>/.games<GAME_ID_OBTAINED_FROM_THE_FRONTEND_URL>/visualization/xAPIVerbsActivity

{
  "title" : "xAPIVerbsActivity",
  "visState" : "{\"title\":\"xAPI Verbs Activity\",\"type\":\"histogram\",\"params\":{\"shareYAxis\":true,\"addTooltip\":true,\"addLegend\":true,\"scale\":\"linear\",\"mode\":\"stacked\",\"times\":[],\"addTimeMarker\":false,\"defaultYExtents\":false,\"setYExtents\":false,\"yAxis\":{}},\"aggs\":[{\"id\":\"1\",\"type\":\"count\",\"schema\":\"metric\",\"params\":{\"customLabel\":\"Activity Count\"}},{\"id\":\"2\",\"type\":\"terms\",\"schema\":\"segment\",\"params\":{\"field\":\"event.keyword\",\"size\":15,\"order\":\"desc\",\"orderBy\":\"1\",\"customLabel\":\"xAPI Verb\"}}],\"listeners\":{}}",
  "uiStateJSON" : "{}",
  "description" : "",
  "version" : 1,
  "kibanaSavedObjectMeta" : {
    "searchSourceJSON" : "{\"index\":\"57604f53f552624300d9caa6\",\"query\":{\"query_string\":{\"query\":\"*\",\"analyze_wildcard\":true}},\"filter\":[]}"
  },
  "author" : "_default_",
  "isTeacher" : false,
  "isDeveloper" : true
}
```

This changes are required due to the recent [Improves "searchSourceJSON.index" field for kibana visualizations to accept more complex configurations](https://github.com/e-ucm/rage-analytics-backend/commit/ce517673df9cc4f772b3f562951b4aa0400eadd3) changes in the [[back-end | back end overview]].

Furthermore the final format of the ending traces has changed in this [Traces converter updated, extensions saved in 'ext' subdocument](https://github.com/e-ucm/rage-analytics-backend/commit/cc5e3ca86c6499207b7fdf64e7a4471b21b1d9db) backend changes. Now everything that is not a "core" attribute of the trace it is considered an extensions and has been moves to a sub-object of the original trace under the key `ext`. For more information check out the [Understanding RAGE Analytics Traces Flow](https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow#step-2---collector-to-real-time).
To change this we must identify each attribute that we send that is an "extension". To do this we must carefully (and consciously) see if the attribute from the trace belongs to the core attributes of a trace or is an extension. Then we must update all the visualisations (at each `.games<GAME_ID_OBTAINED_FROM_THE_FRONTEND_URL>` and `.kibana` ElasticSearch index) that use an uld version of an attribute field for the `ext.` prefix. This should be done for the visualisations from `.kibana` index that belong to the given <VERSION_ID> and also for every <SESSION_ID>, their `_id` field is `<VISUALISATION_NAME>_<VERSION_ID>` or `<VISUALISATION_NAME>_<SESSION_ID>`. The <VERSION_ID> value can be obtained from the frontend dashboard url when the developer goes inside the game created and <SESSION_ID> is obtained from the frontend dashboard when the teacher goes inside the created session.

`ELASTICSEARCH_REST_ENDPOINT` could be obtained momentarly by logging in the [[A2 applications]] dashboard as an administrator (e.g. `root`, obtaining the password from the `.env` file where the RAGE Analytics launching script has been executed) and adding a new application with the following prefix `temporalelasticendpoint`, host `http://elastic5:9200` and fill the `Allow  anonymous requests` with `*`. 
NOTE: This application exposes a free/uncontrolled endpoint directly to your ElasticSearch 5 database, which means that anybody could delete data from the database. Please remember to DELETE this application once the upgrade has been correctly performed to remove the access uncontrolled to the database.

* If a teacher has not created any content for the system, only the developer then a full upgrade of the RAGE Analytics can be performed without problems.

* On the other hand, if the teacher has created some content then:

  * The teacher has created at least new `Class` for the given game and (optionally) a new `Session` for the given class (previously created by the teacher). If the `Class` concept is available, this means that the version of the RAGE Analytics system has you have has the latest data model changes. In this case you are free to upgrade your system without conflicts or problems.
  * The teacher has created a `Session` for the given game created by the developer, but there is no such thing as a `Class` in between. In this case, it means the the version of your RAGE Analytics infrastructure is a very old one, you have two options:
    * (RECOMMENDED) Upgrade the system and lose the `Session`. This is recommended since there should not be any relevant data within that system because no traces have been sent yet (if this is not the case, check out CASE 3). When the system is upgraded, the teacher should be able to create a new `Class` for the given game and then a new `Session` for that given class.
    * (NOT RECOMMENDED: REQUIRES ADVANCED KNOWLEDGE OF DOCKER AND MONGODB) Upgrade the system and, if you do not want to lose the `Session` (which should not have any value at all since no data has gone through the system yet, if this is not the case go to CASE 3) you should:
      1. Create a new MongoDB collection called `classes` inside `analytics-backend` database
      2. Add a new document, for each `Session` that you have (only one session in this example) with the following format: 
```javascript 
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
Then update the `Session` document corresponding to the session of this example with the field `"classId" : ObjectId ("same Mongo DB Object Id that the previous class was created with")`

These changes related to creating a new `Class` are necessary due to changes on the [Backend - Classes pull request](https://github.com/e-ucm/rage-analytics-backend/pull/78).


### CASE 3 - Upgrading RAGE with traces data!

Here, after doing the previous steps, we must also update the current data (traces) inside each ElasticSearch index identified by <VERSION_IDs> and <SESSION_IDs> adding the values that are `extensions` to the `ext.` sub-document. For more information check [Understanding RAGE Analytics Traces Flow](https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow#step-2---collector-to-real-time).

***

We are continuously working to improve the experience of the system user when upgrading RAGE Analytics. We know some of the changes could be tedious and that is why we are developing a systematized system that would take care of most of the previously steps automatically, informing of changes that should be performed manually because they can not be automatized.