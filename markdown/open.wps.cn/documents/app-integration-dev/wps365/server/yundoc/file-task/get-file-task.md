原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-task/get-file-task

# Get Asynchronous Task Information

Get Asynchronous Task Information

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drive\_tasks/{task\_id}/meta](https://openapi.wps.cn/v7/drive_tasks/%7Btask_id%7D/meta) |
| **HTTP Method** | `GET` |
| **API Description** | Get Asynchronous Task Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Required** | Query and Manage Files(App authorization) `kso.file.readwrite`Query Files(App authorization) `kso.file.read`Query and Manage Files(User Authorization) `kso.file.readwrite`Query Files(User Authorization) `kso.file.read` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| task\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Asynchronous Task Information Returns Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, Which May Vary by Language or Region |

## Response Body Example

```
{
  "data": {
    "done": 0,
    "failed": 0,
    "status": "string",
    "total": 0
  },
  "code": 0,
  "msg": "string"
}

```
