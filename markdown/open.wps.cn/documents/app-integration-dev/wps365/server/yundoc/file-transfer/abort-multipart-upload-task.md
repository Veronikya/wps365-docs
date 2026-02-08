原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/abort-multipart-upload-task

# Abort Chunk Upload Task

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/multipart\_upload\_tasks/{upload\_id}/abort](https://openapi.wps.cn/v7/multipart_upload_tasks/%7Bupload_id%7D/abort) |
| **HTTP Method** | `POST` |
| **Interface Description** | Cancel Chunk Upload Task |
| **Signing Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Throttling Policy** | None |
| **Permission Requirement** | Query and Manage Files(App authorization) `kso.file.readwrite`App Identity Management Document(App authorization) `kso.appfile.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| upload\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information based on different languages or regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
