原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/fields/update-field

# Update Field

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/fields/update](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/fields/update)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[object] | Yes | Fields, see[PivotTables Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| prefer\_id | boolean | No | Whether to use id As field identifier. For true Hour Lookup Type linkField and lookupField Fields to be passed id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/fields/update

```

## Request Body Example

```
{
  "fields": [
    {
      "name": "日期",
      "id": "q",
      "type": "Date",
      "data": {
        "number\_format": "yyyy\"年\"m\"月\"d\"日\";@",
        "default\_value\_type": "Normal",
        "default\_value": "2024/11/23"
      }
    }
  ],
  "prefer\_id": true
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non 0 Indicates failure, refer to[Status Code Description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ fields | array[object] | Fields, see[PivotTables Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| more | object | More error information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "fields": [
      {
        "name": "日期",
        "type": "Date",
        "id": "q",
        "data": {
          "default\_value": "2024/11/23",
          "default\_value\_type": "Normal",
          "number\_format": "yyyy\"年\"m\"月\"d\"日\";@"
        }
      }
    ]
  }
}

```
