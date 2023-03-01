# This documentation is DEPRECATED
# [New doc is moved here](https://docs.pulsoid.net)

### Entity
#### Widget <a name="entity_widget"></a>
| name        |type| description|           
| -------------|:-------------|:-------------|
|id|string|Identifier of the widget|
|meta_id|string|Meta identifier of the widget, encodes type of the widget|
|configuration|json|Valid json, encodes widget's configuration. Exact scheme of configuration is derived from the meta id.|
|name|string|The widget's name|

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
  },
  "name": "Some name"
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
Response is an array of object. Each object represents a [widget](https://github.com/pulsoid-oss/pulsoid-api/wiki/Widgets#entity_widget).

#### Curl Request Example

```bash
curl --request GET \
  --url https://pulsoid.net/api/v1/widgets \
  --header 'Authorization: Bearer 8c4da3ce-7ed7-4a19-a1f1-058498661e45'
```
#### Response Example
```json
{
  "widgets": [
    {
      "id": "40b0131e-fe68-4020-90a0-1a5eb78fd9b4",
      "meta_id": "b828337f-cdb0-49d2-8e55-9b1285cd0d22",
      "configuration": {},
      "name": "Some name"
    },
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
      },
      "name": "Widget 2"
    }
  ]
}
```
---------------
### Update Widget <a name="update_widget"></a>
---------------
This method allows updating the information of the user's [widget](https://github.com/pulsoid-oss/pulsoid-api/wiki/Widgets#entity_widget).
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/api/v1/widgets/{widget.id}`|
|method|`POST`|
|scope| `widgets:update`|


**Body Param**
Accepts json object with following field
| name        | value|           
| ------------- |:-------------:|
|configuration|Json representing new widget's configuration|

#### Response
Response is an updated [widget](https://github.com/pulsoid-oss/pulsoid-api/wiki/Widgets#entity_widget).


#### Curl Request Example

```bash
curl --request POST \
  --url https://pulsoid.net/api/v1/widgets/40b0131e-fe68-4020-90a0-1a5eb78fd9b4 \
  --header 'Authorization: Bearer 8c4da3ce-7ed7-4a19-a1f1-058498661e45' \
  --header 'Content-Type: application/json' \
  --data '{
  "configuration" : {
    "font": "Comics Sans"
  }
}'
```
#### Response Example
```json
{
  "widget": {
    "id": "40b0131e-fe68-4020-90a0-1a5eb78fd9b4",
    "meta_id": "b828337f-cdb0-49d2-8e55-9b1285cd0d22",
    "configuration": {
      "font": "Comics Sans"
    },
    "name": "Widget 1"
  }
}
```
---------------

### Create Widget <a name="create_widget"></a>
---------------
This method allows creating of the [widget](https://github.com/pulsoid-oss/pulsoid-api/wiki/Widgets#entity_widget).
#### Request
| name        | value|           
| ------------- |:-------------:|
|url|`https://dev.pulsoid.net/api/v1/widgets`|
|method|`POST`|
|scope| `widgets:update`|


**Body Param**
Accepts json object with following fields
| name        | value|           
| ------------- |:-------------|
|configuration|Json representing new widget's configuration|
|name|Name of the widget|
|meta_id|Currently only basic bpm is supported so the value should be hardcoded to `bf6bdf21-10a7-4a28-97ec-a239e6c77f8b`|

#### Response
Response is a created [widget](https://github.com/pulsoid-oss/pulsoid-api/wiki/Widgets#entity_widget).


#### Curl Request Example

```bash
curl --request POST \
  --url https://pulsoid.net/api/v1/widgets \
  --header 'Authorization: Bearer 47ee2a9f-624d-4ed3-84db-8104b229f21c' \
  --header 'Content-Type: application/json' \
  --data '{
  "meta_id": "bf6bdf21-10a7-4a28-97ec-a239e6c77f8b",
  "name": "Test",
  "configuration": {
    "heartEnabled": false
  }
}'
```
#### Response Example
```json
{
  "widget": {
    "id": "a9b9768c-b907-40b7-9530-ae515d8df6b0",
    "meta_id": "bf6bdf21-10a7-4a28-97ec-a239e6c77f8b",
    "configuration": {
      "heartEnabled": false
    },
    "name": "Test"
  }
}
```
---------------

