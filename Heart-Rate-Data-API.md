# This documentation is DEPRECATED
# [New doc is moved here](https://docs.pulsoid.net)

### Read Heart Rate via Rest<a name="read_heart_rate_via_rest"></a>
---------------
This method allows reading the latest heart rate of the user. Note that most heart rate monitors can measure changes in heart rate once per second, so it is reasonable to query this endpoint once per 500 ms to receive real-time heart rate data.
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/api/v1/data/heart_rate/latest`|
|method|`GET`|
|scope| `data:heart_rate:read`|


#### Parameters explained:
|name|type|location|possible values|default|description|
| ------------- |:-------------:|-------------:|-------------:|-------------:|-------------:|
|response_mode|string|query|`json`, `text_plain_only_heart_rate`|`json`|Allow control format of response|

#### Response
| name        |type| description|           
| -------------|:-------------|:-------------:|
|measured_at|number|Unix timestamp in milliseconds|
|data|object|Holds metrics data|
|data.heart_rate|number|User's latest received heart rate|

#### Specific Errors
| http status code | reason|           
| -------------|:-------------:|
|412|User doesn't have any heart rate data|


#### Curl Request Example 

```bash
curl --request GET \
  --url https://dev.pulsoid.net/api/v1/data/heart_rate/latest \
  --header 'Authorization: Bearer 8c4da3ce-7ed7-4a19-a1f1-058498661e45' \
  --header 'Content-Type: application/json' 
```
#### Response Example
```json
{
  "measured_at": 1625310655000,
  "data": {
    "heart_rate": 40
  }
}
```
#### Curl Request Example with response_mode=text_plain_only_heart_rate

```bash
curl --request GET \
  --url 'https://dev.pulsoid.net/api/v1/data/heart_rate/latest?response_mode=text_plain_only_heart_rate' \
  --header 'Authorization: Bearer a433b947-b2ff-4eea-8751-b0542b76897e'
```
#### Response With response_mode=text_plain_only_heart_rate
 Example
```json
129
```

includes header `content-type: text/plain; charset=UTF-8`

---------------
### Read Heart Rate via Websocket<a name="read_heart_rate_via_websocket"></a>
---------------
This method allows reading the heart rate of the user in real-time. Websocket connection can be interrupted at any point in time, make sure to have retry logic with backoff. To pass OAuth access token query parameter  `access_token` is used.    
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`wss://dev.pulsoid.net/api/v1/data/real_time`|
|scope| `data:heart_rate:read`|

#### Request params
|name|type|location|possible values|default|description|
| ------------- |:-------------:|-------------:|-------------:|-------------:|-------------:|
|access_token|string|query|-|-|Used to path auth token in WebSocket request|


#### Websocket URL Request Example

```bash
wss://dev.pulsoid.net/api/v1/data/real_time?access_token=8c4da3ce-7ed7-4a19-a1f1-058498661e45
```
#### Websocket Message Example
```json
{
  "measured_at": 1625310655000,
  "data": {
    "heart_rate": 40
  }
}
```

#### Websocket URL Request Example With response_mode=text_plain_only_heart_rate

```bash
wss://dev.pulsoid.net/api/v1/data/real_time?access_token=8c4da3ce-7ed7-4a19-a1f1-058498661e45
```
#### Websocket Message Example With response_mode=text_plain_only_heart_rate
```json
123
```


---------------