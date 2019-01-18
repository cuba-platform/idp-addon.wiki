# IDP Application Properties

This page contains a description of all available application properties to configure **idp-addon**.

### Table of contents

* [IdpConfig](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#idpconfig)
  * [cuba.idp.cookieHttpOnly](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpcookiehttponly)
  * [cuba.idp.cookieMaxAgeSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpcookiemaxagesec)
  * [cuba.idp.serviceProviderLogoutUrls](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderlogouturls)
  * [cuba.idp.serviceProviderUrls](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderurls)
  * [cuba.idp.serviceProviderUrlMasks](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpserviceproviderurlmasks)
  * [cuba.idp.sessionExpirationTimeoutSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpsessionexpirationtimeoutsec)
  * [cuba.idp.sessionExpirationCheckIntervalMs](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpsessionexpirationcheckintervalms)
  * [cuba.idp.standardAuthenticationUsers](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpstandardauthenticationusers)
  * [cuba.idp.ticketExpirationTimeoutSec](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidpticketexpirationtimeoutsec)
  * [cuba.idp.trustedServicePassword](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubaidptrustedservicepassword)
* [WebIdpConfig](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#webidpconfig)
  * [cuba.web.idp.enabled](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidpenabled)
  * [cuba.web.idp.baseUrl](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidpbaseurl)
  * [cuba.web.idp.trustedServicePassword](https://github.com/cuba-platform/idp-addon/wiki/IDP-Application-Properties#cubawebidptrustedservicepassword)

## IdpConfig

### cuba.idp.cookieHttpOnly

For a SSO Identity Provider, disables access to the IDP HTTP cookie from JavaScript.

Default value: `true` (no access from JS)

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.cookieMaxAgeSec

For a SSO Identity Provider, sets a life time for the IDP HTTP cookie in seconds.

Default value: `31536000` (~1 year)

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.serviceProviderLogoutUrls

For a SSO Identity Provider, sets a list of URLs that are used to notify service providers about user logout or session expiration. The values must be separated with commas.

For example:

> `cuba.idp.serviceProviderLogoutUrls = http://foo:8081/app/dispatch/idpc/logout,http://bar:8082/app/dispatch/idpc/logout`

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.serviceProviderUrls

For a SSO Identity Provider, sets a list of service provider URLs. The values must be separated with commas. Trailing '/' in URLs is required.

For example:

> `cuba.idp.serviceProviderUrls = http://foo:8081/app/,http://bar:8082/app/`

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.serviceProviderUrlMasks

For a SSO Identity Provider, sets a comma-separated list of Java Regex masks for permitted service URLs. This property enables to handle external links correctly if user is not signed in.

Choose the masks carefully to avoid redirecting to untrusted URLs, so trailing '/' in URLs is required.

For example:

> `cuba.idp.serviceProviderUrlMasks = http://your-foo.com/.*,http://your-bar.com/.*`

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.sessionExpirationTimeoutSec

For a SSO Identity Provider, sets a timeout of IDP session inactivity in seconds.

Default value: `18000` (5 hours)

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.sessionExpirationCheckIntervalMs

For a SSO Identity Provider, sets an interval of checking IDP session inactivity in milliseconds.

Default value: `30000` (30 sec)

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.standardAuthenticationUsers

A comma-separated list of users that are not allowed to use [external authentication](https://doc.cuba-platform.com/manual-7.0/app_properties_reference.html#cuba.web.externalAuthentication) (using SSO Identity Provider) and should log in to the system using standard authentication only, see also [cuba.web.standardAuthenticationUsers](https://doc.cuba-platform.com/manual-7.0/app_properties_reference.html#cuba.web.standardAuthenticationUsers).

An empty list means that everyone is allowed to login using external authentication.

For example:

> `cuba.web.standardAuthenticationUsers = admin`

Default value: `<empty list>`

Interface: `IdpAuthConfig`

Used in the Web Client block.

### cuba.idp.ticketExpirationTimeoutSec

For a SSO Identity Provider, sets a timeout of SSO ticket in seconds.

Default value: `180` (3 min)

Interface: `IdpConfig`

Used in the Web Client block.

### cuba.idp.trustedServicePassword

For a SSO Identity Provider, sets a password which is used in server-to-server communication between SP and IDP.

Interface: `IdpConfig`

Used in the Web Client block.

## WebIdpConfig

### cuba.web.idp.enabled

For a SSO Service Provider, enables/disables Identity Provider login mechanism.

For example:

> `cuba.web.idp.enabled = true`

Interface: `WebIdpConfig`

Used in the Web Client block.

### cuba.web.idp.baseUrl

For a SSO Service Provider, sets the URL of an Identity Provider. Standard CUBA IDP uses the idp/ path (the trailing / is required).

For example:

> `cuba.web.idp.baseUrl = http://main:8080/app/idp/`

Interface: `WebIdpConfig`

Used in the Web Client block.

### cuba.web.idp.trustedServicePassword

For a SSO Service Provider, sets a password which is used in server-to-server communication between SP and IDP. Must be equal to cuba.idp.trustedServicePassword.

Interface: `WebIdpConfig`

Used in the Web Client block.