# Beaconing Bundle Combines 3 different Analysis


This is a bundle of three other mayor analysis described below: GLP Analysis, Performance Analysis and Overall Analysis.

The Beaconing Bundle Analysis in combination with the Default Analysis will provide the full functionality of the Rage-Analytics Realtime module

## GLP Analysis

GLP Analysis takes care of the Analytics tree, managing the control of the traces that should be bubbled upwards the tree (from leafs to parents until they reach the root level) and some functionality additional related with completing leafs and progressing the parent nodes accordingly. The GLP Analysis performs the following analysis:

1. Bubble traces upwards to the parent. When a trace is bubbles the fields _originalId_(the ID of the node where the first bubbling process started) and _childId_(the ID previous node that the trace came from) are set.
2. Each time a node is COMPLETED, the parent node (if available) will progress accordingly (proportionally to the total nodes that have been completed divided by the total children count). When all the children of a node are completed, the node progresses to 100% and completes itself as well.
3. Each time a COMPLETED trace with success = true is received on a leaf, the analysis checks whether the score of the trace full fills the "partialThresholds" requirements of the attached node in the tree. If it is fulfilled, then the "contributes" (with "competencies" and "learningObjectives") is added to the given player in the given node in the index "results-nodeId" and the global value is computed in the "results-rootId" as well.


Let's imagine the following Tree (GLP) structure, where the "rootId" is "parent-31_01_2019_19_02_09". The root has a direct child called "middle-31_01_2019_19_02_09" and, finally, middle has two children called "1-31_01_2019_19_02_09" and "2-31_01_2019_19_02_09" respectively. The analytics information is stored in an Elasticsearch index called "analytics-rootId", in this case "analytics-parent-31_01_2019_19_02_09". The format of "partialThresholds" and "contributes" is the following:

```json
    [
      {
        "_index" : "analytics-parent-31_01_2019_19_02_09",
        "_type" : "analytics",
        "_id" : "parent-31_01_2019_19_02_09",
        "_score" : 1.0,
        "_source" : {
          "children" : [
            "middle-31_01_2019_19_02_09"
          ]
        }
      },
      {
        "_index" : "analytics-parent-31_01_2019_19_02_09",
        "_type" : "analytics",
        "_id" : "middle-31_01_2019_19_02_09",
        "_score" : 1.0,
        "_source" : {
          "children" : [
            "1-31_01_2019_19_02_09",
            "2-31_01_2019_19_02_09"
          ],
          "parentId" : "parent-31_01_2019_19_02_09"
        }
      },
      {
        "_index" : "analytics-parent-31_01_2019_19_02_09",
        "_type" : "analytics",
        "_id" : "1-31_01_2019_19_02_09",
        "_score" : 1.0,
        "_source" : {
          "limits" : {
            "partialThresholds" : {
              "score" : 0.3,
              "learningObjectives" : 0.3,
              "competencies" : 0.3
            }
          },
          "contributes" : {
            "learningObjectives" : {
              "child1_lo1" : 0.2
            },
            "competencies" : {
              "child1_comp1" : 0.1,
              "child1_comp2" : 0.1
            }
          },
          "parentId" : "middle-31_01_2019_19_02_09"
        }
      },
      {
        "_index" : "analytics-parent-31_01_2019_19_02_09",
        "_type" : "analytics",
        "_id" : "2-31_01_2019_19_02_09",
        "_score" : 1.0,
        "_source" : {
          "limits" : {
            "partialThresholds" : {
              "score" : 0.5,
              "learningObjectives" : 0.5,
              "competencies" : 0.5
            }
          },
          "contributes" : {
            "learningObjectives" : {
              "child2_lo1" : 0.7
            },
            "competencies" : {
              "child2_comp1" : 0.6
            }
          },
          "parentId" : "middle-31_01_2019_19_02_09"
        }
      }
    ]
```


As we can see from the format, each node knows its parent (parentId) and its children (children array). With this information the GLP Analysis is able to compute all the calculations needed.


## Performance Analysis


For all visualizations it will be used IN GENERAL:
1. Touple: { student: student, score: score, n: n_scores }
2. Document for each year it contains
    1. Base tupla list
    2. 53 week documents containing
        1. Base touple list
    1. 12 documents of the month
3. Base touple list

### How to perform the calculation


1. Each time a Completed trace is received
    1. We examined the timestamp and pulled out:
        1. Year: Content within the timestamp
        2. Month: Content within the timestamp
        3. Week using: 
```java
SimpleDateFormat or other alternative
String input = "20130507"; String format = "yyyyyMMdd"; SimpleDateFormat df = new SimpleDateFormat(format); Date date = df.parse(input); Calendar cal = Calendar.getInstance(); cal.setTime(date); int week = cal.get(Calendar.WEEK_OF_YEAR);
```

2. Using the year:
    1. We get the document of the year
        1. We update that student's average*
    2. We get, using the doc of the year, the doc of the month
        1. We update that student's average*
    3. We get, using the doc of the year, the doc of the week
        1. We update that student's average*


3. How to update the media
The calculation of an average is done with (x1 + x2 + ... + xn) / n. This means that each value contributes to the mean x/n . Ergo we need to save n = number of scores received. If we save the mean (AVG), we can say that AVG' = (AVG*n)/(n+1) + (x)/(n+1)


The result JSON produced by the Performance analysis is stored in an ElasticSearch index names "beaconing-overall-performance" and has the following format:


````json
{"2018": {
		"students":[
			{ "student": "student1", "score": "score1", "n": "n_scores1" },
			{ "student": "student2", "score": "score2", "n": "n_scores2" },
			{ "student": "student3", "score": "score3", "n": "n_scores3" }
		],
		"weeks": {
			"0": { "students":["..."] },
			"2": { "students":["..."] },			
			"52": { "students":["..."] }
		},
		"months": {
			"0": { "students":["..."] },
			"2": { "students":["..."] },			
			"11": { "students":["..."] }
		}
	},
"2019": {"..."}}

```


## Overall Analysis


For all displays it will be used BY STUDENT:
1. List of GLPs assigned to you. This list will be updated each time you receive a Progressed from a GLP and will contain [GLP_ID, progress].
2. List of the completebles that you have completed saving: [Completable, Time]
Apart from that and in general, it will be kept:
1. List of ALL the complete ones and their average time.

### Visualisation 1

1. When a score is received:
    1. If it is less than the minimum: We overwrite
    2.If greater than maximum: Overwrite
2. For the media:
    1. The calculation of an average is done with (x1 + x2 + ... + xn) / n.
    2. This means that each value contributes to the mean x/n
    3. Ergo we need to save n = number of scores received.
    4. If we save the mean (AVG), we can say that  AVG' = (AVG*n)/(n+1) + (x)/(n+1)
3. Save: { min: min, max: max, avg: (avg*n)/(n+1) + (x)/(n+1) }.

### Visualisation 2

1. When a Completable is received:
    1. We save/substitute the time in our list of completeables
2. We asked Elastic for the average time of that complete and we replaced it in the general list of completeables.
3. For each completeable of MY list:
    1. I add it to a value called total_mine
    2. Get the AVG value from the general list and add it to total_avg
    3. I do total++
4. Finally I save: { times: { mine: total_mine/total, avg: total_avg/total } } }

### Visualisation 3

1. When an alternative is received:
    1. If correct: correct++
    2. If incorrect: incorrect++
2. For the list of responses made:
    1. An object is generated with the following information: timestamp, GLPG, Minigame, Question, Answer, Success
3. Save: { correct: correct, incorrect: incorrect, answers: [ {object} ] }

### Visualisation 4

1. When a progressed LPG is received:
    1. We check that it is from the root of the GLP and if so we continue
2. We look in the list of active GLPs if our progress is found, if so we substitute
3. After this we calculate the average of the progress with the values of the list
4. We save: { progress: progress }
