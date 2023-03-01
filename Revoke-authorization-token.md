# This documentation is DEPRECATED
# [New doc is moved here](https://docs.pulsoid.net)

---------------
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/oauth2/revoke`|
|method|`POST`|

Parameters explained:

| Name   |      Type      |  Description |
|----------|:-------------:|------:|
| token |  string | Obtained access token |

#### Response
#### Curl Request Example

```bash
curl --request POST \
  --url https://dev.pulsoid.net/oauth2/revoke \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data token=ac902193-f705-4db6-8132-cb3243520734
```
---------------
#### Response Example
```200 OK```
