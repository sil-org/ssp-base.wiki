# Overview

This repo is intended to provide two types of **simplesamlphp** setups. The first is a saml **hub/bridge/proxy** to be used 
between saml Service Providers (SP's) and saml Identity Providers (IDP's).  The second setup is for an 
**Identity Provider** that makes use of the silauth simplesamlphp module which implements custom business logic and 
password migration from LDAP to DB.

See also [the simplesamlphp documentation](https://simplesamlphp.org/docs/1.14/).

# The Hub
**The Hub** is a simplesamlphp setup that provides a link between SP's and IDP's.  It includes a **discovery page** for users to 
choose which IDP to use for authentication.  The discovery page is a combination of simplesamlphp, the 
**[sildisco](https://github.com/silinternational/simplesamlphp-module-sildisco)** simplesamlphp module 
and the **[ssp-utilities](https://github.com/silinternational/ssp-utilities)** classes.  

The Hub serves as an IDP to multiple SP's, and it serves as an SP to multiple IDP's.



# The Identity Provider
This repo also provides the necessary components for a saml IDP using simplesamlphp.

** TODO: add a page of docs for the IDP **