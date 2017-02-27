# Contents

* **[Introduction](#introduction)**
* **[Login plugins examples](#login-plugins-examples)**
	* [Default login](#default-login)
	* [SAML](#saml)
	* [LTI](#lti)
* **[Plugin development](#plugin-development)**

## Introduction

Login plugins are a mechanism that allows third parties to define their own login (authentication and authorization) method.


Login plugins mechanism has been designed so that the authentication and authorization methods can be extended by stakeholders. For instance, an organization might already have a user database and is interested in logging in (authenticating and authorizing) its users in RAGE Analytics system. This can be done implementing a standard communication mechanism between the organization and RAGE Analytics (e.g. a Single Sign On mechanism much as SAML or Oauth2). Finally, a login plugin must be implemented inside RAGE Analytics, to inform the system about this new method of communication for the authentication and authorization of the users.

## Login plugins examples

There are several login plugin examples implemented as a user guide about how to develop a login plugin.

### Default login

The local (default) login mode is always available. The local mode authenticates the user against our own database (MongoDB). If no further authentication and authorization extensibility is required, local mode is designed to suit all the functionalities of the RAGE Analytics system.

### SAML


The [SAML plugin](https://github.com/e-ucm/rage-analytics/wiki/SAML) implements the  SAML Standard as a use case example. The [Security Assertion Markup Language (SAML) Standard](https://www.oasis-open.org/standards#samlv2.0) is an open standard, based on XML, that allows to exchange authentication and authorization data.

Complete implementation of the SAML plugin can be found [here](https://github.com/e-ucm/a2/blob/master/loginPlugins/_saml.js).


### LTI

The [LTI plugin](https://github.com/e-ucm/rage-analytics/wiki/LTI) implements the LTI Standard as a use case example. The [Learning Tools Interoperability (LTI) Standard](https://www.imsglobal.org/activity/learning-tools-interoperability) aims to facilitate the integration of learning applications with different platforms such as learning management systems. It has been tested against the Learning Management System (LMS) Moodle, version 3.2.

Complete implementation of the LTI plugin can be found [here](https://github.com/e-ucm/a2/blob/master/loginPlugins/_lti.js).


## Plugin development

In order to develop your own login plugin there are some guidelines that must be followed:
* A [loginPlugins folder](https://github.com/e-ucm/a2/blob/master/loginPlugins/) has been defined inside the A2 module. This folder contains the definition of each login plugin that must be defined as a single JavaScript file (.js). Login plugins are loaded upon start up. This folder can also contain deactivated (ignored) login plugins. To deactivate a login plugin simply start the file name with the reserved character '_'. E.g. 'saml.js' is successfully loaded upon start up but '_saml.js' is ignored.
* A login plugin JavaScript file follows the [Nodejs module exports](https://nodejs.org/api/modules.html#modules_module_exports) flow. The module must export a function that receives the 'app' as its first argument (the name of the function does not matter). The 'app' object has access to useful functions such as [`app.passport`](https://github.com/jaredhanson/passport), useful for defining new login strategies and `app.config` with the project configuration file (config.js), useful to access configuration constants.
* The returned object of the exported function must have the following format:

        {
            router: <the express router object with the defined routes>,
            name: 'a_plugin_human_readable_name',
            pluginId: 'a_unique_plugin_id'
        }
* The `require` modules that can be included in this file must be available at [package.json](https://github.com/e-ucm/a2/blob/master/package.json) file of this project, e.g.

        "dependencies": {
            "acl": "0.4.9",
            "async": "^1.3.x",
            "bcrypt": "^0.8.x"...
        },
        "devDependencies": {
            "apidoc": "*",
            "assert": "*",
            "confidence": "*"...
        }

Examples of implemented plugins can be found inside the [login plugins folder](https://github.com/e-ucm/a2/blob/master/loginPlugins/).
