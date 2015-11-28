![SeAT](http://i.imgur.com/aPPOxSK.png)
## introduction
SeAT has a RESTful API. Endpoints are protected by a access token that is limited by IP address. For every IP address that wants to make API requests to SeAT, a unique token is required.  
API Tokens have no concept of ACL's. The API should primarily be used for integration with other systems.