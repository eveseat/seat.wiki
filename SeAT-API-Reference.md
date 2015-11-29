![SeAT](http://i.imgur.com/aPPOxSK.png)
## introduction
SeAT has a RESTful API. Endpoints are protected by a access token that is limited by IP address. For every IP address that wants to make API requests to SeAT, a unique token is required.  
API Tokens have no concept of ACL's. The API should primarily be used for integration with other systems.

## definitions
Currently, all API endpoints live at `<seat url>/api/<version>` where `<sear url>` is the full url to your SeAT instance and `<version>` is the API version you wish to interact with.

## authentication
Authentication to the SeAT API is done via a `X-Token` header. A token may be obtained by browsing to the API settings page in the SeAT WebUI and generating one. A sample request using `curl` with an authentication token can be seen below:

```bash
$ curl -X GET -H "X-Token:123456" http://localhost:8000/api/v1/key
*   Trying ::1...
* Connected to localhost (::1) port 8000 (#0)
> GET /api/v1/key HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/7.43.0
> Accept: */*
> X-Token:123456
>
< HTTP/1.1 200 OK
< Host: localhost:8000
< Connection: close
< Cache-Control: no-cache
< Date: Sat, 28 Nov 2015 22:27:12 GMT
< Content-Type: application/json
```

## errors
All SeAT API responses will include the appropriate HTTP response codes. You should check this for error handling purposes. Some sample response codes could be:

* HTTP 200 OK - The request was successful.
* HTTP 404 Not Found - The requested endpoint could not be found.
* HTTP 422 Unprocessable Entity - Typically, input validation has failed. The response json should contain the errors.
* HTTP 500 Internal Server Error - Something bad has happened. Check the server and Laravel log files for more details.

***

## endpoints for version1 (`/api/v1`)
All methods below have the requests and responses sampled using [httpie](https://github.com/jkbrzt/httpie)

* **Eve Api Keys**
 1. [List All](#list-all-eve-api-keys)
 2. [List Single](#get-a-single-eve-api-key)
 3. [Add an EVE API Key](#add-an-eve-api-key)
 4. [Edit an EVE API Key](#edit-an-eve-api-key)

### List all EVE API Keys
 * HTTP Verb: **GET**
 * Endpoint: `/api/v1/key`
 * Parameters: None
 * Description: *List all recorded EVE API Keys from the database.*
 * Sample Request: 
```bash
http get http://localhost:8000/api/v1/key Accept:application/json X-Token:123456
```
 * Sample Response:
```json
{
    "created_at": "2015-11-21 14:12:40",
    "disabled_calls": null,
    "enabled": 1,
    "key_id": 123445,
    "last_error": "221:Illegal page request! Please verify the access granted by the key you are using!",
    "updated_at": "2015-11-21 14:14:11",
    "user_id": 1,
    "v_code": "IDT1wqjWtl9QGFGHPb5Zj0kle7EnQxWDiscH64aN44qhE07oOBTfCCLFmc3uj2Hf"
}
```

### Get a single EVE API Key
 * HTTP Verb: **GET**
 * Endpoint: `/api/v1/key/{key_id}`
 * Parameters: 
  1. *key_id* - The keyID to retrieve
 * Description: *Get details for a single EVE API Key.*
 * Sample Request: 
```bash
http get http://localhost:8000/api/v1/key/123445 Accept:application/json X-Token:123456
```
 * Sample Response:
```json
{
    "created_at": "2015-11-21 14:12:40",
    "disabled_calls": null,
    "enabled": 1,
    "key_id": 123445,
    "last_error": "221:Illegal page request! Please verify the access granted by the key you are using!",
    "updated_at": "2015-11-21 14:14:11",
    "user_id": 1,
    "v_code": "IDT1wqjWtl9QGFGHPb5Zj0kle7EnQxWDiscH64aN44qhE07oOBTfCCLFmc3uj2Hf"
}
```

### Add an EVE API Key
 * HTTP Verb: **POST**
 * Endpoint: `/api/v1/key`
 * Parameters: 
  1. *key_id* - The keyID to add
  2. *v_code* - The vCode to add
 * Description: *Add an EVE API key to the database*
 * Sample Request: 
```bash
http post http://localhost:8000/api/v1/key Accept:application/json X-Token:123456 key_id=123 v_code=JYKyPvIv75PN58UWcRcPHrtYKb4ySThFBk3n2qN4eaYGgCr1mrJbOwvQfHqNnf5k
```
 * Sample Response:
```json
[
    "ok"
]
```

### Edit an EVE API Key
 * HTTP Verb: **PUT**
 * Endpoint: `/api/v1/key/{key_id}`
 * Parameters: 
  1. *key_id* - The keyID to update
  2. All other values are optional to update the key
 * Description: *Edit an EVE API key in the database*
 * Sample Request: 
```bash
# sets an api key to enabled for the eveapi updater
http put http://localhost:8000/api/v1/key/1234 Accept:application/json X-Token:123456 enabled=1
```
 * Sample Response:
```json
[
    "ok"
]
```

### Delete an EVE API Key
 * HTTP Verb: **DELETE**
 * Endpoint: `/api/v1/key/{key_id}`
 * Parameters: 
  1. *key_id* - The keyID to delete
 * Description: *Delete an EVE API key from the database*
 * Sample Request: 
```bash
http delete http://localhost:8000/api/v1/key/1234 Accept:application/json X-Token:123456
```
 * Sample Response:
```json
[
    "ok"
]
```