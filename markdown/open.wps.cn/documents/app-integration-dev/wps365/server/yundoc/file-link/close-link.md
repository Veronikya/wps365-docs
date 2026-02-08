原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/close-link

# Close File Sharing

Disable Share Link

**Label**:`@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/close\_link](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/close_link) |
| **HTTP Method** | `POST` |
| **API Description** | Cancel File Sharing |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File Sharing(App authorization) `kso.file_link.readwrite`Query and Manage File Sharing(User Authorization) `kso.file_link.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| mode | `string` | No | Cancel Share Mode, pause|delete(Pause Share|Delete Share),Defaultpause(Pause Share)枚举值：pausedelete |

## Request Body Example

```
{
  "mode": "pause"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text message, which may return different text information depending on language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
