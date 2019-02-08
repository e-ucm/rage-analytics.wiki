# Contents

* **[Introduction](#introduction)**
* **[Storage types](#storage-types)**
	* [Network storage](#network-storage)
	* [Local storage](#local-storage)
* **[Generating traces](#generating-traces)**
* **[Implementations](#implementations)**

## Introduction
You can integrate the tracker in your code to start generating traces from your game. These traces will be usually sent to an analysis server, however, you can also configure the tracker to store them locally for other purposes (debugging, manual analysis...).

To make the tracker work you need to [configure the storage](#storage-types) and [start sending traces](#generating-traces).

Currently, we provide some [tracker implementations](#implementations).

## Storage types

### Network Storage
This storage sends the traces to an analysis server. The [[rage-analytics back-end | Back end Overview]] server expects the tracker to be configured using the xAPI traces format. It needs the following configuration parameters:

* `Host`: of the server. This value usually looks like `<rage_server_hostmane>/api/proxy/gleaner/collector`. The [[collector | Back end collector]] is an endpoint designed to retrieve traces and send them to the analysis pipeline.
* `Tracking code`: a unique tracking code identifying the game. [[This code | Tracking code]] is created in the frontend when creating a new game.

### Local Storage
This storage writes the traces in a local file. It needs the path where the traces should be stored.

## Generating traces

The tracker exposes an API designed to collect, analyze and visualize the data. The API defines a set of **game objects** which represent elements of the game on which players can perform one or several types of interactions. Some examples of player's interactions are:

* start or complete (interaction) a level (game object)
* increase or decrease (interaction) the number of coins (game object)
* select or unlock (interaction) a power-up (game object)

A **gameplay** is the flow of interactions that a player performs over these game objects in a sequential order.

The main types of game objects supported are:

* [Completable](https://github.com/e-ucm/csharp-tracker/blob/c1f11ba7f69bd93f525aca4237a397d93afb3193/TrackerAsset/Interfaces/CompletableTracker.cs): for Game, Session, Level, Quest, Stage, Combat, StoryNode, Race or any other generic Completable. Methods: `Initialized`, `Progressed` and `Completed`.
* [Accessible](https://github.com/e-ucm/csharp-tracker/blob/c1f11ba7f69bd93f525aca4237a397d93afb3193/TrackerAsset/Interfaces/AccessibleTracker.cs): for Screen, Area, Zone, Cutscene or any other generic Accessible. Methods: `Accessed` and `Skipped`.
* [Alternative](https://github.com/e-ucm/csharp-tracker/blob/c1f11ba7f69bd93f525aca4237a397d93afb3193/TrackerAsset/Interfaces/AlternativeTracker.cs): for Question, Menu, Dialog, Path, Arena or any other generic Alternative. Methods: `Selected` and `Unlocked`.
* [TrackedGameObject](https://github.com/e-ucm/csharp-tracker/blob/c1f11ba7f69bd93f525aca4237a397d93afb3193/TrackerAsset/Interfaces/GameObjectTracker.cs): for Enemy, NPC, Item or any other generic GameObject. Methods: `Interacted` and `Used`.

## Implementations

The tracker is implemented in the following technologies:

* Java ([GitHub Repo](https://github.com/e-ucm/java-tracker))
* JavaScript ([GitHub Repo](https://github.com/e-ucm/js-tracker))
* C# ([GitHub Repo](https://github.com/e-ucm/csharp-tracker))
* Dot NET ([GitHub Repo](https://github.com/e-ucm/dotnet-tracker))
* Unity - adapted from the C# tracker ([GitHub Repo](https://github.com/e-ucm/unity-tracker))
* Unity - specifically developed in Unity ([GitHub Repo](https://github.com/e-ucm/unity-tracker/tree/0.5.0))
* Libgdx (Java) - outdated ([GitHub Repo](https://github.com/e-ucm/libgdx-tracker))

![architecture-3-style-unified-and-updated pptx 1](https://cloud.githubusercontent.com/assets/19714314/19107313/e37be3e0-8aeb-11e6-8d24-d8c7a711856a.png)
**Figure 1**.: an overview of the different tracker implementations and their connections to RAGE.
