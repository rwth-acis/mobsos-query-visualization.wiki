A list of useful API calls. 

## Visualize
### Query with parameters
```
POST query/{key}/visualize
```
Parameters

| Type	        |	Name	        |	Description	        |	Schema  |
| ------------- |:---------------------:|:-----------------------------:|:-------------:| 
| Path          | key <br/> _required_                  | Key of the query              |  String       |
| Body          | content               | JSON containing the query parameters. <br/> Can contain multiple query params. The number has to fit with the placeholders in the stored query.              |  JSON       |

Consumes
* `application/json`

****************Example HTTP request****************

Stored query
```
SELECT remarks FROM MESSAGE WHERE id=$$MSGID$$;
```
Request
```
POST /query/1382757489/visualize HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080
Content-Length: 96

{"queryparams":["1"]}
```

****************Example HTTP response****************
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Content-Length: 81

[
	[
		"REMARKS"
	],
	[
		"string"
	],
	[
		"{\"asdf\": \"test\"}"
	]
]
```
### Simple query without any parameters
```
GET query/{key}/visualize
```
Parameters

| Type	        |	Name	        |	Description	        |	Schema  |
| ------------- |:---------------------:|:-----------------------------:|:-------------:| 
| Path          | key <br/> _required_                  | Key of the query              |  String       |



