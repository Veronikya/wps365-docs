原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/sheets/delete-sheet

# Delete Sheet

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/delete](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/delete)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Formatted Date, Example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, See["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, Format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/delete

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Not 0 Indicates Failure, Refer To["Status Code Description"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ sheet | object | Field List |
| ∟ ∟ id | integer | Sheet id |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "sheet": {
      "id": 2
    }
  }
}

```
