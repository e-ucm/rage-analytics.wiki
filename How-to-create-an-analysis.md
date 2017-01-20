Considering a general flow of data:

1. RAGE Analytics Tracker (CLIENT) sends xAPI formatted traces from the client side (generally speaking because a student is playing a game, but the tracker can also be used to send traces directly from a test environment for testing purposes)
2. The RAGE Analytics Backend Collector (BACKEND) receives the sent traces. The xAPI formatted data is parsed into a simple JSON format with some minor additions (considering the traces are following the correct xAPI format) and sent to a Kafka topic.
3. RAGE Analytics Realtime (BACKEND) pulls the simple-JSON data from the Kafka topic. Composes the realtime state information per player (analysis) and stores the data in two ElasticSearch indices. This data is used to create dashboards.
4. Kibana (FRONTEND) queries one index to create the visualizations assigned.
5. The Alert and Warnings System (FRONTEND) uses the second index to correctly trigger warnings or alerts depending on the configuration.

As we can see the workflow starts with the client-side (step 1) data collection of the infrastructure, passing through the backend (step 2 and 3) for the analysis, to finally end in the frontend (steps 4 and 5) dashboards of the teacher.

This is a complex process that requires the communication of different modules (client, backend, frontend) that are implemented using different programming languages (Java, JavaScript, C#, etc.) and technologies (NodeJS, Apache Kafka, Apache Storm, ElasticSearch, MongoDB, Kibana, etc.).

Depending on which step of the process we find ourselves on, the format of the data may change. The data alays follows JSON specific formats, with subtle changes in the structure. The use of different format standards for the data allows us to implement a sustainable comunication within the different modules of the RAGE Analytics infrastructure. The following JSON formats are used for the data.

1. Step 1 (RAGE Analytics Tracker Client data) uses [xapi-seriousgames](https://github.com/e-ucm/xapi-seriousgames) JSON structure to send the data to the RAGE Analytics Backend Collector (step 2). E.g.
```json
{
    "actor": { "..." },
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
        "response": "Tutorial Mode"
    },
    "timestamp": "2016-12-31T13:05:12Z"
}
```
2. Step 2 (RAGE Analytics Backend) outputs the data to the Kafka queue (step 3) in a simple JSON format. This JSON format collects the key information from the xapi-seriousgames input format into a simple JSON document adding some minor improvements to the data; 
    * The actor's name is anonymized so that no sensitive information is passed further along the data flow
    * Information about the Version of the game and the Class of the game is added. This is useful to the RAGE Analytics Realtime (step 3) to perform specifis analysis functions (for instance aggregations by game, class or session).

An analysis is a way of transforming data from a source before storing it following a specific format to 

## Why to create an analysis

RAGE Analytics provides a default realtime analysis