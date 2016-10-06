The collector endpoint is designed so that different tracking-clients can send tracking-data to the [Rage-analytics Back-end](https://github.com/e-ucm/rage-analytics/wiki/Back-end-Overview).

The Collector endpoint exposes two main REST API calls that must be done in the correct order to be able to correctly send data:

1.-  **POST `/api/collector/start/:trackingCode`**: this method must be invoked once every time a new tracking session starts (for instance, a player connects to the game and we must send log data).

_Requirements_:

The `trackingCode` is an unique tracking code identifying the game. [This code](https://github.com/e-ucm/rage-analytics/wiki/Tracking-code) is created in the frontend.

This API call expects an 'Authorization' header with one of the following formats:

    1.- <Authorization, 'a:'> or <Authorization, 'a:playerName'>. The first value will create a new anonymous player while the second will try to find the player with the given 'playerName'. 
    2.- <Authorization, 'Bearer JSON Web Token'> This format is used when the user is already authenticated. The 'JSON Web Token' is the 'token' received when logging in as an identified user in the Authorization & Authentication (A2) service: http://e-ucm.github.io/a2/#api-Login-Login . Note that if the value of the 'Authorization' header is the 'JSON Web Token' received when logging into the Authorization & Authentication system (A2) the 'actor' field of the response will have the player name field value set to the authenticated user.

_Response_:

```
{
    "authToken": "..authToken..",        - Used as 'Authorization' header for '/api/collector/track' requests.
    "objectId": "..id..",                - Used as Object.id in the following xAPI statements.
    "actor": {Object}                    - https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#actor
}
```

2.- **POST `/api/collector/track`**: This API call should be invoked after the first one has returned successfully with
an `authToken`. This API call can be invoked every time new data must be sent to the server and analyzed. The tracking data must be sent inside the body of this API call.

Note that the [rage-analytics back-end](https://github.com/e-ucm/rage-analytics/wiki/Back-end-Overview) expects an array of xAPI Statements as `body` of this API call, following some [xAPI tracking model] (https://github.com/e-ucm/xapi-seriousgames/blob/master/xAPI%20Profile.md).



The full API documentation can be found [here](http://e-ucm.github.io/rage-analytics-backend/#api-Collector).
