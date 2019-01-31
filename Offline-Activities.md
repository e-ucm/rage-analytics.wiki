# Offline Activities

Offline Activities form a new set of educational activities designed to be conducted and tracked offline. The data of the offline activity is uploaded to the Analytics Server by the teacher through the Analytics Frontend. 

The uploaded data is packed in a single file that collects the data in CSV format (comma separated values) of all the interactions of all the students that occurred during the offline activity. 

The content of the data file is a simplified version of the xAPI-SG tracking model, containing only Alternative and Completable events. GameObject and Accessible events are not supported in offline activities because we want to give support only to the core events of the xAPI serious games model in order to simplify the creation of the data file (see Figure 1).


![Figure 1. Diagram of the flow of uploading activities](https://user-images.githubusercontent.com/5658058/52058344-85e8da80-2567-11e9-91a7-7c112ca6a7f1.png)

Figure 1. The lifecycle of the Offline Analytics from the data file uploaded to the server to the teacher dashboard.



The data file is formatted as a csv file with interactions about Alternative and Completable events. The first column is the username of the user that performed the interaction. The following columns are the same columns in the same order provided by the Tracker when saving data locally in CSV format, typically starting by the timestamp, event (xAPI-SG verb), target (xAPI-SG object) and additional identifiers and extensions (see Figure 2).


```
BBBB,1523611957500,progressed,serious-game,mygame,progress,0.5
AAAA,1523611957623,selected,alternative,C,success,true,response,soycorrecta,target,madrid
BBBB,1523611957655,selected,alternative,B,success,true,response,soycorrecta,target,lisboa
AAAA,1523611057623,selected,alternative,A,success,true,response,soycorrecta
BBBB,1523611057655,selected,alternative,B,success,false,response,soyfalsa
AAAA,1523611057499,progressed,serious-game,mygame,progress,0.5
BBBB,1523611057500,progressed,serious-game,mygame,progress,0.2
AAAA,1523611057499,completed,level,A
BBBB,1523611057500,completed,level,A
AAAA,1523611957499,completed,level,B,score,1
BBBB,1523611957500,completed,level,B,score,0.5
AAAA,1523611957500,completed,game,pokego,time,36536
AAAA,1523611957623,selected,question,capitalespana,success,true,response,madrid,target,capitalespana
BBBB,1523611957623,selected,question,capitalespana,success,false,response,lisboca,target,capitalespana
BBBB,1523618957623,selected,question,capitalportugal,success,true,response,lisboa,target,capitalportugal

```

Figure 2. Data file in CSV format.



The available visualizations that will display information regarding Offline Activities in the teacher dashboard are the available visualizations for the Alternative and Completable events: _Alternative Selected Correct Incorrect Per Question Id, Completable Completed Times, Total Session Players, Videos Seen Skipped, Completables Average Progress Over Time, Games Started Completed, Max Completable Scores Per Player, All Game Progress Per Player (Max Progress), Alternative Selected Question Counter Per Target Ids, Alternative Selected Correct Incorrect, and the Time Picker_ to select the time window segmentation of the dashboard. The teacher will be able to see what trace-files has been uploaded


![Figure 3. Table displaying the uploaded CSV files](https://user-images.githubusercontent.com/5658058/52058342-85504400-2567-11e9-8f67-0075419a7a2e.png)

Figure 3. UI displaying the file selector to upload a file and the previously uploaded CSV trace files.
