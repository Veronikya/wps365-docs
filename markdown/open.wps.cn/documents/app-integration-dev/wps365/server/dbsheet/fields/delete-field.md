原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/fields/delete-field

# Delete Field

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/fields/delete](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/fields/delete)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Type** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[string] | Yes | Field List, see[Pivot Table Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/fields/delete

```

## Request Body Example

```
{
  "fields": [
    "q",
    "f",
    "G"
  ]
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 indicates failure, refer to["Status Code Description"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ fields | array[object] | Deleted Field Information |
| ∟ ∟ deleted | boolean | Field Deletion Status |
| ∟ ∟ id | string | Field id |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "data": {
    "fields": [
      {
        "deleted": true,
        "id": "q"
      },
      {
        "deleted": true,
        "id": "f"
      },
      {
        "deleted": true,
        "id": "G"
      }
    ]
  },
  "msg": ""
}

```
