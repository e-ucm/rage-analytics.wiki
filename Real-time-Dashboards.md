### Deprecation Warning

_Realtime analytics is currently being revised, to integrate it with the new [Kibana](https://www.elastic.co/products/kibana)-based dashboards_

***

The realtime dashboards are visualizations created as a result of applying a defined [[Realtime analysis model]] to the gameplay state data produced by the [rage-analytics-realtime module](https://github.com/e-ucm/rage-analytics-realtime).

### Class ###

A class can be seen as a set of students playing the game during a period of time. A class can be started and stopped by the teacher that created it.

***
![image](https://cloud.githubusercontent.com/assets/5658058/10539476/1a13d402-7400-11e5-9a0a-de6c70c759dd.png) 

(a closed class)

![image](https://cloud.githubusercontent.com/assets/5658058/10539543/75d92454-7400-11e5-8ed2-0b7d7d7f3a8e.png)

(opening up a class; displays while analytics are being set up)

![image](https://cloud.githubusercontent.com/assets/5658058/10539559/9c9ffd60-7400-11e5-8899-7ead86f350d6.png)

(a class that is currently open)

***

When the teacher starts the class the [rage-analytics-realtime module](https://github.com/e-ucm/rage-analytics-realtime) starts processing the xAPI statements sent from the students in order to create the data needed for the realtime dashboards.

The dashboards display information about the state of a learning class initiated by a teacher. The average score and class progress is displayed in the main tab (`ALL`). The progress is displayed as a percentage and the score is a grade ranging from A (highest score) to F (lowest grade). A small summary about the `Warnings` and `Alerts` of the class can be seen here.

![image](https://cloud.githubusercontent.com/assets/5658058/10538086/5f4aa28a-73f6-11e5-894b-a2528a8a0886.png)

The `PLAYERS` tab shows information (progress, score, warnings and alerts) about each student in particular.

![image](https://cloud.githubusercontent.com/assets/5658058/10538714/bf725f1e-73fa-11e5-9dfc-db51d267886e.png)

By clicking on a student we can see more details about its current gameplay state.

![image](https://cloud.githubusercontent.com/assets/5658058/10538794/4f0655f4-73fb-11e5-8a7d-18a4da364b36.png)