Considering a general flow of data:

* **Step 1.** [RAGE Analytics Tracker (CLIENT)]() sends xAPI formatted [xapi-seriousgames]() traces from the client side (generally speaking because a student is playing a game, but the tracker can also be used to send traces directly from a test environment for testing purposes)
* **Step 2.** [The RAGE Analytics Backend Collector (BACKEND)]() receives the sent traces. The xAPI formatted data is parsed into a simple JSON format with some minor additions (considering the traces are following the correct xAPI format) and sent to a Kafka topic.
* **Step 3.** [RAGE Analytics Realtime (BACKEND)]() pulls the simple-JSON data from the Kafka topic. Composes the realtime state information per player (analysis) and stores the data in two ElasticSearch indices. This data is used to create dashboards.
* **Step 4.** [Kibana (FRONTEND)]() queries one index to create the visualizations assigned.
* **Step 5.** [The Alert and Warnings System (FRONTEND)]() uses the second index to correctly trigger warnings or alerts depending on the configuration.

As we can see the workflow starts with the client-side (step 1) data collection of the infrastructure, passing through the backend (step 2 and 3) for the analysis, to finally end in the frontend (steps 4 and 5) dashboards of the teacher.

This is a complex process that requires the communication of different modules (client, backend, frontend) that are implemented using different programming languages (Java, JavaScript, C#, etc.) and technologies (NodeJS, Apache Kafka, Apache Storm, ElasticSearch, MongoDB, Kibana, etc.).

Depending on which step of the process we find ourselves on, the format of the data may change. The data alays follows JSON specific formats, with subtle changes in the structure. The use of different format standards for the data allows us to implement a sustainable comunication within the different modules of the RAGE Analytics infrastructure. The following JSON formats are used for the data.

## Step 1 

(RAGE Analytics Tracker Client data) uses [xapi-seriousgames](https://github.com/e-ucm/xapi-seriousgames) JSON structure to send the data to the RAGE Analytics Backend Collector (step 2). Lets consider the following trace as an example.
```json
{
    "actor": { 
        "name": "wild-grey-fox",
        "account": {
            "homePage": "https://rage.e-ucm.es/",
            "name": "wild-grey-fox"
        }
    },
    "verb": {
        "id": "http://adlnet.gov/expapi/verbs/preferred"
    },
    "object": {
        "id": "http://example.com/games/SuperMarioBros/Alternatives/Menu_Start",
        "definition": {
            "type": "https://rage.e-ucm.es/xapi/seriousgames/activities/Alternative"
        }
    },
    "result": {
        "response": "Tutorial Mode",
        "extensions": {
            "https://rage.e-ucm.es/xapi/ext/performanceAnalysis": 0.7,
            "https://rage.e-ucm.es/xapi/ext/hasInventory": false,
            "https://rage.e-ucm.es/xapi/ext/previousResponse": "Job completed!"
        }
    },
    "timestamp": "2016-12-31T13:05:12Z"
}
```

It's a JSON formatted trace following the [xapi-seriousgames structure of an alternative](https://github.com/e-ucm/xapi-seriousgames#5-alternative). This trace informs the system that

    wild-grey-fox selected "Tutorial Mode" "Menu/Start" at "Dec 31, 2016 13:05:12 UTC"

For the purpose of this example, the xAPI trace carries some additional variables metadata. As specified in the xapi-seriousgames standard the variables are structured as extensions of the "result" sub-document of the document. The variables are:
 
    "performanceAnalysis": 0.7              // Type: Float
    "hasInventory": false,                  // Type: Boolean
    "previousResponse": "Job completed!"    // Type: String

## Step 2 

(RAGE Analytics Backend) outputs the data to the Kafka queue (step 3) in a simple JSON format. This JSON format collects the key information from the xapi-seriousgames input (step 2) structure into a simple JSON document adding some minor improvements to the data; 
    * Information about the Version of the game and the Cameplay of the student is added (a student can have multiple gameplays). This is useful to the RAGE Analytics Realtime (step 3) to perform specific analysis functions (for instance aggregations by game, gameplay or session).
    * Information from the [xapi-seriousgames](https://github.com/e-ucm/xapi-seriousgames) JSON structure is extracted. Full information can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js). The resulting simple JSON document is sent to Kafka queue to be analysed by the RAGE Analytics Realtime (step 3). The resulting simple JSON document is the following:
```json
{
    // Useful information for aggregation analysis, if needed
    "versionId": "123213...",
    "gameplayId": "1122233...",

    // Actor.name
    "name": "wild-grey-fox",

    // Verb.id
    "event": "preferred",
    // Object.id
    "target": "Menu_Start",
    // Object.definition.type
    "type": "Alternative",
    // Result.response
    "response": "Tutorial Mode",

    // Result.extensions parsing
    "performanceAnalysis": 0.7,
    "hasInventory": false,
    "previousResponse": "Job completed!",

    // Timestamp field used by the visualizations
    "timestamp": "2016-12-31T13:05:12Z"
}
```  

As we can se, the xapi-seriousgames structure has been greatly simplificated inside a simple JSON document preserving the key information such as "timestamp", "name", "event", "target", "type", response (extracted from Actor, Verb, Object and Result sub-documents) and the additional metadata variables ("performanceAnalysis", "hasInventory" and "previousResponse") from the extensions sub-document.

## Step 3

[RAGE Analytics Realtime]() pulls the simple JSON documents from Kafka and does the two following things:

### Sanitize the document for Kibana Visualizations

Sanitize the document and persist it inside an ElasticSearch index (step 4). The resulting JSON document is designed to be used by Kibana (step 4) to create visualizations. This process sanitizes some fields adding basic trace values useful for the Kibana visualizations. Kibana only allows numeric values for the Y-axis of its visualizations. In order to correctly display some common values (such as score or progress) we make sure they have a numeric format before persisting them in ElasticSearch for Kibana visualizations. The following changes are described below, for full information [here](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/DocumentBuilder.java#L82):

*  Adds "stored" field, similar to "timestamp" field. "stored" field informs about the moment the trace has been stored inside the ElasticSearch database. "timestamp" field describes the moment the trace has been created inside the [RAGE Analytics Tracker client](). Note that is different from "timestamp" field.
* Sanitizes "score" field (if available) to be a float field (if it is a "string") that can be used in the Y-axis of Kibana visualizations.
* Sanitizes "progress" field (if available) to be a float field (if it is a "string") that can be used in the Y-axis of Kibana visualizations.
* Sanitizes "health" field (if available) to be a float field (if it is a "string") that can be used in the Y-axis of Kibana visualizations.
* Sanitizes "time" field (if available) to be a float field (if it is a "string") that can be used in the Y-axis of Kibana visualizations.
* Sanitizes "success" field (if available) to be a boolean field (if it is a "string").
* Adds numeric hash codes for the fields "gameplayId", "event", "type" and "target" in case they are needed to be used in the Y-axis of Kibana visualizations with the following keys "gameplayId_hashCode", "event_hashCode", "type_hashCode" and "target_hashCode". Because these fields values are "strings" and it can be useful to display them in the Y-axis of Kibana. 

Considering the previous example, the final structure of the simple JSON document fully prepared to be persisted in ElasticSearch for Kibana visualizations (step 4) would be the following: 

```json
{
    // Fields comming from Kiaban, created in RAGE Analytics Backend (step 2) 
    "versionId": "123213...",
    "gameplayId": "1122233...",
    "name": "wild-grey-fox",
    "event": "preferred",
    "target": "Menu_Start",
    "type": "Alternative",
    "response": "Tutorial Mode",
    "performanceAnalysis": 0.7,
    "hasInventory": false,
    "previousResponse": "Job completed!",
    "timestamp": "2016-12-31T13:05:12Z",

    // Fields sanitized by the RAGE Analytics Realtime (step 3)
    "stored": "2016-12-31T13:05:44Z",
    "gameplayId_hashCode": 12322,
    "event_hashCode": 12323,
    "target_hashCode": 12324,
    "type_hashCode": 12325    
}
``` 

Note that the fields "score", "progress", "health", "time" and "success" are not available so there are no changes made to that part of the document. The changes made are:
1. Additional "stored" field with the moment the document has been stored inside the ElasticSearch database (note that is not the same as "timestamp" thich is the moment the document has been created inside the RAGE Analytics Tracker Client). 
2. Numeric hash codes for the fields "gameplayId", "event", "type" and "target" in case we want to display them in the Y-axis of Kibana visualizations. Kibana visualizations would use the corresponding hash code numeric value (Y-axis) and match it with the string value of the actual document, e.g. "preferred": 12323, "Menu_Start": 12324, "Alternative": 12325.

### Compute the realtime gameplay state for the Alerts $ Warnings System


## Why to create an analysis

RAGE Analytics provides a default realtime analysis
***
