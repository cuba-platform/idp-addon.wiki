# Single-Sign-On for CUBA Applications

Single-sign-on (SSO) for CUBA applications allows a user to log in to the multiple running applications by entering a single login name and password once in a browser session.

When using SSO, there are two types of applications:

- **Identity Provider (IDP)** is an application that provides user authentication. It contains a login form for entering user credentials and checks the credentials against the list of registered users. Only one Identity Provider is allowed in an SSO environment.

- **Service Provider (SP)** is a regular application that redirects to IDP for user authentication. SP should contain the same list of users as IDP (passwords do not matter though). SP provides authorization using CUBA security roles and access groups. There may be any number of Service Providers in an SSO environment.

An application can be an Identity Provider and a Service Provider at the same time, so you don’t have to setup a dedicated IDP.

> CUBA SSO uses custom HTTP-based protocol and currently does not provide integration with systems using standard authentication protocols like SAML or OIDC.

In SSO environment, when a user enters a Service Provider URL, the SP redirects to the IDP page for entering login name and password. After successful authentication, IDP redirects back to the SP application and the user transparently logs in to SP.

### Identity Provider SSO setup

1. Add **idp-addon** as an application component into a project with the following coordinates:

    `com.haulmont.addon.idp:idp-global:0.2.0`

2. Configure addon with application properties:

    - [cuba.idp.serviceProviderUrls](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderurls) - a comma-separated list of service provider URLs (trailing / are required). For example:

        `cuba.idp.serviceProviderUrls = http://fish:8081/app/,http://chips:8082/app/`

    - [cuba.idp.serviceProviderUrlMasks](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderurlmasks) - a comma-separated list of Java Regex masks for permitted service URLs (trailing / are required). For example:

        `cuba.idp.serviceProviderUrlMasks = http://your-fish.com/.*,http://your-chips.com/.*`

    - [cuba.idp.serviceProviderLogoutUrls](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderlogouturls) - a comma-separated list of URLs that are used to notify service providers about user logout or session expiration. Standard CUBA applications accept logout requests on the `/dispatch/idpc/logout` path. For example:

        `cuba.idp.serviceProviderLogoutUrls = http://fish:8081/app/dispatch/idpc/logout,http://chips:8082/app/dispatch/idpc/logout`

    - [cuba.idp.trustedServicePassword](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidptrustedservicepassword) - a password which is used in server-to-server communication between SP and IDP.

There is also a number of optional properties:

- [cuba.idp.sessionExpirationTimeoutSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpsessionexpirationtimeoutsec)
- [cuba.idp.ticketExpirationTimeoutSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpticketexpirationtimeoutsec)
- [cuba.idp.sessionExpirationCheckIntervalMs](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpsessionexpirationcheckintervalms)
- [cuba.idp.cookieMaxAgeSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpcookiemaxagesec)
- [cuba.idp.cookieHttpOnly](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpcookiehttponly)

### Service Provider SSO setup

1. Add **idp-addon** as an application component into a project with the following coordinates:

    `com.haulmont.addon.idp:idp-global:0.2.0`

2. Configure addon with application properties:

    - [cuba.webAppUrl](https://doc.cuba-platform.com/manual-7.0/app_properties_reference.html#cuba.webAppUrl) - an URL of the application (with the required trailing /). This URL should also be among the URLs defined in the `cuba.idp.serviceProviderUrls` property of IDP. For example:

        `cuba.webAppUrl = http://fish:8081/app/`

    - [cuba.web.idp.enabled](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidpenabled) should be set to true to indicate that the application uses IDP authentication.

    - [cuba.web.idp.baseUrl](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidpbaseurl) - on this URL the IDP accepts authentication requests. Standard CUBA IDP uses the idp/ path (the trailing / is required). For example:

        `cuba.web.idp.baseUrl = http://main:8080/app/idp/`

    - [cuba.web.idp.trustedServicePassword](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidptrustedservicepassword) - the same as defined for IDP in its `cuba.idp.trustedServicePassword` property.