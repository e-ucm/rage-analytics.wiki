RAGE Analytics provides a way of defining the type of analysis that is performed over the received data and configuring the resulting analysis. [The RAGE Analytics Frontend](https://github.com/e-ucm/rage-analytics-frontend) provides a user interface to facilitate this process, described below:


# Select the Analysis

This steps allows the developer to define a customized analysis package (described below) that will be used to process the analysis data. 

--image

## The Analysis package

The analysis package is a .zip package composed of the following files. 

A zip file with a 'realtime.jar' (analysis) and 'flux.yml' (configuration) files, e.g.:

1. realtime.jar    // A jar file with the analysis topology in a correct Storm & Flux format.
1. flux.yml        // A configuration file for the analysis. More info. about the Storm-Flux
                   // specification: https://github.com/apache/storm/blob/master/external/flux/README.md

### realtime.jar

### flux.yml

The ‘flux.yml’ file can contain some variables that might be useful for the analysis:
* zookeeperURL
* mongoHost
* mongoPort
* mongoDB
* sessionId: this is a unique Id that must be used as the index name when writing the analysis documents to elasticsearch.
* elasticsearchUrl: used to connect to elasticsearch (the default elasticsearch port is 9200)

### The Default Package

A default analysis package is provided.

* An example of the default ‘flux.yml’ file can be found here: https://github.com/e-ucm/rage-analytics-backend/blob/master/default-flux.yml 
* The default realtime.jar file is generated from [RAGE Analytics Realtime]() project and the topology used can be found [here](https://github.com/e-ucm/rage-analytics-realtime/blob/master/src/main/java/es/eucm/gleaner/realtime/topologies/RealtimeTopology.java).
The default topology uses the [Storm Trident API](http://storm.apache.org/releases/1.0.1/Trident-tutorial.html) to:
1. Connect to Kafka queue using the `zookeeperURL` provided by the `flux.yml` file.
1. Start consuming data from Kafka, filter and transform it depending on the received format ([Completables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1341-completable), [Reachables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1341-reachable), [Variables](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1342-variables) and [Alternatives](https://github.com/e-ucm/xapi-seriousgames/blob/master/README.md#1343-alternatives)). More info. about the [tracking-model](https://github.com/e-ucm/xapi-seriousgames).
1. Persist the analyzed data to Mongo and Elasticsearch so that we can start configuring visualizations.

# Select the Index

# Select Visualizations

# Configure Fields

# Test the Configuration
