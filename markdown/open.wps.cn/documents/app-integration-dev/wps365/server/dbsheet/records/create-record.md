原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/create-record

# Create Record

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/create](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/create)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, formatted as:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Sheet id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| prefer\_id | boolean | No | Field Usage id rather than field name to identify field, default value is false |
| records | array[object] | Yes | Each element represents a record to be created |
| ∟ fields\_value | array[string] | Yes | Values conforming to each field specification, see [Multi - Dimensional Sheet Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/create

```

## Request Body Example

```
{
  "prefer\_id": false,
  "records": [
    {
      "fields\_value": "{\"文本\":\"第一行文本\",\"日期\":\"2024/12/20\"}"
    }
  ]
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ records | array[object] |  |
| ∟ ∟ fields | object | Record value |
| ∟ ∟ id | string | Record id |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "records": [
      {
        "fields": "{\"文本\":\"第一行文本\",\"日期\":\"2024/12/20\",\"等级\":0}",
        "id": "G"
      }
    ]
  }
}

```
