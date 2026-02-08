原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/delete-file

# Delete

**Label**:`Files`

## Request Instructions

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/delete](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/delete) |
| **HTTP Method** | `POST` |
| **API Description** | Delete |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage Files(App authorization) `kso.file.readwrite`Application Identity Management Document(App authorization) `kso.appfile.readwrite`Query and Manage Files(User Authorization) `kso.file.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
