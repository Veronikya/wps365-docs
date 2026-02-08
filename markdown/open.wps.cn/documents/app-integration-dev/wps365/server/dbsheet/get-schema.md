原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/get-schema

# Get Schema

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/schema](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/schema)** |
| --- | --- |
| **Request Method** | GET |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multi-Dimensional Sheet (User Authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Sheet (User Authorization) `kso.dbsheet.read`Manage Multi-Dimensional Sheet (Application Authorization) `kso.dbsheet.readwrite`Query Multi-Dimensional Sheet (Application Authorization) `kso.dbsheet.read` |

## Request Header (Header )

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format as:`Bearer {access_token}` |

## Path Parameter (Path )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |

## Request URL Example

```
[GET] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/schema

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 Indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ sheets | array[object] |  |
| ∟ ∟ fields | array[object] | Dataset Fields, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ ∟ id | integer | Data Table id |
| ∟ ∟ name | string | Data table name |
| ∟ ∟ primary\_field\_id | string | Main Fields |
| ∟ ∟ views | array[object] | Dataset View, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "sheets": [
      {
        "id": 1,
        "name": "Data Table",
        "views": [
          {
            "id": "B",
            "name": "表格视图",
            "type": "Grid"
          }
        ],
        "primary\_field\_id": "B",
        "fields": [
          {
            "name": "文本",
            "type": "MultiLineText",
            "id": "B",
            "data": {
              "unique\_value": false
            }
          },
          {
            "name": "数字",
            "type": "Number",
            "id": "C",
            "data": {
              "number\_format": "0.00\_ "
            }
          },
          {
            "name": "日期",
            "type": "Date",
            "id": "D",
            "data": {
              "default\_value": "",
              "default\_value\_type": "Normal",
              "number\_format": "yyyy/mm/dd;@"
            }
          },
          {
            "name": "单选项",
            "type": "SingleSelect",
            "id": "E",
            "data": {
              "allow\_add\_item\_while\_inputting": true,
              "items": [
                {
                  "color": 4292930553,
                  "id": "B",
                  "value": "选项1"
                },
                {
                  "color": 4292671479,
                  "id": "C",
                  "value": "选项2"
                },
                {
                  "color": 4293064163,
                  "id": "D",
                  "value": "选项3"
                }
              ]
            }
          },
          {
            "name": "图片和附件",
            "type": "Attachment",
            "id": "F",
            "data": {
              "only\_upload\_by\_camera": false
            }
          },
          {
            "name": "等级",
            "type": "Rating",
            "id": "G",
            "data": {
              "max": 5
            }
          }
        ]
      }
    ]
  }
}

```
