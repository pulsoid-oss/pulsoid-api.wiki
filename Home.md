### Welcome to the Pulsoid API documentation. 

Pulsoid enables real-time heart rate data transmission from the peripherals(like BLE heart rate monitors, smartwatches, etc) to the **Client**s. Pulsoid API allows reading real-time heart rate data.  


**User**s - are real people who stream their heart rate data via Pulsoid.

**Client**s - are applications that want to read Pulsoid users' data. The developer should request client credentials via the [form](https://pulsoid.net/s/form-api). Received client credentials include client_secret which should be stored securely and never shared. 

To consumer Pulsoid API, the developer should obtain an **authorization token**. **Authorization token** is used in every API call.
Obtaining the token can be challenging but we are [here](https://discord.com/invite/g9Y4Bp7YYz) to help you :).

### How to obtain an authorization token 
If you are developing for _yourself_, then  [Manual Token Issuing](https://github.com/pulsoid-oss/pulsoid-api/wiki/Manual-Token-Issuing) is suitable for you, and client credentials are not needed.

If you have a _website_, then [Implicit Grant](https://github.com/pulsoid-oss/pulsoid-api/wiki/OAuth2-Implicit-Grant) is suitable for you. 

If you are developing a _desktop application_ that is able to handle deep links, then [Implicit Grant](https://github.com/pulsoid-oss/pulsoid-api/wiki/OAuth2-Implicit-Grant) is suitable for you. 

If you have a _backend server_, then [Authorization Code Grant](https://github.com/pulsoid-oss/pulsoid-api/wiki/OAuth2-Authorization-Code-Grant) is suitable for you. 

If you are developing a _plugin or desktop application_, then [Implicit Grant with response_type=web_page](https://github.com/pulsoid-oss/pulsoid-api/wiki/OAuth2-Implicit-Grant#web-page-response-mode) is suitable for you. 

If you are developing an enterprise application and want to use Pulsoid as a platform for obtaining real-time heart rate from your customers, then contact us at support@pulsoid.net or [Discord](https://discord.gg/g9Y4Bp7YYz). Also, you can read the [guide](https://github.com/pulsoid-oss/pulsoid-api/wiki/Enterprise-Integration-Guide) to check our capabilities.

### Recap
So, to integrate with Pulsoid you need to:
1. Request client credentials via [form](https://pulsoid.net/s/form-api)
2. Decide, what way of obtaining tokens is suitable for you
3. Use the API

### FAQ