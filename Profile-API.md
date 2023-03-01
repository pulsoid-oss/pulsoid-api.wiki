# This documentation is DEPRECATED
# [New doc is moved here](https://docs.pulsoid.net)

### Read Profile Information<a name="read_profile"></a>
---------------
This method allows reading the information of the user. It includes premium status, channel, and login(can be an email).
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/api/v1/profile`|
|method|`GET`|
|scope| `profile:read`|

#### Response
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