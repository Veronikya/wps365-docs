原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/clear-files

# Empty Recycle Bin Files

Empty Recycle Bin Files

**Label**:`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/deleted_files/clear> |
| **HTTP Method** | `POST` |
| **Interface Description** | Empty Recycle Bin Files |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirements** | Query and Manage Recycle Bin(App authorization) `kso.deleted_file.readwrite`Query and Manage Recycle Bin(User Authorization) `kso.deleted_file.readwrite` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| drive\_id | `string` | No | - |

## Request Body Example

```
{
  "drive\_id": "string"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Batch Task Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information by different languages or regions. |

## Response Body Example

```
{
  "data": {
    "task\_id": "string"
  },
  "code": 0,
  "msg": "string"
}

```
