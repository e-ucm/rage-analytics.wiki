You can integrate the **tracker** in your code to start generating traces from your game. These traces will be normally sent to an analysis server, however, you can also configure the tracker to store them locally for other purposes (debugging, manual analysis...).

To make the tracker work you need to do two things: configure the storage and start sending some traces.

# Storage types

## Network Storage
This storage sends the traces to an analysis server. The [RAGE Analytics Backend](https://github.com/e-ucm/rage-analytics-backend) server expects the tracker to be configured using the xAPI traces format. It needs the following configuration parameters:

* **Host**: where the server is at. This value usually looks like <rage_server_hostmane>/api/proxy/gleaner/collector. The [collector](https://github.com/e-ucm/rage-analytics-backend/wiki/Collector) is an endpoint designed to retrieve traces and send them to the analysis pipeline.
* **Tracking code**: an unique tracking code identifying the game. [This code is created in the frontend](https://github.com/e-ucm/rage-analytics/wiki/Tracking-code), when creating a new game.

## Local Storage
This storage writes the traces in a local file. It needs the path where the traces should be stored.

# Generating traces

The tracker exposes an API designed to collect, analyze and visualize the data. The  API consists on defining a set of **game objects**. A game object represents an element of the game on which players can perform one or several types of interactions. Some examples of player's interactions are:

* start or complete (interaction) a level (game object)
* increase or decrease (interaction) the number of coins (game object)
* select or unlock (interaction) a power-up (game object)

A **gameplay** is the flow of interactions that a player performs over these game objects in a sequential order.

The main typed of game objects supported are:

* [Completable](https://github.com/e-ucm/unity-tracker/blob/master/Assets/Format/CompletableTracker.cs)
* [Accessible](https://github.com/e-ucm/unity-tracker/blob/master/Assets/Format/AccessibleTracker.cs)
* [Alternative](https://github.com/e-ucm/unity-tracker/blob/master/Assets/Format/AlternativeTracker.cs)
* [TrackedGameObject](https://github.com/e-ucm/unity-tracker/blob/master/Assets/Format/GameObjectTracker.cs).

# Implementations

The tracker is implemented in the following technologies:

* Unity [GitHub Repo](https://github.com/e-ucm/unity-tracker)
* Libgdx (Java) [GitHub Repo](https://github.com/e-ucm/libgdx-tracker)