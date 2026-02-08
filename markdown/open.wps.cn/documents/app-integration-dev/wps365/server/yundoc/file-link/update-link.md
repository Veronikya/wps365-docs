原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/update-link

# Modify Share Link Properties

Modify Share Link Properties

**Label**:`@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/links/{link\_id}/update](https://openapi.wps.cn/v7/links/%7Blink_id%7D/update) |
| **HTTP Method** | `POST` |
| **API Description** | Modify Share Link Properties |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | Query and Manage File Sharing(App authorization) `kso.file_link.readwrite`Query and Manage File Sharing(User Authorization) `kso.file_link.readwrite` |

## Path Parameters (Path)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| link\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| opts | `object` | No | Link Settings |
| role\_id | `string` | No | Permission Role |
| scope | `string` | No | Link Permission Range,anyonePublic Only,login\_usersPrivate Only枚举值：anyonecompanyusers |

## Request Body Example

```
{
  "opts": {
    "allow\_perm\_apply": true,
    "check\_code": "string",
    "close\_after\_expire": true,
    "expire\_period": 0,
    "expire\_time": 0
  },
  "role\_id": "string",
  "scope": "anyone"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information depending on the language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
