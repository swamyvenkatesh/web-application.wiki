Welcome to the web-application wiki!


This is for testing 
### Hello
````
[PUT /api/lrd](lrd update)

[PUT /api/lrd/](lrd update)

````

## /v2/lrd_update/
### Description
```
This api allows user to update telephone number details for LRD

- API Authentication
  - JWT signature verification
  - JWT validation  

```


### Request
Content-Type must be application/json

````
--------------------------------------------------------------------------------------------
Property                               Type                            Description
--------------------------------------------------------------------------------------------
telephone_number                      integer                       Telephone Number
apps_token                            object
api_key                               String                        API Key


````

### Response 
* 200 OK
* 4XX, 5XX