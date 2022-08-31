### Entity
#### Widget <a name="entity_widget"></a>
| name        |type| description|           
| -------------|:-------------|:-------------|
|id|string|Identifier of the widget|
|meta_id|string|Meta identifier of the widget, encodes type of the widget|
|configuration|json|Valid json, encodes widget's configuration. Exact scheme of configuration is derived from the meta id.|

**Example**

```json
{
  "id": "95680ad2-8d19-44fe-996c-280db1bd6bf1",
  "meta_id": "f0654a12-3a59-4beb-b567-c5febda19c48",
  "configuration": {
    "ranges": [
      {
        "to": 90,
        "from": 60,
        "color": "#04bbafff"
      },
      {
        "to": 100,
        "from": 91,
        "color": "#fdb008ff"
      }
    ],
    "heartColor": "#f72d21ff",
    "heartEnabled": true
  }
}
```

### Read Widgets Information<a name="read_widgets"></a>
---------------
This method allows reading the information of the user's widgets.
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/api/v1/widgets`|
|method|`GET`|
|scope| `widgets:read`|

#### Response
Response is an array of object. Each object represents a widget.
| name        |type| description|           
| -------------|:-------------|:-------------:|
|channel|string|User's channel e.g. twitch.tv/pulsoid|
|login|string|User's login e.g. pulsoid, support@pulsoid.net|
|mobile_login|boolean|Indicates whether user did login via mobile client|
|heart_rate|boolean|Indicates whether user transmit any heart rate data|

#### Curl Request Example

```bash
curl --request GET \
  --url https://pulsoid.net/api/v1/profile \
  --header 'Authorization: Bearer 8c4da3ce-7ed7-4a19-a1f1-058498661e45'
```
#### Response Example
```json
{
	"channel": "twitch.tv/pulsoid",
	"login": "support@pulsoid.net"
	"mobile_login": true,
	"heart_rate": true
}
```
---------------