原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/recycle-bin-management/batch-delete-second-deleted-files

# Batch File Deletion in Secondary Recycle Bin

Batch File Deletion in Secondary Recycle Bin, Delete Destination From delete\_type Parameter settings, only support specifying as the next level permanent

**Label**Related`Files` `Recycle bin`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/second_deleted_files/batch_delete> |
| **HTTP Method** | `POST` |
| **API Description** | Batch File Deletion in Secondary Recycle Bin, Delete Destination Fromdelete\_typeSettings,Only support specifying as the next levelpermanent |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Recycle Bin Query and Management(App authorization) `kso.deleted_file.readwrite`Recycle Bin Query and Management(User Authorization) `kso.deleted_file.readwrite` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| delete\_type | `string` | No | Specify the target location to be deleted to during the deletion operation枚举值：firstsecondpermanent |
| file\_ids | `array[string]` | Yes | - |

## Request Body Example

```
{
  "delete\_type": "first",
  "file\_ids": [
    "string"
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Batch Task Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information based on different languages or regions. |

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
