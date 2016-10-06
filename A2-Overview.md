The **A2** module controls the Authentication and Authorization.

Authentication and authorization are important concerns for multiple RAGE assets. Having a single server (this asset, A2) that can perform authentication and authorization on behalf of all other assets provides single-sign-on capabilities to those assets, and drastically reduces duplicated effort. A2 proxies all authenticated, authorized requests to the corresponding server-side assets. Server-side assets can programmatically (via API) register themselves and configure what they consider to be authorized via customizable roles.

For clients of server-side assets that are proxied behind A2, single-sign-on is completely transparent. Additionally, since A2 effectively becomes a single point of contact, client configuration is drastically simplified: only A2’s location login and credentials need to be stored, instead of each individual server-side asset’s location and login credentials.

***

For more information, you can check out the following sub-sections:

    * The [[A2 Admin view]] is the administration view that allows to manage user, roles and applications.
    * [[Applications]] are different services used by this module to manage their users authentication and authorization.
    * Different [[roles | Roles]] are assigned to users to control the information they can access.
    * The [[architecture]]of A2.
    * The [[proxy]] component of A2.
    * [[JSON Web Token]]is used to handle requests.
