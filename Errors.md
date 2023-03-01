# This documentation is DEPRECATED
# [New doc is moved here](https://docs.pulsoid.net)

### Format
| name        |string| description|           
| -------------|:-------------|:-------------:|
|error_code|number|Error code|
|error_message|string|Human readable message|
### Example
```json
{
  "error_code": "7010",
  "error_message": "error_authorization_header_has_wrong_format"
}
```
### List
| error_code        |error_message|http code|           
| -------------|:-------------|:-------------:|
|7001|error_while_validating_token|500|
|7002|error_while_validating_token|500|
|7003|error_while_validating_token|500|
|7004|error_while_validating_token|500|
|7005|token_not_found|403|
|7006|token_expired|403|
|7007|premium_required|402|
|7009|error_authorization_header_is_not_present|403|
|7010|error_authorization_header_has_wrong_format|403|
|7011|error_invalid_scope|400|
|6001|error_while_validating_token|403|
|6002|error_retrieving_latest_heart_rate|403|
|6003|error_invalid_scope|400|
