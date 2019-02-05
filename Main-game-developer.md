<img src="https://cloud.githubusercontent.com/assets/5657407/16461800/9ae669fc-3e2e-11e6-97f4-4e93f2c96dea.jpg" align="right" hspace="10" vspace="3"> 

# RAGE Analytics Wiki for Game Developers

## Game Developers Guidelines

The first step to use RAGE Analytics is to correctly install: [Docker and Docker-Compose](https://github.com/e-ucm/rage-analytics/wiki/Installation-Guide#docker-and-docker-compose-installation) if needed, and [RAGE Analytics](https://github.com/e-ucm/rage-analytics/wiki/Installation-Guide#simple-usage).

To access the front-end, game developers first need to [log in](http://e-ucm.github.io/a2/#api-Login-Login) through a `POST`request to `http://your-ip:3000/api/login` with both the username and password on the request body. The response code will be 200 in case of successfully finding the user, or 401 otherwise. In case of success, the response will contain the username, email and registered roles of the user, as well as a [[token | JSON Web Token]] needed for back-end requests. An example success-response is:

```javascript
HTTP/1.1 200 OK
       {
           "user": {
               "_id": "559a447831b7acec185bf513",
               "username": "root",
               "email": "yourmail@ucm.es",
               "roles" : ["admin"],
               "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIU..."
           }
       }

 ```

After login, you need to register the game in the front-end. This will provide a Tracking code for the game, used to link players with a particular game version. See further information on these steps in the [QuickStart page](https://github.com/e-ucm/rage-analytics/wiki/Quickstart#developer-steps), or [an example on how to set up the tracking code](https://github.com/e-ucm/rage-analytics/wiki/Tracking-code#setting-up-the-tracking-code).

You also want to connect the game model to the actual game through a link, [adding a game link in the front-end](https://github.com/e-ucm/rage-analytics/wiki/Adding-game-links).

To generate traces from your game, you can integrate one of the available [tracker implementations](https://github.com/e-ucm/rage-analytics/wiki/Tracker#implementations). To send the traces to an analysis server, you need to configure the `Host` parameter (usually will be: /api/proxy/gleaner/collector) and the `Tracking code` parameter (obtained from the previous set-up). See further information on the [tracker](https://github.com/e-ucm/rage-analytics/wiki/Tracker).

![](https://cloud.githubusercontent.com/assets/19714314/19107313/e37be3e0-8aeb-11e6-8d24-d8c7a711856a.png)

**Figure 1.**: Game developers can integrate different trackers in their games to send traces to RAGE Analytics.

## Selected table of contents

  * **[[Home]]**
  * **[[System Overview | Rage analytics Overview]]**
    * [[Installation Guide]]
    * [[QuickStart | Quickstart]]
  * **[[Tracker]]**
    * [[Experience API (xAPI) Statements]]
    * [[xAPI SG Profile]]
  * **[[Analytics Front-end | Front end Overview]]**
    * [[Analysis configuration]]
      * [1.Select the analysis](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#select-the-analysis)
      * [2.Select the index](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#select-the-index)
      * [3.Select visualizations](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#select-visualizations)
      * [4.Configure fields](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#configure-fields)
      * [5.Test the configuration](https://github.com/e-ucm/rage-analytics/wiki/Analysis-Configuration#test-the-configuration)
    * [[Tracking code]]
    * [[Adding game links]]
    * [[Set up a class]]
    * [[Groups and Groupings]]
    * [[Offline Activities]]
    * [[Dashboards and visualizations]]
      * [[Default teacher dashboard | Default visualizations teacher]]
      * [[Default developer dashboard | Default visualizations developer]]
      * [[Default class dashboard]]
      * [[Thomas Kilmann visualizations]]
      * [[BEACONING teacher dashboard]]
    * [[OpenLRS Dashboards]]
  * **[[Analytics Back-end | Back end Overview]]**
    * [[Collector | Back end collector]]
    * [[Architecture Overview | Backend architecture overview]]
  * **[[Game Storage Server | Game storage server]]**
  * **[[ Upgrading RAGE Analytics]]**

