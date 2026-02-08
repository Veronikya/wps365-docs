原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-link/open-drive-link

# Disk Sharing Enabled

**Label** `@string/public_file`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/open\_link](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/open_link) |
| **HTTP Method** | `POST` |
| **API Description** | Applicable to public cloud, enable file disk sharing |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Manage Disk Drive(App authorization) `kso.drive.readwrite`Manage Disk Drive(User Authorization) `kso.drive.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| opts | `object` | No | Link Options |
| role\_id | `string` | Yes | Permission Roles |
| scope | `string` | Yes | Link Permission Scope, anyone:Everyone,company:Enterprise Only, users:Specific Users.anyonePublic Network Support Only,login\_usersPrivate Deployment Support Only枚举值：anyonelogin\_userscompanyusers |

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
| msg | `string` | Human-readable text information, which may return different text information based on language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
