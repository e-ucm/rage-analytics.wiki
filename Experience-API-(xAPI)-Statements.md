The default analysis expects to receive the data as **[Experience API (xAPI)](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-About.md#partone)** traces, so called, statements. xAPI statements represent learning activities and have three main fields:

* **Actor**: who performed the action.
* **Verb**: the action performed.
* **Object**: the target on which the action is performed.

The statements can also have additional fields such as the **result** of the activity (including score, if the activity was successful or not) or the **timestamp**.

For instance, Figure 1 depicts an xAPI statement representing that the example learner (_actor_) has answered (_verb_) the example activity (_object_) with successful result and score 80.

<img src="https://user-images.githubusercontent.com/19714314/37199728-6ae25a9e-237a-11e8-8340-4b696ac09351.png" width="480">

**Figure 1**: Example of Experience API (xAPI) statement.

Specifically for educational or serious games, a **[[Experience API Serious Games (xAPI-SG) Profile | xAPI SG Profile]]** has been developed. The complete profile can be accessed at: [xAPI-SG Profile](http://xapi.e-ucm.es/vocab/seriousgames). Further details about the xAPI-SG Profile can be found in this article: [Applying standards to systematize learning analytics in serious games](http://www.e-ucm.es/drafts/e-UCM_draft_297.pdf).

Some of the most common events that can be traced are summarized on Figure 2, retrieved from the article [Integrating learning analytics  into a game authoring tool](http://www.e-ucm.es/drafts/e-UCM_draft_315.pdf).

<img src="https://user-images.githubusercontent.com/19714314/37199738-6fb8c300-237a-11e8-9159-9f942a60cb0e.png" width="480">

**Figure 2**: summary of some events that can be traced using the trackers, their causes and xAPI fields.