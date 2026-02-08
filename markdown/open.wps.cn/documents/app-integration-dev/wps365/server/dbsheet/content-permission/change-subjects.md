原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/change-subjects

# Batch Change Member Permissions

**Label**:`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/subjects/batch\_change](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/subjects/batch_change) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Manage PivotTables(App authorization) `kso.dbsheet.readwrite`Manage PivotTables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| subjects | `array[object]` | Yes | Authorized Entities List |

## Request Body Example

```
{
  "subjects": [
    {
      "subject": {
        "company\_id": "string",
        "subject\_avatar": "string",
        "subject\_id": "string",
        "subject\_name": "string",
        "subject\_type": "user"
      },
      "to\_permission": {
        "to\_cloud\_permission\_id": 0,
        "to\_permission\_name": "string",
        "to\_permission\_type": "system"
      }
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text that may return different text depending on the language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
