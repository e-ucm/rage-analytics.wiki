Once an application is registered with an unique prefix, A2 will serve as proxy for that application. [[Applications | A2 Applications]] can also tell A2 which routes should be forwarded through proxy and which not.

Figure 1 displays the main dependencies of A2 and te steps followed when forwarding client requests through proxy. After a request is made to A2 (step 1), it checks both authentication (step 2) and authorization (step 3) before forwarding the request (step 4) with the authenticated user to server-side assets (step 5) and get their response (step 6).

![architecture-3-style-unified-and-updated pptx 3](https://cloud.githubusercontent.com/assets/19714314/19107317/e7a615e4-8aeb-11e6-9cc8-e8496019f972.png)
**Figure 1**.: A2 dependencies and steps for authentication and authorization. After checking both, A2 uses a proxy request with the authenticated user to connect to server-side assets.
