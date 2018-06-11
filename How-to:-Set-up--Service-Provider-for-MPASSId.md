# How to: Set up  Service Provider for MPASSId 

To set up Service Provider for MPASSid you will need a SAML2 compatible client software such as Shibboleth SP which we will demonstrate in this article. MPASSid will also support OIDC (OpenID Connect) later this year, but that is a topic for another wiki page. This HOW-TO will work for Debian or Ubuntu based installations so let's get started.   

## Installation 

You will need a virtual server running Debian - or Ubuntu Linux variant. You can run installation in a local vm, but if you want to test integration to proxy you will need  