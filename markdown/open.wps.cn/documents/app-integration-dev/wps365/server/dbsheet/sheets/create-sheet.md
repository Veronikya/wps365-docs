原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/sheets/create-sheet

# Create Worksheet

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/create](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/create)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date in the format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see |
| Authorization | string | Yes | Authorization Credential, format as:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[object] | Yes | Data Table Fields, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| name | string | No | Sheet Name |
| views | array[object] | Yes | View, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/create

```

## Request Body Example

```
{
  "name": "FfzR7hGgWq",
  "views": [
    {
      "name": "p3KY1",
      "type": "grid"
    }
  ],
  "fields": [
    {
      "name": "货币",
      "type": "Currency",
      "data": {
        "number\_format": "$#,##0.000\_ "
      }
    },
    {
      "name": "多行文本",
      "type": "MultiLineText",
      "data": {
        "unique\_value": false
      }
    }
  ]
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 indicates failure, refer to |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ sheet | object | Data Table List |
| ∟ ∟ fields | array[object] | Data Table Fields, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ ∟ id | integer | Data Table id |
| ∟ ∟ name | string | Data table name |
| ∟ ∟ primary\_field\_id | string | Main Fields |
| ∟ ∟ views | array[object] | View, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "sheet": {
      "id": 2,
      "name": "FfzR7hGgWq",
      "primary\_field\_id": "H",
      "fields": [
        {
          "name": "货币",
          "type": "Currency",
          "id": "H",
          "data": {
            "number\_format": "$#,##0.000\_ "
          }
        },
        {
          "name": "多行文本",
          "type": "MultiLineText",
          "id": "I",
          "data": {
            "unique\_value": false
          }
        }
      ],
      "views": [
        {
          "id": "C",
          "name": "p3KY1",
          "type": "Grid"
        }
      ]
    }
  }
}

```
