原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/remove-subjects

# Batch Delete Members

**Label**:`PivotTable`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/subjects/batch\_remove](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/subjects/batch_remove) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Pivot Tables(App authorization) `kso.dbsheet.readwrite`Manage Pivot Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| subjects | `array[object]` | Yes | List of Individuals to Delete |

## Request Body Example

```
{
  "subjects": [
    {
      "company\_id": "string",
      "subject\_avatar": "string",
      "subject\_id": "string",
      "subject\_name": "string",
      "subject\_type": "user"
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
| msg | `string` | Human-readable text that may return different text information depending on the language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
