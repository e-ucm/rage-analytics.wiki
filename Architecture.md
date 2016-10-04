Because it is intended as a server-side proxy with support for multiple authentication schemes, A2 is implemented as a node.js app, leveraging the passport and http-proxy node.js modules. Both of them are well-maintained modules with extensive user bases and documentation.

A2’s main flows are illustrated in Figure 1: users can register, login, and access server-side assets via proxied requests. Server-side assets can register themselves and describe (via roles) what API endpoints they wish to make available to which clients. Finally, clients can make requests to server-side assets through A2, which once authenticated and authorized, are proxied to the corresponding server-side asset for fulfillment.

This figure displays the main types of requests handled by A2. From top to bottom: user registration, user login, server-side application registration, and client request auth & forwarding.

![image01](https://cloud.githubusercontent.com/assets/5658058/13121389/7174889a-d5b2-11e5-9065-fe9903bbdd50.png)

**Figure 1**.: requests handled by A2.