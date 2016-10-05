RAGE Analytics provides a way of defining the type of analysis that is performed over the received data and configuring the resulting analysis. [The RAGE Analytics Frontend](https://github.com/e-ucm/rage-analytics-frontend) provides a user interface to facilitate this process, described below:


# Select the Analysis
This step allows the developer to define a customized analysis package that will be used to process the analysis data. 

![1_select_analysis](https://cloud.githubusercontent.com/assets/5658058/16236614/505a8c16-37d9-11e6-922f-cf98d3b5a9d5.png)
**Figure 1**.: analysis selection.

## The Analysis package

An analysis takes data from any source (for example, interaction data from games) and stores it for later visualization.
The analysis package is a .zip package composed of the following files:

1. realtime.jar    (analysis). A jar file with the analysis topology in a correct Storm & Flux format.
1. flux.yml        (configuration). A configuration file for the analysis. More info. about the Storm-Flux specification: https://github.com/apache/storm/blob/master/external/flux/README.md

### realtime.jar

The 'realtime.jar' contains the classes (and dependencies) referenced within the 'flux.yml' configuration file. It may also contain the complete topology used in the analysis and launched by Flux, [more info](https://github.com/apache/storm/blob/master/external/flux/README.md#existing-topologies).

The [RAGE Analytics Backend](https://github.com/e-ucm/rage-analytics-backend) transforms the received xAPI Statements into data that will be sent to the realtime analysis. The received data from the [RAGE Analytics Tracker clients](https://github.com/e-ucm/unity-tracker) is transformed to the following JSON format:

```
{
     event: 'var', 'choice', 'zone', 'set', 'increase', 'decrease',...
     target: <the event target>,
     value: <the new value of the target>,
     gameplayId: '12321...',
     versionId: '12343234...'
}
```

This transformation process is performed [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/tracesConverter.js). Some tests demmonstrating this process can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/test/tests/tracesConverterTest.js).

### flux.yml

The 'flux.yml' file can contain some variables that might be useful for the analysis:
* zookeeperURL: used to connect to the kafka queue to consume traces.
* mongoHost: Mongo DB info. to persist the results.
* mongoPort
* mongoDB
* sessionId: this is a unique identifier that must be used as the index name when writing the analysis documents to elasticsearch.
* elasticsearchUrl: used to connect to elasticsearch (the default elasticsearch port is 9200) and persist the results.


The basic information contained inside the 'flux.yml' file is:

```yml
# required, otherwise it wont work
name: "{{sessionId}}"    

# values substituted when the topology will be launched
config:                  
  topology.workers: 1
  topology.max.spout.pending: 1000
  zookeeperUrl: "{{zookeeperURL}}"
  mongoHost: "{{mongoHost}}"
  mongoPort: {{mongoPort}}
  mongoDB: "{{mongoDB}}"
  sessionId: "{{sessionId}}"
  elasticsearchUrl: "{{elasticsearchUrl}}"

# spout, bolts and streams definitions. Example: https://github.com/apache/storm/blob/master/external/flux/README.md#basic-word-count-example.
# or topology Source. Example: https://github.com/apache/storm/blob/master/external/flux/README.md#existing-topologies
topologySource:
  className: "es.eucm.gleaner.realtime.RealTime"
```


### The Default Package

A default analysis package is provided.

* An example of the default ‘flux.yml’ file can be found here: https://github.com/e-ucm/rage-analytics-backend/blob/master/default-flux.yml 
* The default realtime.jar file is generated from [RAGE Analytics Realtime](https://github.com/e-ucm/rage-analytics-realtime) project and the topology used can be found [here](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/rage/realtime/topologies/RealtimeTopology.java).


The default topology uses the [Storm Trident API](http://storm.apache.org/releases/1.0.1/Trident-tutorial.html). The default topology is launched using the [Flux Trident API Support](https://github.com/apache/storm/blob/master/external/flux/README.md#micro-batching-trident-api-support). The default topology does the following operations:


1.  Connect to Kafka queue using the `zookeeperURL` provided by the `flux.yml` file.
1.  Start consuming data from Kafka, filter and transform it depending on the received format ([Completables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1341-completable), [Reachables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1341-reachable), [Variables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1342-variables) and [Alternatives](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1343-alternatives)). More info. about the [tracking-model](https://github.com/e-ucm/xapi-seriousgames).
1.  Persist the analyzed data to Mongo and Elasticsearch so that we can start configuring visualizations.

# Select the Index
Kibana uses this index to know where it should store the data. We can create a file with our own index and upload it or directly write it inside the JSON text area. This text area has the default index as an example.

![2_select_index](https://cloud.githubusercontent.com/assets/5658058/16236615/505cf8c0-37d9-11e6-9e29-22610856feb7.png)
**Figure 2**.: index selection.

Kibana and Elastic Search use "Index Patterns" to describe the structure of the data that they display or query. Your analysis should bundle an Index Pattern.

## The Default Index

A default index is registered when the system starts. The default index is configured to connect Kibana default visualizations with the results from the Storm Flux realtime analysis. An example of the default index can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/kibana/defaultIndex.js).

# Select Visualizations
We have to upload the visualizations that we want to use to show the results of the analysis. For that, we can upload a file with the visualization or write it in the textarea. The visualization is stored in the server as a template so they can be used in several games. All added visualizations will be displayed as a list. We can choose what visualizations we want to use in the current game.

![3_select_visualizations](https://cloud.githubusercontent.com/assets/5658058/16236616/505f0700-37d9-11e6-914e-f34ad928f39c.png)
**Figure 3**.: visualizations selection.

Visualization templates describe families of graphics and plots; a Visualization Template, when, combined with fields from an Index Pattern, fully describes a visualization, which can then be populated with data.

## How to Create Your Own Visualizations

We use Kibana as our dashboard engine. Kibana is a powerful dashboard configuration tool and we can use it to define our own customized visualizations. Kibana has a [user guide](https://www.elastic.co/guide/en/kibana/5.0/visualize.html) about visualizations configuration. Once we have configured our dashboard, we will have to [export](https://www.elastic.co/guide/en/kibana/5.0/managing-saved-objects.html) the information related with the attached index and the visualization as JSON objects and import them into RAGE.

## The Default Visualizations

Some default visualizations are registered when the system starts. The default visualizations use the default index (also registered when the system starts) to query data from Elasticsearch and display the data in a predefined format. The default visualizations can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/kibana/defaultVisualizations.js).


Examples of some of the default visualizations:

![total_session_players](https://cloud.githubusercontent.com/assets/5658058/16264796/d16ae29a-387b-11e6-861e-5ebb8218ada0.png)

**Figure 4**.: number of players visualization.

![total_session_traces_count](https://cloud.githubusercontent.com/assets/5658058/16264795/d1661152-387b-11e6-97da-5cd55c064d43.png)

**Figure 5**.: number of session traces visualization.

![different_alternatives_preferred](https://cloud.githubusercontent.com/assets/5658058/16264794/d15697ae-387b-11e6-93dc-1bc08fec424d.png)

**Figure 6**.: number of different alternatives preferred visualization.

![average_score_per_player](https://cloud.githubusercontent.com/assets/5658058/16264793/d1429a9c-387b-11e6-8087-babd28e8909e.png)

**Figure 7**.: average score per player visualization.

![activity_session](https://cloud.githubusercontent.com/assets/5658058/16264502/52d8fd6e-387a-11e6-9a1b-c2eae32220a9.png)

**Figure 8**.: sessions over time visualization.

![alternatives_count_session](https://cloud.githubusercontent.com/assets/5658058/16236607/5035ee06-37d9-11e6-88d3-bbba76c0880f.png)

**Figure 9**.: alternatives per player visualization.

![alternatives_responses_session](https://cloud.githubusercontent.com/assets/5658058/16236609/5036e216-37d9-11e6-8ca7-c6a91c67f321.png)

**Figure 10**.: alternatives responses visualization.

![players_activity_over_time_session](https://cloud.githubusercontent.com/assets/5658058/16236608/503684ce-37d9-11e6-80b0-819a0c970fec.png)

**Figure 11**.: players activity over time visualization.

![xapi_verbs_session](https://cloud.githubusercontent.com/assets/5658058/16236612/50506718-37d9-11e6-9c6b-9d70e272ccb9.png)

**Figure 12**.: xAPI verbs visualization.

![activity_count_per_player_session](https://cloud.githubusercontent.com/assets/5658058/16236618/506ec51e-37d9-11e6-8feb-3506877808b2.png)

**Figure 13**.: activity per session visualization.

# Configure Fields
Once we have selected the index and visualizations that you want to display to the teacher, we have to choose which fields each visualization will use. Displayed as a table, with a visualization field list, we can select the fields of our analysis (index). We can upload a single display for different games, and configure fields that must be used in each game.

![4_configure_fields](https://cloud.githubusercontent.com/assets/5658058/16236617/5065250e-37d9-11e6-9073-2aba0b16c4e6.png)
**Figure 14**.: fields configuration.

# Test the Configuration
Following the previous steps, we have correctly configured the dashboards available to a user with the teacher role. If we wish to test the visualizations and the available analysis we can add a statements file with xAPI straces (JSON-formatted). The format of the JSON file is defined [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/routes/sessions.js#L361). You can obtain an example file with data to test your visualizations [here](https://github.com/RotaruDan/rage-analytics/files/326087/statements.txt). A dashboard with the selected visualizations will be displayed:

![all_session](https://cloud.githubusercontent.com/assets/5658058/16236604/4f932978-37d9-11e6-9421-c1546b9e7a36.png)
**Figure 15**.: configuration test result. 

Note that if the visualizations display zero results, it can be caused because of the lack of data to fillthe given visualization, in which case we will need to use a bigger testing set: 

![no_results](https://cloud.githubusercontent.com/assets/5658058/16336580/d648b76c-3a0e-11e6-859e-d8b41a618db8.png)

**Figure 16**.: no results message. 

It can also be caused because the testing data uses a different time-frame that the established by the dashboard. In order to set a personalized time-frame, we will have to define the time range used by the dashboard and, possibly, the auto-refresh rate:

![time_frame](https://cloud.githubusercontent.com/assets/5658058/16336581/d6490636-3a0e-11e6-864a-f17316dcf40d.png)

**Figure 17**.: set a time-frame in Kibana. 

Once a game has correctly been configured, the defined visualizations (and dashboards) will be available for the teacher when a class (session) is created.