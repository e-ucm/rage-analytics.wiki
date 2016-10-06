## The Default Visualizations

Some default visualizations are registered when the system starts. The default visualizations use the default index (also registered when the system starts) to query data from Elasticsearch and display the data in a predefined format. The default visualizations can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/lib/kibana/defaultVisualizations.js).


Examples of some of the default visualizations:

![total_session_players](https://cloud.githubusercontent.com/assets/5658058/16264796/d16ae29a-387b-11e6-861e-5ebb8218ada0.png)

**Figure 1**.: visualization of total session players registered

![total_session_traces_count](https://cloud.githubusercontent.com/assets/5658058/16264795/d1661152-387b-11e6-97da-5cd55c064d43.png)

**Figure 2**.: visualization of total number of session traces registered

![different_alternatives_preferred](https://cloud.githubusercontent.com/assets/5658058/16264794/d15697ae-387b-11e6-93dc-1bc08fec424d.png)

**Figure 3**.: visualization of total number of distinct choices in all multiple-choice questions

![average_score_per_player](https://cloud.githubusercontent.com/assets/5658058/16264793/d1429a9c-387b-11e6-8087-babd28e8909e.png)

**Figure 4**.: bar chart showing the average score obtained for each player

![activity_session](https://cloud.githubusercontent.com/assets/5658058/16264502/52d8fd6e-387a-11e6-9a1b-c2eae32220a9.png)

**Figure 5**.: line chart showing the total amount of traces received over time for all sessions.

![alternatives_count_session](https://cloud.githubusercontent.com/assets/5658058/16236607/5035ee06-37d9-11e6-88d3-bbba76c0880f.png)

**Figure 6**.: bar chart showing the total number of distint choices in multiple-choice questions selected per player

![alternatives_responses_session](https://cloud.githubusercontent.com/assets/5658058/16236609/5036e216-37d9-11e6-8ca7-c6a91c67f321.png)

**Figure 7**.: bar chart showing, for each question, the total number of times each alternative was selected.

![players_activity_over_time_session](https://cloud.githubusercontent.com/assets/5658058/16236608/503684ce-37d9-11e6-80b0-819a0c970fec.png)

**Figure 8**.: visualization of different players activity over a period of time of several days

![xapi_verbs_session](https://cloud.githubusercontent.com/assets/5658058/16236612/50506718-37d9-11e6-9c6b-9d70e272ccb9.png)

**Figure 9**.: bar chart showing the total number of times each xAPI verb has been used in the registered traces

![activity_count_per_player_session](https://cloud.githubusercontent.com/assets/5658058/16236618/506ec51e-37d9-11e6-8feb-3506877808b2.png)

**Figure 10**.: bar chart showing the total number of times each xAPI verb has been used for each player
