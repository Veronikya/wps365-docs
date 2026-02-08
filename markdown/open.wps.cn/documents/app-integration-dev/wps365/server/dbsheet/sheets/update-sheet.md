原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/sheets/update-sheet

# Update Worksheet

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/update](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/update)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date Format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, Format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Sheet id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| name | string | No | Sheet Name |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/update

```

## Request Body Example

```
{
  "name": "BrandNewName"
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Information |
| data | object | Response Data |
| ∟ sheet | object | Field List |
| ∟ ∟ fields | array[object] | Data Table Fields, see[Multi-dimensional Table Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ ∟ id | integer | Sheet id |
| ∟ ∟ name | string | Data table name |
| ∟ ∟ primary\_field\_id | string | Main Field |
| ∟ ∟ views | array[object] | View, see [Multi-dimensional Table Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "sheet": {
      "id": 2,
      "name": "BrandNewName",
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
