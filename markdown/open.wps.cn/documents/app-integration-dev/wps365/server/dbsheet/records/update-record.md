原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/records/update-record

# Update Record

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/records/update](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/records/update)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date in format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Sheet id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| prefer\_id | boolean | No | Whether to use field id Instead of field names to identify fields, Default Value Is false |
| records | array[object] | Yes | Each element represents a record to be updated |
| ∟ fields | array[object] | Yes | Enter the values for each record to be created in this array field Value |
| ∟ ∟ id | string | Yes | Field ID / Field Name |
| ∟ ∟ fields\_value | object | Yes | Values adhering to each field's specification, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| ∟ id | string | Yes | Record id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/records/update

```

## Request Body Example

```
{
    "records": [
        {
            "id": "G",
            "fields\_value": "{\"文本\":\"新的文本\",\"日期\":\"2024/12/21\"}"
        }
    ]
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 Indicates failure, refer to["Status Code Description"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Information |
| data | object | Response Data |
| ∟ records | array[object] | Values adhering to each field's specification, see [PivotTable Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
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
        "fields": "{\"文本\":\"新的文本\",\"日期\":\"2024/12/21\",\"等级\":0}",
        "id": "G"
      }
    ]
  }
}

```
