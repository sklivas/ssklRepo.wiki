# Smart Money API v1

## Introduction

## Authentication
This API is authenticated using OAuth2 over HTTPS. Any requests over plain HTTP will fail.
## Requests
The base URL of the API is https://vivapayments.com/api/smartmoney

### JSON Bodies
All POST, PUT, PATCH requests are JSON encoded and must have have content type of application/json, or the API will return a 415 Unsupported Media Type status code.

### HTTP Verbs
We use standard HTTP verbs to indicate intent of a request:

* GET - To retrieve a resource or a collection of resources
* POST - To create a resource
* PUT - To set a resource
* DELETE - To delete a resource

## Responses
All response bodies are JSON encoded.

A single resource is represented as a JSON object:
```
{
  "field1": "value",
  "field2": true,
  "field3": []
}
```

A collection of resources is represented as a JSON array of objects:

```
[
  {
    "field1": "value",
    "field2": true,
    "field3": []
  },
  {
    "field1": "another value",
    "field2": false,
    "field3": []
  }
]
```
Timestamps are in UTC and formatted as ISO8601.

Unset fields will be represented as a null instead of not being present. If the field is an array, it will be represented as an empty array - ie [].
### HTTP Status Codes
We use HTTP status codes to indicate success or failure of a request.

Success codes:
* `200 OK` - Request succeeded. Response included

### Errors
* 400 Bad Request - Could not parse request
* 401 Unauthorized - No authentication credentials provided or authentication failed
* 403 Forbidden - Authenticated user does not have access
* 404 Not Found - Resource not found
* 415 Unsupported Media Type - POST/PUT/PATCH request occurred without a application/json content type
* 422 Unprocessable Entry - A request to modify or create a resource failed due to a validation error
* 500, 501, 502, 503, etc - An internal server error occured

### Download swagger 2 api definition  

***
## Operations
* ## Create
## Redeem
## Lookup
## Release
## Cancel