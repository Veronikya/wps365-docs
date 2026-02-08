原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/teams-doclib/create-doclib

# Create Team Document Library

**Label**Please provide the Chinese text that you need translated into English.`Document Library`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | <https://openapi.wps.cn/v7/doclib/create> |
| **HTTP Method** | `POST` |
| **Interface Description** | Create Document Library(Team Space) |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Request** | Query and Manage Document Library(App authorization) `kso.doclib.readwrite`Query and Manage Document Library(User Authorization) `kso.doclib.readwrite` |

## Request Header (Headers)

| Property Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| apply\_reason | `string` | No | Reason for Applying for Document Library |
| dept\_id | `string` | No | Set Type to Department Team and DepartmentId |
| members | `array[object]` | No | Document Library Member List |
| name | `string` | Yes | Document Library Name |

## Sample Request Body

```
{
  "apply\_reason": "string",
  "dept\_id": "string",
  "members": [
    {
      "about": "string",
      "item\_id": "string",
      "item\_type": "normal",
      "nickname": "string",
      "role": "readonly"
    }
  ],
  "name": "string"
}

```

## Response Body(Response)

**HTTPStatus Code** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Create Document Library Response Body |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Information By Language Or Region. |

## Response Body Example

```
{
  "data": {
    "approval\_id": "string",
    "drive": {
      "allotee\_id": "string",
      "allotee\_type": "user",
      "company\_id": "string",
      "created\_by": {
        "avatar": "string",
        "company\_id": "string",
        "id": "string",
        "name": "string",
        "type": "user"
      },
      "ctime": 0,
      "description": "string",
      "ext\_attrs": [
        {
          "name": "string",
          "value": "string"
        }
      ],
      "id": "string",
      "mtime": 0,
      "name": "string",
      "quota": {
        "deleted": 0,
        "remaining": 0,
        "total": 0,
        "used": 0
      },
      "source": "string",
      "status": "inuse"
    },
    "group": {
      "avatar": "string",
      "company\_id": "string",
      "creator\_id": "string",
      "ctime": 0,
      "dept\_id": "string",
      "description": "string",
      "id": "string",
      "mail": "string",
      "member\_total": 0,
      "mtime": 0,
      "name": "string",
      "owner\_id": "string",
      "source": "string",
      "status": "enable",
      "type": "normal"
    },
    "pinned": true,
    "user\_role": "readonly"
  },
  "code": 0,
  "msg": "string"
}

```
