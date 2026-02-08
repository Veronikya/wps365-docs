原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/sheets/batch-delete-sheet

# Batch Delete Sheets

**Label**:`Multidimensional Table`

## Request Explanation

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/batch\_delete](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/batch_delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Multidimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| sheets | `array[integer]` | Yes | Data Table ID List |

## Request Body Example

```
{
  "sheets": [
    0
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text message, which may return different messages according to different languages or regions. |

## Response Body Example

```
{
  "data": {
    "sheets": [
      0
    ]
  },
  "code": 0,
  "msg": "string"
}

```
