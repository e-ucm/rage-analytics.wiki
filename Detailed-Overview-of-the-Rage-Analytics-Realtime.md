The purpose of this document is to highlight the new backend infrastructure (a.k.a. Backend 2.0).

The major changes are:

-   Having only one Kafka topic per Game Version instead of one Kafka topic per Activity.
-   Having only one Storm Topology per type of analysis, e.g. default, thomas-kilmann, mean.
-   Preserving the xAPI Statement format of the traces (currently is being flattened) to ensure that no data is being lost in the transformation process.

As a consequence of these changes, the infrastructure of the Analytics Backend infrastructure has been adapted:

-   Only one kafka topic will be opened per Game Version Id which is where the Storm analysis pulls the data from.
-   Before being sent to the Kafka topic the collected xAPI Statements (from the collector) are being enriched in order to be prepared for the Storm analysis adding several fields. The result is a JSON document with the following fields:

    -   “statement”: the original statement received from the collector without changes. This is the statement that has been passed from the tracker and validated as correct.
    -   “gameId”: identifier of the game in case is needed for the analysis, e.g. future aggregations.
    -   “versionId”: identifier of the version in case is needed for the analysis, e.g. future aggregations.
    -   “classId”: identifier of the game in case is needed for the analysis, e.g. future aggregations.
    -   “activityId”: identifier of the game in case is needed for the analysis (such as data for Kibana Dashboards).
    -   “gameplayId”: identifier of the gameplay session in case is needed for the analysis (such as a results for Alerts and Warnings management).
    -   “session”: the current attempt count of the gameplay.
    -   “out”: flattened JSON object from the xAPI Statement: [https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow\#step-2---collector-to-real-time](https://www.google.com/url?q=https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow%23step-2---collector-to-real-time&sa=D&ust=1508343880332000&usg=AFQjCNE347_e_8I3yCwmzUj1xAgsoPe4Gw) 

-   One Storm Topology is deployed for each analysis type (default, thomas-kilmann, mean, etc.) that pulls data from the Kafka topic associated to the Version Id. These topologies should be restarted in case of system failure or the server has been restarted. The topology analyzes all the data from the game and writes in the corresponding ElasticSearch indices correctly formatted for Kibana Dashboards.

    -   default: writes on two indices;

        -   “activityId”: an index with the enriched traces (as described above) in a list (with the field “statement” not flattened).
        -   “results-activityId”: one document per “gameplayId” with the aggregated analysis correctly formatted for the Alerts and Warnings management.

    -   thomas-kilmann: writed in the index “thomas-kilmann-activityId” the documents received correctly formatted for the Thomas Kilmann Kibana Dashboards.
    -   mean: performs mean calculations per different specific fields within the “statement”.

A graphic representation of the Backend 2.0 infrastructure is shown below:

![image1](https://user-images.githubusercontent.com/5658058/31728707-4e2f266e-b42d-11e7-83c4-084c483958af.png)

Following the traces flow we can observe three main stages:

1.  Incoming Statements: The Collector module from the Analytics Backend receives sent data from the different clients (xAPI trackers) using the xAPI Serious Games Statements format. For more information check the xAPI Serious Games specification ([https://github.com/e-ucm/xapi-seriousgames](https://www.google.com/url?q=https://github.com/e-ucm/xapi-seriousgames&sa=D&ust=1508343880333000&usg=AFQjCNECL7jncL1fRDtpZBSJWAKRdo5BqQ)) or some of the implemented client-side trackers (unity-tracker: [https://github.com/e-ucm/unity-tracker](https://www.google.com/url?q=https://github.com/e-ucm/unity-tracker&sa=D&ust=1508343880334000&usg=AFQjCNHPa_oWyFtGB1ctf-9C5z15wK3-hQ), dotNet tracker: [https://github.com/e-ucm/ClientSideTrackerAsset](https://www.google.com/url?q=https://github.com/e-ucm/ClientSideTrackerAsset&sa=D&ust=1508343880334000&usg=AFQjCNFB3b8WzpMNRQUgnbFtKbCNFyBYHA), JavaScript Tracker: [https://github.com/e-ucm/js-tracker](https://www.google.com/url?q=https://github.com/e-ucm/js-tracker&sa=D&ust=1508343880334000&usg=AFQjCNGZrMM-bkRel3DmLC_MFV1O6Ro7pg)). The anonymized xAPI traces from the backend are also stored as a list of documents in an ElasticSearch index named versionId. These documents have the exact same type as the Enriched traces from stage 2 with the difference that the “actor” field of the “statement” is passed through an anonymization process. This index is used by the developer’s Kibana Dashboard.
2.  Enriched traces: Before sending traces to the Kafka topics the received Statements are enriched with further meta-data (gameId, versionId, classId, activityId and gameplayId) information. The added information is necessary for a correct analysis. This is the input for the analysis:

```json
{
    "statement": "xAPI statement object collected",
    "gameId": "identifier of the game in case is needed for the analysis",
    "versionId": "identifier of the version in case is needed for the analysis",
    "classId": "identifier of the class in case is needed for the analysis",
    "activityId": "identifier of the activity in case is needed for the analysis",
    "gameplayId": "identifier of the player gameplay in case is needed for the analysis",
    "session": "the current attempt count of the gameplay",
    "out": "flattened JSON object from the xAPI Statement"
}
```

1.  Analysis Output: The output of the enriched traces analyzed to produce a result. The result may vary depending on the type of analysis. Described below is the output of the three different predefined analysis available at the moment:

-   default: This analysis is available by default, hence the name. It performs two outputs, (1) for the Kibana Dashboard and (2) aggregated traces for the Alerts & Warnings Management:

1.  Kibana Dashboards: In order to interpret the data correctly Kibana Dashboards require an ElasticSearch index named by the activityId with a list documents (xAPI Statements). The output is an index named activityId with a list of the enriched documents from stage 2.
2.  Alerts & Warnings: Triggered when certain conditions are fulfilled. The name of this index is composed of results- prefix and the activityId, i.e. results-activityId.The index is composed on the current state of each player (identified by a gameplayId). An in-depth description about the format of the documents in this index can be viewed at the Compute the real-time gameplay state for the Alerts and Warnings System [https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow\#32-compute-the-real-time-gameplay-state-for-the-alerts-and-warnings-system](https://www.google.com/url?q=https://github.com/e-ucm/rage-analytics/wiki/Understanding-RAGE-Analytics-Traces-Flow%2332-compute-the-real-time-gameplay-state-for-the-alerts-and-warnings-system&sa=D&ust=1508343880338000&usg=AFQjCNGcsV5lltQlAF2ubb-K3NtjST6lFw). 

-   thomas-kilmann: Certain Kibana visualizations require an additional analysis. This analysis is performed by this analysis and is stored in the thomas-kilmann-activityId ElasticSearch index.
-   mean: This analysis computes the mean of certain attributes of the initial xAPI Statement.

