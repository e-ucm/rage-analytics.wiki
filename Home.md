Welcome to the rage-analytics wiki!

Rage-analytics describes an architecture designed to allow applications to easily manage the authorization and authentication process for their users. The design aims to solve the user management problem between different applications, centralizing in a single point the signup process. 

Rage-analytics is composed by several modules:

1. [A2](https://github.com/e-ucm/a2) - Authentication & Authorization
2. [rage-analytics-backend](https://github.com/e-ucm/rage-analytics-backend)
3. [rage-analytics-realtime](https://github.com/e-ucm/rage-analytics-realtime)
3. [rage-analytics-frontend](https://github.com/e-ucm/rage-analytics-frontend)
4. [rage-analytics-tracker](https://github.com/e-ucm/rage-analytics-tracker)
5. Other projects such as [LostInSpace](https://github.com/e-ucm/lostinspace), [easy-collections](https://github.com/e-ucm/easy-collections), [dockerized-storm](https://github.com/e-ucm/dockerized-storm), etc.

![image](https://cloud.githubusercontent.com/assets/5658058/10453220/cf1e8db8-71aa-11e5-9907-4e9d1440c3d8.png)

The ([A2](https://github.com/e-ucm/a2)) project holds the authorization & authentication functionality as well as the users and applications management (registration, login, password recovery, etc.). Applications have to tell the main project ([A2](https://github.com/e-ucm/a2)) what roles and resources need authorization. 

After, an application (in our case the [analytics-backend](https://github.com/e-ucm/rage-analytics-backend)) is connected with the main project, all the requests directed to the application (e.g. from different clients) should pass through the ([A2](https://github.com/e-ucm/a2)) first, who decides if the request is correctly authenticated and has the proper authorization before forwarding it to the application.

Check out the [[Quickstart]] guide!.

