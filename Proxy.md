Applications are other services that use this module to manage their users authentication and authorization. A perfect example of an application is a REST service that serves different functionalities through different routes (e.g. GET /api/users). For instance, rage-analytics-backend is an application that uses this module. In order to do that has to be registered (hooked up) correctly. Once an application is registered with an unique prefix A2 will serve as proxy for that application. Applications can also tell A2 which routes should be proxied and which not.

The next figure displays the main dependencies of A2 and steps followed when proxying client requests

![image00](https://cloud.githubusercontent.com/assets/5658058/13121374/66a9c22c-d5b2-11e5-9e86-bc28c4476d9e.png)