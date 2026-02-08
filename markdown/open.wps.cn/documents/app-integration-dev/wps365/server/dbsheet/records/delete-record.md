原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/delete-record

# Delete Record

## Request Description

| **Request Address** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/batch\_delete](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/batch_delete)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (Application Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Formatted date, example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, formatted as:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Sheet id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| records | array[string] | Yes | Record id |

## Request Address Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/batch_delete

```

## Request Body Example

```
{
  "records": [
    "G"
  ]
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Information |
| data | object | Response Data |
| ∟ records | array[object] | Record List |
| ∟ ∟ deleted | boolean | Deletion Success |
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
        "deleted": true,
        "id": "G"
      }
    ]
  }
}

```
