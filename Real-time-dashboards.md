### Deprecation Warning

_Options related to game analytics dashboards are currently being revised, to improve integration with the new [Kibana](https://www.elastic.co/products/kibana)-based dashboards_.

***

The realtime dashboards are visualizations created as a result of applying a defined [[analysis model|Analytics Setup: Default realtime analysis]] to the gameplay state data produced by the [rage-analytics-realtime module](https://github.com/e-ucm/rage-analytics-realtime).

_These dashboards are only available from the within the rage-analytics-frontend to users with a teacher profile._

### Class ###

A class can be seen as a set of students playing the game during a period of time. A class can be started and stopped by the teacher that created it.


![image](https://cloud.githubusercontent.com/assets/5658058/10539476/1a13d402-7400-11e5-9a0a-de6c70c759dd.png) 

**Figure 1**.: a closed class. Interaction data from clients is still collected, but it is not analyzed.

![image](https://cloud.githubusercontent.com/assets/5658058/10539543/75d92454-7400-11e5-8ed2-0b7d7d7f3a8e.png)

**Figure 2**.: displayed while analytics are being deployed.

![image](https://cloud.githubusercontent.com/assets/5658058/10539559/9c9ffd60-7400-11e5-8899-7ead86f350d6.png)

**Figure 3**.: an active class. Interaction data from clients is collected and analyzed.

***

When the teacher starts the class (Figure 2) the [rage-analytics-realtime module](https://github.com/e-ucm/rage-analytics-realtime) starts processing the xAPI statements sent from the students in order to create the data needed for the realtime dashboards.

The dashboards display information about the state of a learning class initiated by a teacher. The average score and class progress is displayed in the main tab (`ALL`). The progress is displayed as a percentage and the score is a grade ranging from A (highest score) to F (lowest grade). A small summary about the `Warnings` and `Alerts` of the class can be seen here.

![image](https://cloud.githubusercontent.com/assets/5658058/10538086/5f4aa28a-73f6-11e5-894b-a2528a8a0886.png)

**Figure 4**.: The `ALL` tab displays aggregate information for the whole class. 

![image](https://cloud.githubusercontent.com/assets/5658058/10538714/bf725f1e-73fa-11e5-9dfc-db51d267886e.png)

**Figure 5**.: The `PLAYERS` tab shows information (progress, score, warnings and alerts) about each student. In this example, there is only one student.

![image](https://cloud.githubusercontent.com/assets/5658058/10538794/4f0655f4-73fb-11e5-8a7d-18a4da364b36.png)

**Figure 6**.: Clicking on a student row displays details on this student. 

