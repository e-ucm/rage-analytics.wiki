The collector endpoint is designed so that different tracking-clients can send tracking-data to the [[back-end | Back end Overview]].

The Collector endpoint exposes two main REST API calls that must be done in the correct order to be able to correctly send data:

1.-  `POST /api/collector/start/:trackingCode`: this method must be invoked once every time a new tracking session starts (for instance, a player connects to the game and we must send log data).

_**Requirements**_:

The [`trackingCode`](https://github.com/e-ucm/rage-analytics/wiki/Tracking-code) is an unique tracking code identifying the game. This code is created in the [[frontend | Front end Overview]].

This API call expects an 'Authorization' header with the following format if the sesssion should be logged in and identified:
 
*  <Authorization, 'Bearer JSON Web Token'> 
*  No Headers and no body (creates a new anonymous session)
*  No Headers but with a body specifying the `playerId` of an anonymous session from a previosu anonymous session (see below for fmore details):

```json
{
    "anonymous": "<anonymousPlayerIdFromPreviousSession>"
}
```

This format is used when the user is already authenticated. The [[JSON Web Token]] is the token received when  [logging in](http://e-ucm.github.io/a2/#api-Login-Login) as an identified user in the [[Authorization & Authentication (A2) | A2 Overview]] service. Note that if the value of the `Authorization` header is the JSON Web Token received when logging into the [[Authorization & Authentication system (A2) | A2 Overview]] the `actor` field of the response will have the player name field value set to the authenticated user.

_**Response** (check below for further detail)_:

```
{
    "authToken": "..authToken..",        - Used as 'Authorization' header for '/api/collector/track' requests.
    "objectId": "..id..",                - Used as Object.id in the following xAPI statements.
    "actor": {Object}                    - https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#actor
}
```

2.- `POST /api/collector/track`: This API call should be invoked after the first one has returned successfully with
an `authToken`. This API call can be invoked every time new data must be sent to the server and analyzed. The tracking data must be sent inside the body of this API call.

Note that the [[RAGE analytics back-end | Back end Overview]] expects an array of [[xAPI Statements | Experience API (xAPI) Statements]] as `body` of this API call, following some [xAPI tracking model](https://github.com/e-ucm/xapi-seriousgames/blob/master/xAPI%20Profile.md).

## Collector workflow as a logged in user or an anonymous user 

As a Tracking client that wants send data to the Collector endpoint it must follow the following process:

1.  Send one `POST` to `<base_path>/collector/start/:trackingCode`
2.  Send many `POST` to `<base_path>/collector/track`

Depending on the information sent to the start method (1. `POST` to `<base_path>/collector/start/:trackingCode`)
the responses might vary. The following use cases are possible:

### Case 1 - Sending data as a Logged In user. This means that we have logged in against the A2 module and received a correct JSON Web Token

1.1 - We start a new session as an identified user because we have a correct [[JSON Web Token]] for the first time (session count is 1)

![11](https://cloud.githubusercontent.com/assets/5658058/24261966/f090914c-0ff8-11e7-9331-c9178bb1844a.png)

1.2 - We start a new session as the same identified user as before because we have a correct [[JSON Web Token]] for the second time (session count is 2)

![12](https://cloud.githubusercontent.com/assets/5658058/24262236/c9de0ea2-0ff9-11e7-89f3-66d1f5b2391b.png)

1.3 - We provide a non [[JSON Web Token]] compliant format for the Authorization header, an error is received (400)

![13](https://cloud.githubusercontent.com/assets/5658058/24262009/0b6986b8-0ff9-11e7-8e89-2a239725764b.png)

### Case 2 - Collecting data as an anonymous user (without logging in against the  [[A2 | A2 Overview]] module)

2.1 - Just start a session without providing any Authorization header or any body in the request (session count is 1)

![21](https://cloud.githubusercontent.com/assets/5658058/24262243/cde2db90-0ff9-11e7-9e89-c26028061709.png)

2.2 - Start a new session as an anonymous user but this time don't provide an Authorization header but provide a request body `{ "anonymous" : "<previously_obtained_playerId" }` the session count increases (session count is 2)

![22](https://cloud.githubusercontent.com/assets/5658058/24262248/d14c3c90-0ff9-11e7-9ced-6db50caf4e03.png)

2.3 - We provide a not found `anonymous` field in the body of the request receiving an error (404)

![23](https://cloud.githubusercontent.com/assets/5658058/24262072/375d2c20-0ff9-11e7-9b47-49d8543c100d.png)


The full API documentation can be found [here](http://e-ucm.github.io/rage-analytics-backend/#api-Collector).
