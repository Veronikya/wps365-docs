原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/batch-delete-files-folders

# Batch Delete Files(Folder)

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/batch\_delete](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/batch_delete) |
| **HTTP Method** | `POST` |
| **Interface Description** | Batch Delete Files(Folder) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limit Policy** | None |
| **Permission Requirements** | Query and Manage Files(App authorization) `kso.file.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| file\_ids | `array[string]` | Yes | - |

## Request Body Example

```
{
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
| msg | `string` | Human-readable text information, may be returned in different text depending on language or region. |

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
