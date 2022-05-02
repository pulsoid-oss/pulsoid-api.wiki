The client credentials grant flow is meant only for server-to-server API requests that use an app access token.

To get an access token, send an HTTP POST request to https://dev.pulsoid.net/oauth2/token. Set the following `x-www-form-urlencoded` parameters as appropriate for your app.

| Name   |      Type      |  Description |
|----------|:-------------:|:------|
| client_id |  string | Your client ID. |
| client_secret | string |    Your client secret.|
| grant_type | string |    Must be set to client_credentials |


The following example shows the parameters in the body of the POST (the parameters are formatted for easier reading).
```
client_id=084eedb8-47d6-4b7b-8fe7-58a462a3d79f
&client_secret=b2c6de79-c80b-4001-9d8f-452a2bf31c69
&grant_type=client_credentials
```

If the request succeeds, it returns an access token.
```
{
  "access_token": "4edb0b67-79f9-49ef-ab8f-afb05f24c4d1",
  "expires_in": 5011271,
  "token_type": "bearer"
}
```
