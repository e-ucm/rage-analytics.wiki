Once an application is registered with an unique prefix, [[A2 | A2 Overview]] will serve as proxy for that application. [[Applications | A2 Applications]] can also tell A2 which routes should be forwarded through proxy and which not.

Figure 1 displays the main dependencies of [[A2 | A2 Overview]] and the steps followed when forwarding client requests through proxy. After a request is made to A2 (_step 1: request_), it checks both authentication (_step 2: check authentication_) and authorization (_step 3: check authorization_) before forwarding the request (_step 4: proxy request_) with the authenticated user to server-side assets (_step 5: proxied request with authenticated user_) and get their response (_step 6: proxied response_).

![architecture](https://cloud.githubusercontent.com/assets/19714314/19107317/e7a615e4-8aeb-11e6-9cc8-e8496019f972.png)
**Figure 1**.: A2 dependencies and steps for authentication and authorization. After checking both, A2 uses a proxy request with the authenticated user to connect to server-side assets.
