原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/content-permission/update-permission

# Update Custom Role

**Label**:`Multi-Dimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/content\_permissions/batch\_modify/async\_tasks/create](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/content_permissions/batch_modify/async_tasks/create) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | Manage Multi-Dimensional Table(App authorization) `kso.dbsheet.readwrite`Manage Multi-Dimensional Table(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| No dataNo data |

## Request body example

```
{
  "cloud\_permission\_id": 0,
  "content\_permission\_name": "string",
  "permission\_data": [
    {
      "edit\_sheet\_config": {
        "field\_filter": [
          "string"
        ],
        "is\_add\_record": true,
        "is\_all\_field": true,
        "is\_all\_record": true,
        "is\_remove\_record": true,
        "record\_filter": {
          "criteria": [
            {
              "field": "string",
              "operator": "string",
              "values": [
                "string"
              ]
            }
          ],
          "mode": "string"
        }
      },
      "record\_config\_type": "string",
      "sheet\_id": 0,
      "sheet\_permission\_type": "string",
      "viewed\_sheet\_config": {
        "field\_filter": [
          "string"
        ],
        "is\_all\_field": true,
        "is\_all\_record": true,
        "record\_filter": {}
      }
    }
  ]
}

```

## Response body(Response)

**HTTPStatus code:** `200`  

**Response body format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable text information, which may return different text information depending on the language or region. |

## Response body example

```
{
  "data": {
    "task\_id": "string",
    "task\_type": {}
  },
  "code": 0,
  "msg": "string"
}

```
