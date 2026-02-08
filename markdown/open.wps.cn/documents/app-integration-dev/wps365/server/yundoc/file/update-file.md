原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/update-file

# Modify File Metadata Information

**Label**:`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/update](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/update) |
| **HTTP Method** | `POST` |
| **Interface Description** | Modify File Metadata Information |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File(App authorization) `kso.file.readwrite`Query and Manage File(User Authorization) `kso.file.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| No dataNo data |

## Request Body Example

```
{
  "ext\_attr": {
    "name": "string",
    "value": "string"
  }
}

```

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
