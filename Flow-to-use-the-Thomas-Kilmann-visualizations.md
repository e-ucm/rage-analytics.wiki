# Contents

* [Visualizations we want to see](#visualization-we-want-to-see)
* [Analysis performed to obtain the visualizations](#analysis-performed-to-obtain-the-visualizations)
* [xAPI traces required for the analysis](#xAPI-traces-required-for-the-analysis)
* [Tracker calls](#tracker-calls)

##  Visualizations we want to see

The complete description of the Thomas Kilmann visualizations can be seen on the [[Thomas Kilmann wiki page | Thomas Kilmann visualizations]]. As a recap, the visualizations are the following:

<img src="https://user-images.githubusercontent.com/19714314/40913243-7f765a8e-67e3-11e8-9e05-df9a6b1824b8.png" width="600">
<img src="https://user-images.githubusercontent.com/19714314/40913244-7f9c5ffe-67e3-11e8-90e4-4c406a29a073.png" width="200">
<img src="https://user-images.githubusercontent.com/19714314/40913245-7fbb1822-67e3-11e8-9e53-6d1aeec76f09.png" width="270">
<img src="https://user-images.githubusercontent.com/19714314/40913246-7fdb182a-67e3-11e8-916b-2c1e55719eac.png" width="270">
<img src="https://user-images.githubusercontent.com/19714314/40913247-7ffb5176-67e3-11e8-896d-5d2c25a3ccce.png" width="270">

1. Thomas-Kilmann classifications over time
1. Games shipped, awards won and office morale
1. Overall classification for the player
1. Distribution of answers according to the 5 TKI categories
1. Ratio of responses for each bias

The following sections summarize the process to obtain these visualizations from the end backwards, that is, from the visualizations we want to achieved, we go back to the analysis that need to be performed to obtain those visualizations, then to the Experience API (xAPI) traces that are required for those analysis and finally, the calls that developers need to make to the tracker and the specific parameters required in those calls to successfully obtain those xAPI traces.

## Analysis performed to obtain the visualizations

1. **Thomas-Kilmann classifications over time**:
1. **Games shipped, awards won and office morale**:
1. **Overall classification for the player**:
1. **Distribution of answers according to the 5 TKI categories**:
1. **Ratio of responses for each bias**:

## xAPI traces required for the analysis

The previous analysis required some statements in xAPI, detailed below. 
All traces sent by a player will have two fields: `actor` with a subfield `name` containing the player unique id; and another field `timestamp` containing the date of the trace in a date format.  
The value **tkClassification** is one of the following: _avoiding_, _competing_, _accomodating_, _compromising_ or _collaborating_.

1. **Thomas-Kilmann classifications over time**:
   * `verb`: selected
   * `object`: name of the alternative
   * `result`:
     * `extensions`:
       * `thomasKilmann`: tkClassification
1. **Games shipped, awards won and office morale**:
1. **Overall classification for the player**:
   * `verb`: selected
   * `object`: name of the alternative
   * `result`:
     * `extensions`:
       * `thomasKilmann`: tkClassification
1. **Distribution of answers according to the 5 TKI categories**:
   * `verb`: selected
   * `object`: name of the alternative
   * `result`:
     * `extensions`:
       * `thomasKilmann`: tkClassification
1. **Ratio of responses for each bias**:

## Tracker calls

To track the previous xAPI statements, the adequate calls need to be made to the tracker. For instance, for the [tracker implementation in Unity](https://github.com/e-ucm/unity-tracker/), the following tracker calls are required:

1. **Thomas-Kilmann classifications over time**:
1. **Games shipped, awards won and office morale**:
1. **Overall classification for the player**:
1. **Distribution of answers according to the 5 TKI categories**:
1. **Ratio of responses for each bias**: