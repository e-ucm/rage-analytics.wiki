All statements sent by the tracker are saved in a Learning Record Store ([LRS](https://tincanapi.com/learning-record-store/)). [OpenLRS](https://github.com/e-ucm/OpenLRS) is the implementation used by default.

The OpenLRS dashboards are visualizations created as a result of aplying a simple analysis obove the saved statements in [OpenLRS](https://github.com/e-ucm/OpenLRS).

![openlrsdashboard](https://cloud.githubusercontent.com/assets/5657407/10545179/adab365c-7427-11e5-8e7e-d9029dd63066.png)

**Figure 1**.: OpenLRS dashboards for a sample game.

There are different dashboards available:
* Verb popularity and count.
* The actors with the highest amount of statements used.
* The activity of LRS in the last year and the last week.

Also the developers can obtain all the statements using the [OpenLRS](https://github.com/e-ucm/OpenLRS) API.
In this case issuing a GET request to the path:
* [host]/games/statements 

The [OpenLRS](https://github.com/e-ucm/OpenLRS) allows several filters. You can see more information in the [Statements API](https://github.com/e-ucm/OpenLRS/blob/master/README.md#statement-api)

