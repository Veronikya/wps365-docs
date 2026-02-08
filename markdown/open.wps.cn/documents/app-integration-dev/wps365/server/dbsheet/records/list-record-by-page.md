原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/list-record-by-page

# Paginate Records by Page

## Request Description

| **Request Address** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/list\_by\_page](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/list_by_page)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multi-dimensional Sheets (User Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Sheets (User Authorization) `kso.dbsheet.read` Manage Multi-dimensional Sheets (App Authorization) `kso.dbsheet.readwrite`Query Multi-dimensional Sheets (App Authorization) `kso.dbsheet.read` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date Format Example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, formatted as:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[string] | Yes | Specify field information in returned records; if not specified, all fields will be returned by default. Based on the value of preferid , enter field names or field id |
| filter | object | No | Filter Condition |
| ∟ criteria | array[object] | Yes | Use criteria Array Definition filter Conditions for [Multi-dimensional Sheet Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| max\_records | integer | No | Specify the “Top maxRecords Records to Retrieve”, if not specified, all records will be returned by default |
| page\_num | integer | No | Page Number. Required.1 Indicates Page 1 . Together with pageSize determines the range of records queried. If pageNum\*pageSize exceeds the maximum record count, an empty result will be returned |
| page\_size | integer | No | The size of each page when paginating records. The default value is 100, value range 1-1000 |
| prefer\_id | boolean | No | Use id to identify fields and options. When true , all parameters within field,fields are parsed id for analysis |
| show\_fields\_info | boolean | No | whether to additionally return a fields structure, displaying field information (similar to Base Schema in fields). If the request parameter specifies fields, the returned fields is the specified fields field; if the request parameter is not specified fields , the decision on whether to return viewid is based on whether view visible fields on the sheet or all fields on the |
| show\_record\_extra\_info | boolean | No | whether to display creator, creation time, last modifier, last modification time information (unrelated to whether there are creator, creation time, last modifier, last modification time fields) |
| text\_value | string | No | Return value type. Optional: original returns the original value, text returns the text value, compound returns both original and text values |
| view\_id | string | No | Specify view id. After filling in, it will obtain the records visible to the user from the specified view; if not filled, it will retrieve records from the worksheet |

## Request URL example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/list_by_page

```

## Request body example

```
{
  "prefer\_id": false,
  "show\_fields\_info": false,
  "text\_value": "text",
  "page\_size": 4,
  "page\_num": 1
}

```

## Response body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response code. Non- 0 indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response information |
| data | object | Response data |
| ∟ fields\_schema | array[object] | Field definition, Enable show\_fields\_info returned when, see[Multi-dimensional Sheet Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ records | array[object] | Log Field Value |
| ∟ ∟ created\_time | string | Log Creation Time |
| ∟ ∟ creator | string | Log Creator |
| ∟ ∟ fields | object | Record value |
| ∟ ∟ id | string | Record id |
| ∟ ∟ last\_modified\_by | string | Log Last Modified By |
| ∟ ∟ last\_modified\_time | string | Log Last Modified Time |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "fields\_schema": [],
    "records": [
      {
        "fields": "{\"单选项\":\"选项1\",\"图片和附件\":\"12KB.docx,aigc\",\"数字\":\"123.00 \",\"文本\":\"第一行文本\",\"日期\":\"2024/12/20\",\"等级\":\"1\"}",
        "id": "B",
        "created\_time": "",
        "creator": "",
        "last\_modified\_by": "",
        "last\_modified\_time": ""
      },
      {
        "fields": "{\"单选项\":\"选项2\",\"图片和附件\":\"14.4KB.png\",\"数字\":\"321.00 \",\"文本\":\"第二行文本\",\"日期\":\"2024/12/21\",\"等级\":\"2\"}",
        "id": "C",
        "created\_time": "",
        "creator": "",
        "last\_modified\_by": "",
        "last\_modified\_time": ""
      },
      {
        "fields": "{\"单选项\":\"选项3\",\"数字\":\"213.00 \",\"文本\":\"maybe line 3 here\",\"日期\":\"2024/12/22\",\"等级\":\"3\"}",
        "id": "E",
        "created\_time": "",
        "creator": "",
        "last\_modified\_by": "",
        "last\_modified\_time": ""
      },
      {
        "fields": "{\"单选项\":\"选项3\",\"数字\":\"231.00 \",\"文本\":\"これはライン４です\",\"日期\":\"2024/12/23\",\"等级\":\"4\"}",
        "id": "F",
        "created\_time": "",
        "creator": "",
        "last\_modified\_by": "",
        "last\_modified\_time": ""
      }
    ]
  }
}

```
