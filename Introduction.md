# RAGE Analytics environment

The RAGE Analytics Environment collects, analyzes and displays analytics data from games. It uses [A2](https://github.com/e-ucm/a2) for authentication & authorization; this allows other RAGE server-side assets to enjoy single-sign on functionality and share data, and other RAGE clients to contact them conveniently and securely.

Rage-analytics is composed by several modules:

1. [A2](https://github.com/e-ucm/a2) - Authentication & Authorization
2. [rage-analytics-backend](https://github.com/e-ucm/rage-analytics-backend) - Data collection and analysis. Collects data sent by the [tracker](https://github.com/e-ucm/rage-analytics-tracker).
3. [rage-analytics-realtime](https://github.com/e-ucm/rage-analytics-realtime) - Default real-time analysis used by rage-analytics-backend
3. [rage-analytics-frontend](https://github.com/e-ucm/rage-analytics-frontend) - Analysis configuration and dashboards
4. Other projects such as [LostInSpace](https://github.com/e-ucm/lostinspace), [Countrix](https://github.com/e-ucm/countrix), [easy-collections](https://github.com/e-ucm/easy-collections), [dockerized-storm](https://github.com/e-ucm/dockerized-storm), and so on.

![architecture-3-style-unified-and-updated pptx 2](https://cloud.githubusercontent.com/assets/19714314/19107315/e5a8e1ea-8aeb-11e6-9b1d-a2b788e7b5fe.png)
**Figure 1**.: RAGE modules overview.

The A2 project holds the authorization & authentication functionality as well as the users and applications management (registration, login, password recovery, etc.). Applications have to tell the main project A2 what roles and resources need authorization. 

After an application (in our case the [analytics-backend](https://github.com/e-ucm/rage-analytics-backend)) is connected with the main project, all the requests directed to the application (e.g. from different clients) should pass through A2 first, which decides if the request is correctly authenticated and has the proper authorization before forwarding it to the application.

Check out the [[Quickstart]] guide!