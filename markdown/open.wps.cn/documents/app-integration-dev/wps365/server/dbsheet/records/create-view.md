原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/create-view

# Retrieve Multiple Records

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/search](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/search)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multi-dimensional Tables (User Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Tables (User Authorization) `kso.dbsheet.read` Manage Multi-dimensional Tables (App Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Tables (App Authorization) `kso.dbsheet.read` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date in the format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[The 'Signature Method'](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, in the format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| prefer\_id | boolean | No | Whether to use field/option id instead of field/option names for identification. Optional |
| records | array[string] | Yes | Record id List |
| show\_fields\_info | boolean | No | whether to display field information. Optional. true It will additionally return a fields The structure displays field information (similar to Base Schema in fields). If the request parameter specifies fields, the return value fields is the specified fields field; if the request parameter is not specified fields it will depend on whether viewid is specified to determine the returned view visible field on sheet or all fields on |
| show\_record\_extra\_info | boolean | No | to display additional information. Optional. If true , it will also show the creator, creation time, last modifier, and last modification time (regardless of whether these fields exist) |
| text\_value | string | No | Return type. original Returns the raw value, text Returns the text value, compound Returns both the raw and text values |

## Request URL example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/search

```

## Request body example

```
{
  "prefer\_id": false,
  "show\_fields\_info": false,
  "text\_value": "text",
  "records": [
    "B",
    "C"
  ]
}

```

## Response body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response code. Non- 0 indicates a failure. Refer to["Status Code Descriptions"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response message |
| data | object | Response data |
| ∟ fields\_schema | array[object] | Field list, see[Multi-dimensional table parameter description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ records | array[object] | Record field values |
| ∟ ∟ created\_time | string | Record creation time |
| ∟ ∟ creator | string | Record creator |
| ∟ ∟ fields | object | Record value |
| ∟ ∟ id | string | Record id |
| ∟ ∟ last\_modified\_by | string | Record last modified by |
| ∟ ∟ last\_modified\_time | string | Record last modification time |
| more | object | More error information |

## Response body example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "records": [
      {
        "fields": "{\"单选项\":\"选项1\",\"图片和附件\":\"12KB.docx,aigc\",\"数字\":\"123.00 \",\"文本\":\"第一行文本\",\"日期\":\"2024/12/20\",\"等级\":\"1\"}",
        "id": "B"
      },
      {
        "fields": "{\"单选项\":\"选项2\",\"图片和附件\":\"14.4KB.png\",\"数字\":\"321.00 \",\"文本\":\"第二行文本\",\"日期\":\"2024/12/21\",\"等级\":\"2\"}",
        "id": "C"
      }
    ]
  }
}

```
