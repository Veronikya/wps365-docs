原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/list-record

# Enumerate Records

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Query Multidimensional Tables (User Authorization) `kso.dbsheet.read`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite`Query Multidimensional Tables (App Authorization) `kso.dbsheet.read` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[string] | Yes | Specify the field information in the returned records. If left blank, all fields' information will be returned by default. According to the value of preferid , enter field name or field id |
| filter | object | No | Filter Condition |
| ∟ criteria | array[object] | Yes | Can use criteria Array definition filter Conditions of, see[PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| max\_records | integer | No | Specify the number of “Top maxRecords Records to retrieve”, if left blank, all records will be returned by default |
| page\_size | integer | No | Page size for paginated records retrieval. Default value is 100, value range 1-1000 |
| page\_token | string | No | Page Start Position. When there is pagination and the last page has not been queried or maxRecords When recording, return value will include page\_token |
| prefer\_id | boolean | No | Use id Used to identify fields and options. For true All parameters within field,fields Parameters are set according to id Parse |
| show\_fields\_info | boolean | No | Is there an additional return fields Structure, Display Field Information (Similar Base Schema in fields.) |
| show\_record\_extra\_info | boolean | No | Show additional information such as the creator, creation time, last modifier, and last modification time (not related to whether there are fields for creator, creation time, last modifier, last modification time). |
| text\_value | string | No | Return value type. Leave blank to default. original. Optional: original Return the original value. text Return text value, compound Return the original value and the text value |
| view\_id | string | No | Specify View id. Get the records seen by the user from the specified view if filled; otherwise, get the records from the worksheet. |

## Request Address Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records

```

## Request Body Example

```
{
  "prefer\_id": false,
  "show\_fields\_info": false,
  "text\_value": "text",
  "show\_record\_extra\_info": true
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Respond Code. Non 0 Indicate Failure, Refer To["Status Code Description"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Information |
| data | object | Response Data |
| ∟ fields\_schema | array[object] | Field Definition, Enable show\_fields\_info Time returned, see details[PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ page\_token | string | Start Record of Query |
| ∟ records | array[object] | Record field value |
| ∟ ∟ created\_time | string | Record Creation Time |
| ∟ ∟ creator | string | Record Creator |
| ∟ ∟ fields | object | Record value |
| ∟ ∟ id | string | Record id |
| ∟ ∟ last\_modified\_by | string | Record Last Modified By |
| ∟ ∟ last\_modified\_time | string | Record Last Modified Time |
| more | object | More Error Messages |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "fields\_schema": [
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
    ],
    "records": [
      {
        "fields": "{\"单选项\":\"选项1\",\"图片和附件\":\"12KB.docx,aigc\",\"数字\":\"123.00 \",\"文本\":\"第一行文本\",\"日期\":\"2024/12/20\",\"等级\":\"1\"}",
        "id": "B",
        "created\_time": "2024/12/20 11:30:32",
        "creator": "280026893",
        "last\_modified\_by": "280026893",
        "last\_modified\_time": "2024/12/20 15:47:01"
      },
      {
        "fields": "{\"单选项\":\"选项2\",\"图片和附件\":\"14.4KB.png\",\"数字\":\"321.00 \",\"文本\":\"第二行文本\",\"日期\":\"2024/12/21\",\"等级\":\"2\"}",
        "id": "C",
        "created\_time": "2024/12/20 11:30:32",
        "creator": "280026893",
        "last\_modified\_by": "280026893",
        "last\_modified\_time": "2024/12/20 15:46:52"
      },
      {
        "fields": "{\"单选项\":\"选项3\",\"数字\":\"213.00 \",\"文本\":\"maybe line 3 here\",\"日期\":\"2024/12/22\",\"等级\":\"3\"}",
        "id": "E",
        "created\_time": "2024/12/20 11:30:32",
        "creator": "280026893",
        "last\_modified\_by": "280026893",
        "last\_modified\_time": "2024/12/20 15:46:52"
      },
      {
        "fields": "{\"单选项\":\"选项3\",\"数字\":\"231.00 \",\"文本\":\"これはライン４です\",\"日期\":\"2024/12/23\",\"等级\":\"4\"}",
        "id": "F",
        "created\_time": "2024/12/20 11:30:32",
        "creator": "280026893",
        "last\_modified\_by": "280026893",
        "last\_modified\_time": "2024/12/20 15:46:53"
      }
    ],
    "page\_token": ""
  }
}

```
