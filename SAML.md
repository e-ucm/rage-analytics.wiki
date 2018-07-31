# Contents

* **[Introduction](#introduction)**
* **[Plugin configuration](#plugin-configuration)**
* **[User guide](#user-guide)**

## Introduction

The SAML login plugin follows the [SAML](https://www.oasis-open.org/standards#samlv2.0) standard, a Single Sign On authentication open-standard.


The underlying communication is implemented using [passport-saml](https://github.com/bergie/passport-saml) module. 

## Plugin configuration

For a correct plugin operation some parameters must be defined as static environment variables if the plugin is activated.


* _SAML_PATH_, default value `api/login/saml/callback` defined the return callback URL after the login has been successfully done on the Identity Provider side.
* _SAML_ENTRY_POINT_, the Identity Provider's entry point to start the SAML process.
* _SAML_ISSUER_, the SAML issuer defined within the Identity Provider configuration for the correct flow.


## User Guide

This plugin is very easy to use. Once it has been activated a new button will be available in the `/login` user interface of the [frontend](https://github.com/e-ucm/rage-analytics/wiki/Front-end-Overview) module.

<img src="https://cloud.githubusercontent.com/assets/5658058/21310501/ef834f84-c5e2-11e6-8809-6ebacd2044d2.png" width="300">

**Figure 1**.: RAGE Analytics Frontend interface with sign-in with SAML option available.

By clicking on `Sign In with SAML` the user will be taken to the Identity Provider's login user interface. When the login has been successfully completed the user will be redirected to the RAGE Analytics front-end's `home` page.

Complete implementation of the SAML plugin can be found [here](https://github.com/e-ucm/a2/blob/master/loginPlugins/_saml.js).
