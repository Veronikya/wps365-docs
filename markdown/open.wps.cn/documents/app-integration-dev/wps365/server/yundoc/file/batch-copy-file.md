原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/batch-copy-file

# Batch Copy Files and Folders ()

**Label** : `Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/batch\_copy](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/batch_copy) |
| **HTTP Method** | `POST` |
| **Endpoint Description** | Batch Copy Files and Folders(Folder) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage Files(App authorization) `kso.file.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| dst\_drive\_id | `string` | Yes | - |
| dst\_parent\_id | `string` | Yes | - |
| file\_ids | `array[string]` | Yes | - |

## Request Body Example

```
{
  "dst\_drive\_id": "string",
  "dst\_parent\_id": "string",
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
| msg | `string` | Human Readable Text Message, May Return Different Text Messages Depending on Language or Region. |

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
