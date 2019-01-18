# Customization of IDP

## IDP Implementation

IDP entry points are implemented in the `cuba_IdpController` and `cuba_IdpServiceController` Spring MVC controllers. You can create your own controllers and define them in the `idp-dispatcher-spring.xml` file of your **web** module with the same names to provide a customized behaviour.

In the standard implementation, the IDP sessions are stored on Middleware and replicated in cluster. This functionality is provided by the `cuba_IdpSessionStore` bean. You can customize the sessions storage by creating a bean with the same name in the **core** module of your project and registering it in the corresponding `spring.xml` file. See details in the [Extending Business Logic](https://doc.cuba-platform.com/manual-7.0/bean_extension.html) section.
