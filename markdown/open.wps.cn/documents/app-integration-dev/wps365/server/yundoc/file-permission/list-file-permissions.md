原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/list-file-permissions

# List File Permissions

**Label**:`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/permissions](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/permissions) |
| **HTTP Method** | `GET` |
| **API Description** | List File Permissions |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite`Query File Permissions(User Authorization) `kso.file_permission.read` |

## Request Header (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idRepresents Driveid, Refer Todrive.list\_drivesAPI Responsedata.items[?].id | - |
| file\_id | `string` | Yes | file\_idRepresents Fileid,Referencedrive.list\_fileAPI Responsedata.items[?].id, Supports Transmission0, Represents The Root Directory Of The Drive | - |

## Query Parameter (Query)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| subject\_type | `object` | No | Type Filter | - |
| subject\_ids | `array` | No | Pass in Authorized Entityid | - |
| with\_subject\_tags | `boolean` | No | Private Cloud Applies, Whether to Return Auxiliary Attribute Marking Information of Authorized Object Defaults tofalse | - |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Return Different Text Based on Language or Region. |

## Response Example

```
{
  "data": {
    "has\_custom\_permission": true,
    "items": [
      {
        "id": "string",
        "role\_id": "string",
        "role\_name": "string",
        "member\_tag": "string",
        "subject\_avatar": "string",
        "subject\_id": "string",
        "subject\_name": "string",
        "subject\_tags": [
          "string"
        ],
        "subject\_type": "company"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
