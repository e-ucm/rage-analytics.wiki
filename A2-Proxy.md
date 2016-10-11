Once an application is registered with an unique prefix, A2 will serve as proxy for that application. [[Applications | A2 Applications]] can also tell A2 which routes should be forwarded through proxy and which not.

The next figure displays the main dependencies of A2 and steps followed when forwarding client requests through proxy. After a request is made to A2, it checks both authentication and authorization before forwarding the request with the authenticated user to server-side assets.

![architecture-3-style-unified-and-updated pptx 3](https://cloud.githubusercontent.com/assets/19714314/19107317/e7a615e4-8aeb-11e6-9cc8-e8496019f972.png)
**Figure 1**.: A2 dependencies and steps for authentication and authorization. After checking both, A2 uses a proxy request with the authenticated user to connect to server-side assets.
