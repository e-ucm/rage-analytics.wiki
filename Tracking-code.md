The tracking code is provided when the developer registers a new game (via the **frontend**) and is used to link a player with a given game version. We use the tracking code to know which data is stored in what collection. 

![12](https://cloud.githubusercontent.com/assets/5657407/10457712/b7fc4662-71c7-11e5-8f9c-de91b5189f0c.png)

To be able to correctly send data to the collector endpoint you must follow these steps:

1. Issue a `POST localhost:3000/api/proxy/gleaner/collector/start/:trackingCode` with the provided tracking code. Receive in the response the authorization token (`authToken`) needed to identify the following requests.
2. Issue as many `POST localhost:3000/api/proxy/gleaner/collector/track` with an authorization header (`<Authorization:authToken>`) and your tracking data inside the body of the request following the [xAPI statement JSON format] (https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#statement).


***


### Setting up the tracking code ###

The [rage-analytics-tracker](https://github.com/e-ucm/rage-analytics-tracker) automatically [issues a request](https://github.com/e-ucm/rage-analytics-tracker/blob/master/core/gleaner-tracker/src/main/java/es/eucm/gleaner/tracker/Tracker.java#L170) to the `collectorHost/start/:trackingCode` in order to receive an `authorization token` used to identify the client.

In the game [LostInSpace](https://github.com/e-ucm/lostinspace) the `collectorHost` and the `trackingCode` are automatically parsed from this [file](https://github.com/e-ucm/lostinspace/blob/master/assets/track.txt) with the format `collectorHost;trackingCode`. This means that in order to set up the tracking code all you need to do is edit this file with the value of the `collectorHost` provided when registering the server-side application [rage-analytics-backend](https://github.com/e-ucm/rage-analytics-backend) and the `trackingCode` provided when creating a new game.

![image](https://cloud.githubusercontent.com/assets/5658058/10462334/76d8a092-71de-11e5-8b57-5f011d0d578e.png)


***


Note that the `trackingCode` is obtained by issuing a `GET` [API call](http://e-ucm.github.io/rage-analytics-backend/#api-Games-GetVersions) to `/api/games/:gameId/versions/:versionId` which returns the following response:

```
{
    "_id": "559a447831b76cec185bf513",
    "gameId": "559a447831b7acec185bf513",
    "trackingCode": "575acfd9557ab538177a958awbg5le01tzh93sor"
}
```