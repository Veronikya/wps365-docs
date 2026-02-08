原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/views/delete-view

# Delete View

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/views/{view\_id}/delete](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/views/%7Bview_id%7D/delete)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multi-dimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multi-dimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date Format, example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |
| view\_id | string | Views id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/views/{view_id}/delete

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 Indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ view | object | View, see [Multi-Dimensional Spreadsheets Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ ∟ id | string | Views id |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "view": {
      "id": "D"
    }
  }
}

```
