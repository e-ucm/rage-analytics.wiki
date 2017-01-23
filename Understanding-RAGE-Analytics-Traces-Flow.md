
The following table of contents is described in this document:

* [Considering a general flow of data](#considering-a-general-flow-of-data)
* [Step 1 - Tracker (Client) to Collector](#step-1---tracker-client-to-collector)
* [Step 2 - Collector (Backend) to Kibana then Storm Realtime](#step-2---collector-backend-to-kibana-then-storm-realtime)
* [Step 3 - Realtime, transforming data from Kafka to ElasticSearch](#step-3---realtime-transforming-data-from-kafka-to-elasticsearch)
    * Considerations
        * [Storm Flux configuration files](#storm-flux-configuration-files)
        * [Accessing Storm Flux configuration from Storm Trident code](#accessing-storm-flux-configuration-from-storm-trident-code)
        * [Conecting to Kibana to pull data and parsing the data to usable objects](#connecting-to-kibana-to-pull-data-and-parsing-the-data-to-usable-objects)
        * [Storm Trident computation](#storm-trident-computation)
        * ['sessionId' index](#sessionid-index)
        * ['results-sessionId' index](#results-sessionid-index)
    * [Step 3.1 - Sanitize the document for Kibana Visualizations](#31-sanitize-the-document-for-kibana-visualizations)
    * [Step 3.2 - Compute the realtime gameplay state for the Alerts and Warnings System](#32-compute-the-realtime-gameplay-state-for-the-alerts-and-warnings-system)
    * [Implementing a RAGE Analytics Realtime Analysis](#implementing-a-custom-rage-analytics-realtime-analysis)


## Considering a general flow of data

* **Step 1.** [RAGE Analytics Tracker (CLIENT)](https://github.com/e-ucm/unity-tracker) sends xAPI formatted [xapi-seriousgames]() traces from the client side (generally speaking because a student is playing a game, but the tracker can also be used to send traces directly from a test environment for testing purposes).
* **Step 2.** [The RAGE Analytics Backend Collector (BACKEND)](https://github.com/e-ucm/rage-analytics-backend) receives the sent traces. The xAPI formatted data is parsed into a simple JSON format with some minor additions (considering the traces are following the correct xAPI format) and sent to a Kafka topic.
* **Step 3.** [RAGE Analytics Realtime (BACKEND)](https://github.com/e-ucm/rage-analytics-realtime) pulls the simple-JSON data from the Kafka topic. Composes the realtime state information per player (analysis) and stores the data in two ElasticSearch indices. This data is used to create dashboards. To sumarize the Inputs/Outputs of this step:
    * Kafka (Input): Kafka partition (identified by the `sessionId`) containing the data from step 2.
    * ElasticSearch (output 1): index (identified by `sessionId`) containing the sanitized traces for Kibana visualizations (step 4).
    * ElasticSearch (output 2): index (identified by 'results-sessionId`) containing the gameplay state per player for the Alerts and Warnings system (step 5).
* **Step 4.** [Kibana (FRONTEND)](https://github.com/e-ucm/rage-analytics-frontend) queries one index to create the visualizations assigned.
* **Step 5.** [The Alert and Warnings System (FRONTEND)](https://github.com/e-ucm/rage-analytics-frontend) uses the second index to correctly trigger warnings or alerts depending on the configuration.

As we can see the workflow starts with the client-side (step 1) data collection of the infrastructure, passing through the backend (step 2 and 3) for the analysis, to finally end in the frontend (steps 4 and 5) dashboards of the teacher.

This is a complex process that requires the communication of different modules (client, backend, frontend) that are implemented using different programming languages (Java, JavaScript, C#, etc.) and technologies (NodeJS, Apache Kafka, Apache Storm, ElasticSearch, MongoDB, Kibana, etc.).

Depending on which step of the process we find ourselves on, the format of the data may change. The data alays follows JSON specific formats, with subtle changes in the structure. The use of different format standards for the data allows us to implement a sustainable comunication within the different modules of the RAGE Analytics infrastructure. The following JSON formats are used for the data.

## Step 1 - Tracker (Client) to Collector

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

## Step 2 - Collector (Backend) to Kibana then Storm Realtime

(RAGE Analytics Backend) outputs the data to the Kafka queue (step 3) in a simple JSON format. This JSON format collects the key information from the xapi-seriousgames input (step 2) structure into a simple JSON document adding some minor improvements to the data; 

* Information about the Version of the game and the Gameplay of the student is added (a student can have multiple gameplays). This is useful to the RAGE Analytics Realtime (step 3) to perform specific analysis functions (for instance aggregations by game, gameplay or session).
* Information from the [xapi-seriousgames](https://github.com/e-ucm/xapi-seriousgames) JSON structure is extracted. Full information can be found at the [RAGE Analytics Backend TracesConverter.js](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js). The resulting simple JSON document is sent to Kafka queue to be analysed by the RAGE Analytics Realtime (step 3). The resulting simple JSON document is the following:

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

As we can se, the xapi-seriousgames structure has been greatly simplified inside a simple JSON document preserving the key information such as "timestamp", "name", "event", "target", "type", response (extracted from Actor, Verb, Object and Result sub-documents) and the additional metadata variables ("performanceAnalysis", "hasInventory" and "previousResponse") from the extensions sub-document.

This transformation process is performed at the [RAGE Analytics Backend TracesConverter.js](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js). Some tests demmonstrating this process can be found at the [RAGE Analytics Backend TracesConverter Tests](https://github.com/e-ucm/rage-analytics-backend/blob/master/test/tests/tracesConverterTest.js).

## Step 3 - Realtime, transforming data from Kafka to ElasticSearch

Consider the following key notes:

* For our analysis we use [Apache Storm](http://storm.apache.org/index.html), "a free and open source distributed realtime computation system".

* In order to facilitate the deployment of realtime computations we use [Storm Flux](http://storm.apache.org/releases/2.0.0-SNAPSHOT/flux.html), "a framework for creating and deploying Apache Storm streaming computations with less friction".

* Furthermore, to facilitate our analysis API we use [Storm Trident](http://storm.apache.org/releases/1.0.2/Trident-tutorial.html), "a high-level abstraction for doing realtime computing on top of Storm".

The Inputs/Outputs of this step are:

* Kafka (Input): Kafka partition (identified by the `sessionId`) containing the data from step 2.
* ElasticSearch (output 1): index (identified by `sessionId`) containing the sanitized traces for Kibana visualizations (step 4).
* ElasticSearch (output 2): index (identified by 'results-sessionId`) containing the gameplay state per player for the Alerts and Warnings system (step 5).

#### Storm Flux configuration files

Our computation system is deployed through Flux. RAGE Analytics Backend exports the Flux configuration file (flux.yml) with required information to perform the analysis. The configuration file has the following values:

* `zookeeperURL`: used to connect to the kafka queue to consume traces.
* `sessionId`: this is a unique identifier that must be used as the index name when writing the analysis documents to ElasticSearch.
* `elasticsearchUrl`: used to connect to elasticsearch without the port (the default elasticsearch port is 9200) and persist the results.

More information about the Storm-Flux specification can be found at the [Storm Flux Documentation](https://github.com/apache/storm/blob/master/external/flux/README.md).

The previous variables are used by the RAGE Analytics Backend to compile a `flux.yml` configuration file with the following structure:

````yml
# required, otherwise it wont work
name: "{{sessionId}}"                          # Topology name, must be uniquely identified using the "sessionId" value (e.g. "57d95801c5b55edc3259b450")

# values substituted when the topology will be launched
config:
  topology.workers: 1
  topology.max.spout.pending: 1000
  zookeeperUrl: "{{zookeeperURL}}"             # Connects to Kafka (e.g. "localhost:2181")
  sessionId: "{{sessionId}}"                   # Value used for the ElasticSearch indices namming (e.g. "57d95801c5b55edc3259b450")
  elasticsearchUrl: "{{elasticsearchUrl}}"     # Connects ElasticSearch host (without the port e.g. "localhost", default port 9200)

# spout, bolts and streams definitions. Example: https://github.com/apache/storm/blob/master/external/flux/README.md#basic-word-count-example.
# Or topology Source. Example: https://github.com/apache/storm/blob/master/external/flux/README.md#existing-topologies
topologySource:
  className: "es.eucm.rage.realtime.Analysis"  # Name of the Storm Trident main class inside the "realtime-jar-with-dependencies.jar"
```

As we can see these are the Storm Flux configuration parameters, defined inside the `flux.yml` file. The next step is to describe how we can access them from our code.

#### Accessing Storm Flux configuration from Storm Trident code

This `flux.yml` file is executed with the Storm Trident analysis files defined within a `.jar` file (`realtime-jar-with-dependencies.jar`). Storm Flux executes a Storm Trident defined topology specifying the topology source class name. Our main analysis class is [Analysis.java](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/Analysis.java). The method required by Storm Flux is [`Analysis#getTopology(Map<String, Object> conf)`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/Analysis.java#L50). Within the code of our analysis we can easily access the `flux.yml` configuration values (previously described):

```Java
// Storm flux Start-up function
public StormTopology getTopology(Map<String, Object> conf) {

    /*
      Note that 'conf' object contains the Storm Flux configuration parameters (defined in the 'flux.yml' file).
      As a Java Map, the values can easily be accessed. For instance:

          String sessionId = conf.get("sessionId").toString();
          String zookeeperUrl = conf.get("zookeeperUrl").toString();
          String elasticsearchUrl= conf.get("elasticsearchUrl").toString();
    */

    String sessionId = conf.get("sessionId").toString();
    String zookeeperUrl = conf.get("zookeeperUrl").toString();
    return buildTopology(conf, sessionId, zookeeperUrl);
}
```

Once we know how to access the Flux configuration parameters, the next step is to connect to Kafka (topic as "sessionId") and pull data into the system to analyse it. For further understanding keep reading below.

#### Connecting to Kibana to pull data and parsing the data to usable objects

Connecting to Kibana from the Storm Trident Java API its very simple, as we can see in the following example:

```java

	/**
	 * A {@link RealtimeTopology} that pulls data from Kafka and passes the
	 * traces to the topology as Map<String, Object> objects under the touple
	 * tag "trace".
	 * 
	 * Exports a tuple identified under the field keys <"versionId", "trace">
	 * with the values <sessionId, Map<String, Object>>
	 * 
	 * @param sessionId
	 */
	public KafkaTopology(String sessionId) {
		this.sessionId = sessionId;
	}

	/**
	 * Connects to Kafka topic (identified by "sessionId") using an
	 * {@link OpaqueTridentKafkaSpout}. Note that this spout requires an
	 * additional implementation of opaque values persistence to work correctly.
	 * 
	 * @param zookeeperUrl
	 * @param elasticStateFactory
	 */
	public void prepare(String zookeeperUrl, ESStateFactory elasticStateFactory) {
		// ZooKeeper configuration for the TridentKafkaConfig
		BrokerHosts zk = new ZkHosts(zookeeperUrl);

		// Kafka configuration for the OpaqueTridentKafkaSpout
		TridentKafkaConfig spoutConf = new TridentKafkaConfig(zk, sessionId,
				sessionId);
		spoutConf.scheme = new SchemeAsMultiScheme(new StringScheme());

		// Spout pulling data from Kafka topic "sessionId" under the "str" field
		// key
		OpaqueTridentKafkaSpout spout = new OpaqueTridentKafkaSpout(spoutConf);

		// Prepares a Kafka stream for the {@link RealtimeTopology} analysis
		super.prepare(newStream("kafka-spout", spout), elasticStateFactory);
	}

	@Override
	protected Stream createTracesStream(Stream stream) {
		// Parse string data (identified by "str") to a tuple as follows:
		// Signature <"versionId", "trace">
		// Value <"sessionId", Map<String, Object>> with the value of the trace
		// received from the Kafka topic.
		return stream.each(new Fields("str"), new JsonToTrace(sessionId),
				new Fields("versionId", "trace"));
	}
```

For a full view at the code check out [RAGE Analytics Realtime KafkaTopology.java file](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/KafkaTopology.java) which is nothing more than an extension of [RAGE Analytics RealtimeTopology.java file](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java) that pulls data from a Kafka topic identified by the "sessionId" as a Storm Topology Spout.

#### Storm Trident computation

[RAGE Analytics Realtime]() project defines Storm Trident computation. 

Using the Storm Trident API we process the data to:

1. Sanitize each pulled document for Kibana Visualizations. Persists into **"sessionId"** ElasticSearch index as it can bee seen my the value returned from the method [`getTracesIndex`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/utils/DBUtils.java).
2. Compute the realtime gameplay state for the Alerts and Warnings System. Persists into **"results-sessionId"** ElasticSearch index as it can bee seen my the value returned from the method [`getResultsIndex`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/utils/DBUtils.java).

After the realtime analysis computation the resulting data is persisted inside two different ElasticSearch indices. These indices must be named with the values of "sessionId" and "results-sessionId". "sessionId" is a unique identifier of the class session of gameplay. A session is considered a time frame on which students play the game (e.g. a two hours exam), it has a starting date and it can end, or remain open forever. During a session multiple students play a game. Their traces are colected and processed by the system (described above). "sessionId" value is provided to the analysis by the RAGE Analytics Backend and it can be easily accessed as a configuration constant, described above (Flux deployment).

Note that these two ElasticSearch index ("sessionId" and "results-sessionId") are used later in the process and they must follow a defined structure.

#### 'sessionId' index 

`sessionId` is used by the Kibana visualizations. This index has a document entry for each trace sent. For a correct display of Kibana visualizations each JSON document (a.k.a. trace) must have a `timestamp` field with a correctly formated `date` type (e.g. `"timestamp": "2016-12-31T13:05:12Z")` and the aditional data used by the Kibana Visualizations (e.g. score, progress, choice, etc). An example of this index format would be:

```json
...
{
    ...
    // Trace data "sanitized" explained below
    ...
    "timestamp": "2016-12-31T13:05:12Z"
},
{
    ...
    // Trace data "sanitized" explained below
    ...
    "timestamp": "2016-12-31T13:05:13Z"
},
{
    ...
    // Trace data "sanitized" explained below
    ...
    "timestamp": "2016-12-31T13:05:14Z"
},
{
    ...
    // Trace data "sanitized" explained below
    ...
    "timestamp": "2016-12-31T13:05:15Z"
}
...
```

As we can see, the `sessionId` index is composed of one document per trace received with the correct `timestamp` and additional data from the trace "sanitized" (explained in the step 3.1).

#### 'results-sessionId' index 

`results-sessionId` index is composed of one document for each different player in the session (sessionId). Each document stores the game play state data analyzed for each different type of trace received. The data analyzed per type of trace is the following:

* Completable: We store how many times a completable trace has been `initialized`, `progressed` or `completed` by the player.
* Accessible: How many times an anternative has been `accessed` or `skipped` by the player.
* Alternative: How many times an alternative has been `selected` or `unlocked` by the player.
* GameObject: How many times a gameObject has been `interacted` or `used` by the player.

The resulting structure of the `results-sessionId` index looks like the following:

```json

{
    "gameplayId":"142352...",
    // Realtime GamePlay State data
    ...
},
{
    "gameplayId":"142252...",
    // Realtime GamePlay State data
    ...
},
{
    "gameplayId":"142542...",
    // Realtime GamePlay State data
    ...
}

```

As we can se this index contains one document per player (identified by the `gameplayId`) that is playing the given session (identified by the `sessionId` value). This allows us to query information about the game play state of each player of a session in order to display an alerts and warnings system to the teacher. See step 3.2 for an in-depth look at the contents of a "game play state".

### 3.1 Sanitize the document for Kibana Visualizations

Sanitize the document and persist it inside an ElasticSearch index (step 4). The resulting JSON document is designed to be used by Kibana (step 4) to create visualizations. This process sanitizes some fields adding basic trace values useful for the Kibana visualizations. The Storm Trident stream definition is as follows:

```java

    // ... previous stream topology configuration...

    GameplayStateUpdater gameplayStateUpdater = new GameplayStateUpdater();
    Stream tracesStream = createTracesStream(traces);

    /** ---> Analysis definition <--- **/
    
    /* --> Analyzing for Kibana visualizations (traces index, 'sessionId') <-- */

    // For each "trace" (from step 2) that we receive
    // Create an ElasticSearch "sanitized" document identified as "document"
    // Finally persist the "document" to the "sessionId" ElasticSearch index 
    tracesStream.each(
        new Fields("trace"),
            new DocumentBuilder(elasticStateFactory.getConfig()
                .getSessionId(), "trace"), new Fields("document"))
            .partitionPersist(elasticStateFactory, new Fields("document"),
                new TraceStateUpdater());

   // ... continue with further topology configuration...
```

[Defining the analysis stream](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L48): for each "trace" that we recieve from Kafka, [sanitize the trace](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/DocumentBuilder.java#L82) and persist it to [`sessionId`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/ESGameplayState.java#L173) ElasticSearch index (traces index).

Kibana only allows numeric values for the Y-axis of its visualizations. In order to correctly display some common values (such as score or progress) we make sure they have a numeric format before persisting them in ElasticSearch for Kibana visualizations. The following changes are described below, for full information [RAGE Analytics Realtime DocumentBuilder#buildTrace method](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/DocumentBuilder.java#L82):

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

This document is stored in ElasticSearch exactly as presented above. RAGE Analytics Realtime stores a "sanitized" document for each trace pulled from Kafka (added by the RAGE Analytics Backend). All the documents pulled from Kafka are sanitized and stored inside an ElasticSearch index with the name "sessionId"

### 3.2 Compute the realtime gameplay state for the Alerts and Warnings System

The realtime gameplay state per player is stored in the `results-sessionId` index of ElasticSearch. The gameplay state contains information about the traces sent by a given player. Counts how many different types of traces (completable, accessible, alternative, gameobject) have been sent by each player.

The Storm Trident stream definition is the following:

```java
    // ... previous stream topology configuration...

	/* --> Analyzing for the Alerts and Warnings system (results index, 'results-sessionId') <-- */

	// 1 - For each "trace" (from Kibana) that we receive
	// 2 - Extract the fields "gameplayId" and "event" so that we can play with it below
	Stream gameplayIdStream = tracesStream.each(new Fields("trace"),
			new TraceFieldExtractor("gameplayId", "event"), new Fields(
					"gameplayId", "event"));

	// 3 - For each "trace" (from Kibana) that we receive
	// 4 - Extract the field 'timestamp' and add it to the document per 'gameplayId' (player)
	gameplayIdStream
			.each(new Fields("trace"),
					new TraceFieldExtractor("timestamp"),
					new Fields("timestamp"))
			.each(new Fields("timestamp"),
					new SimplePropertyCreator("timestamp", "timestamp"),
					new Fields("p", "v"))
			.partitionPersist(elasticStateFactory,
					new Fields("versionId", "gameplayId", "p", "v"),
					gameplayStateUpdater);

	// 5 - Add the name of the given player to the document ('gameplayId')
	gameplayIdStream
			.each(new Fields("trace"), new TraceFieldExtractor("name"),
					new Fields("name"))
			.each(new Fields("name"),
					new SimplePropertyCreator("name", "name"),
					new Fields("p", "v"))
			.partitionPersist(elasticStateFactory,
					new Fields("versionId", "gameplayId", "p", "v"),
					gameplayStateUpdater);

	// Alternatives (selected & unlocked) processing
	// 6 - For each "selected" or "unlocked" trace (alternative type)
	// 7 - Count the amount of different "responses" have been made (Group By "response")
	gameplayIdStream
			.each(new Fields("event", "trace"),
					new FieldValuesOrFilter("event", "selected", "unlocked"))
			.each(new Fields("trace"),
					new TraceFieldExtractor("target", "type", "response"),
					new Fields("target", "type", "response"))
			.each(new Fields("trace", "type", "event", "target", "response"),
					new PropertyCreator("trace", "event", "type", "target"),
					new Fields("p", "v"))
			.groupBy(
					new Fields("versionId", "gameplayId", "event", "type",
							"target", "response"))
			.persistentAggregate(elasticStateFactory, new Count(),
					new Fields("count"));

	// Accessible (accessed & skipped)), GameObject (interacted & used) and
	// Completable (initialized) processing
	// 8 - For each "accessed", "skipped" (Accessible), "initialized" (Completable), "interacted or "used" (GameObject) trace
	// 9 - Count the amount of different "targets" have been made (Group By "target")
	gameplayIdStream
			.each(new Fields("event", "trace"),
					new FieldValuesOrFilter("event", "accessed", "skipped",
							"initialized", "interacted", "used"))
			.each(new Fields("trace"),
					new TraceFieldExtractor("target", "type"),
					new Fields("target", "type"))
			.each(new Fields("trace", "type", "event", "target"),
					new PropertyCreator("trace", "event", "type", "target"),
					new Fields("p", "v"))
			.groupBy(
					new Fields("versionId", "gameplayId", "event", "type",
							"target"))
			.persistentAggregate(elasticStateFactory, new Count(),
					new Fields("count"));

	// Completable (Progressed) processing
	// 10 - For each "progressed" (Completable) trace
	// 11 - Update the "progress" field to its latest value
	gameplayIdStream
			.each(new Fields("event", "trace"),
					new FieldValueFilter("event", "progressed"))
			.each(new Fields("trace"),
					new TraceFieldExtractor("target", "type", "progress"),
					new Fields("target", "type", "progress"))
			.each(new Fields("progress", "type", "event", "target"),
					new SuffixPropertyCreator("progress", "progress",
							"event", "type", "target"),
					new Fields("p", "v"))
			.partitionPersist(elasticStateFactory,
					new Fields("versionId", "gameplayId", "p", "v"),
					gameplayStateUpdater);

	// Completable (Completed) processing for field "success"
	// 10 - For each "progressed" (Completable) trace
	// 11 - Update the "success" field to its latest value
	gameplayIdStream
			.each(new Fields("event", "trace"),
					new FieldValueFilter("event", "completed"))
			.each(new Fields("trace"),
					new TraceFieldExtractor("target", "type", "success"),
					new Fields("target", "type", "success"))
			.each(new Fields("success", "type", "event", "target"),
					new SuffixPropertyCreator("success", "success",
							"event", "type", "target"),
					new Fields("p", "v"))
			.partitionPersist(elasticStateFactory,
					new Fields("versionId", "gameplayId", "p", "v"),
					gameplayStateUpdater);

	// Completable (Completed) processing for field "score"
	// 10 - For each "progressed" (Completable) trace
	// 11 - Update the "score" field to its latest value
	gameplayIdStream
			.each(new Fields("event", "trace"),
					new FieldValueFilter("event", "completed"))
			.each(new Fields("trace"),
					new TraceFieldExtractor("target", "type", "score"),
					new Fields("target", "type", "score"))
			.each(new Fields("score", "type", "event", "target"),
					new SuffixPropertyCreator("score", "score", "event",
							"type", "target"), new Fields("p", "v"))
			.partitionPersist(elasticStateFactory,
					new Fields("versionId", "gameplayId", "p", "v"),
					gameplayStateUpdater);

	/* --> Additional/custom analysis needed can be added here or changing the code above <-- */

    // ...

```

For further information a [RAGE Analytics Realtime Topology local test](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/test/java/es/eucm/rage/realtime/RealtimeTopologyTest.java) tests the above topology on a local cluster, receiving data from a local file ([traces.txt](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/test/resources/traces.txt)). 
The resulting format inside the ElasticSearch `results-sessionId` index looks as the following example: 

```json
{
        "gameplayId": "123432234...",
        "name": "wild-grey-fox",
        "progressed": { // progressed xAPI verb
            "level": { // level xAPI activity type
                "DolorToracico": {
                    "progress": 1
                }
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": {
                    "progress": 1
                }
            }
        },
        "selected": { // selected xAPI verb
            "menu": { // menu xAPI activity type
                "Inicio": {
                    "Atragantamiento": 1,
                    "Inconsciente": 1,
                    "DolorToracico": 1
                }
            },
            "alternative": { // alternative xAPI activity type
                "ComoAsistir": {
                    "DolorToracico": 1
                }
            },
            "question": { // question xAPI activity type
                "INCQueSucede": {
                    "Un hombre está inconsciente en el suelo": 1,
                    "Hay un tio tirado en el suelo": 1
                }
            }
        },
        "initialized": { // initialized xAPI verb
            "level": { // level xAPI activity type
                "Atragantamiento": 1,
                "Inconsciente": 1,
                "DolorToracico": 1
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": 3
            }
        },
        "interacted": { // interacted xAPI verb
            "non-player-character": { // non-player-character xAPI activity type
                "Persona": 2,
                "Victima": 7
            }
        },
        "accessed": { // accessed xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1
            },
            "area": { // area xAPI activity type
                "FinAtragantamiento": 1
            }
        },
        "skipped": { // skipped xAPI verb
            "cutscene": { // cutscene xAPI activity type
                "VideoInciarTos": 1
            }
        },
        "completed": { // completed xAPI verb
            "level": { // level xAPI activity type
                "DolorToracico": {
                    "success": true,
                    "score": 0.4
                }
            },
            "serious-game": { // serious-game xAPI activity type
                "JuegoCompleto": {
                    "success": true,
                    "score": 0.6666667
                }
            }
        }
},
{
        "gameplayId": "3214325345...",
        // Player 2 data...
        ... 
},

// Another player's data...
...

```

As we can see a count of each type of trace sent by each player is stored in this index. This information is used to display an alerts and warnings system to the teacher about each player. More information about configuring the alerts and warnings system can be found [at the official configuration guide](https://github.com/e-ucm/rage-analytics/wiki/Alerts-and-warnings).

### Implementing a custom RAGE Analytics Realtime Analysis

This is a list of considerations before implementing a new RAGE Analytics Realtime file.

* The analysis package must follow the restrictions described at the [Configuring the Analysis Package](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#the-analysis-package).
* Starting method of our topology class can be found at the [RAGE Analytics Realtime Analysis.java class](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/Analysis.java#L50).
* Example connecting to Kafka to pull data at the [RAGE Analytics Realtime KafkaTopology.java class](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/KafkaTopology.java#L37).
* Converting String data from Kafka to [JSON](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/functions/JsonToTrace.java) objects at the [RAGE Analytics Realtime KafkaTopology.java class](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/KafkaTopology.java#L48).
* ElasticSearch indices names definition at the [RAGE Analytics Realtime DBUtils.java class](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/utils/DBUtils.java#L58), methods `getTracesIndex(String sessionId)` and `getResultsIndex(String sessionId)`.
* Topology definition (Storm Trident API) at the [RAGE Analytics Realtime RealtimeTopology.java class](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L41).
    * [Sanitizing traces](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/DocumentBuilder.java#L82) and [defining the analysis stream](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L48) and persisting it to [`sessionId`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/ESGameplayState.java#L173) ElasticSearch index (traces index).
    * [Realtime GamePlay State](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java#L55) analysis definition and persisting to [`results-sessionId`](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/states/ESGameplayState.java#L69) ElasticSearch index (results index).
* Topology [tests example](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/test/java/es/eucm/rage/realtime/RealtimeTopologyTest.java).
* Project [dependencies](https://github.com/e-ucm/rage-analytics-realtime/blob/master/pom.xml#L37) assembled at the [jar.xml assembly file](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/assembly/jar.xml).