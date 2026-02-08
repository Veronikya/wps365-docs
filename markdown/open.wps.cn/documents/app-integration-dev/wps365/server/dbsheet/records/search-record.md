原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/search-record

# Retrieve Records

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/{record\_id}](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/%7Brecord_id%7D)** |
| --- | --- |
| **Request Method** | GET |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multi-Dimension Sheets (User Authorization) `kso.dbsheet.readwrite`Query Multi-Dimension Sheets (User Authorization) `kso.dbsheet.read` Manage Multi-Dimension Sheets (App Authorization) `kso.dbsheet.readwrite`Query Multi-Dimension Sheets (App Authorization) `kso.dbsheet.read` |

## Request Headers (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date in format, example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Sign Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, format:`Bearer {access_token}` |

## Path Parameters (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| record\_id | string | Record id |
| sheet\_id | integer | Data Table id |

## Query Parameters (Query)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| prefer\_id | boolean | No | Use Field/Option ID Instead Of Field/Option Name To Identify |
| show\_fields\_info | boolean | No | Display field information. Optional. For true will additionally return a fields structure displaying field information (similar to Base Schema in fields). |
| show\_record\_extra\_info | boolean | No | Whether to display additional information. Optional. When set to true additional information about the creator, creation time, last modifier, and last modification time will be shown (regardless of whether there are creator, creation time, last modifier, and last modification time fields) |
| text\_value | string | No | Return value type. original Returns original value, text Returns text value, compound Returns both original and text values |

## Request URL example

```
[GET] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/{record_id}?prefer_id={boolean}&show_fields_info={boolean}&show_record_extra_info={boolean}&text_value={string}

```

## Response body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response code. Non- 0 indicates failure, refer to[Description of 'Status Codes'](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response information |
| data | object | Response data |
| ∟ fields\_schema | array[object] | Field information. This content is returned when field information display is selected, see[Multidimensional table parameter description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ record | object | Record |
| ∟ ∟ created\_time | string | Record creation time |
| ∟ ∟ creator | string | Record creator |
| ∟ ∟ fields | object | Record value |
| ∟ ∟ id | string | Record id |
| ∟ ∟ last\_modified\_by | string | Record last modifier |
| ∟ ∟ last\_modified\_time | string | Record last modification time |
| more | object | More error information |

## Response body example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "record": {
      "fields": "{\"B\":\"第一行文本\",\"C\":\"123.00 \",\"D\":\"2024/12/20\",\"E\":\"选项1\",\"F\":\"12KB.docx,aigc\",\"G\":\"1\"}",
      "id": "B"
    }
  }
}

```
