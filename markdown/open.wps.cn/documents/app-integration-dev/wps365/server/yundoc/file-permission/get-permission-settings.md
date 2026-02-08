原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/get-permission-settings

# Get File Permission Configuration

**Label**:`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/files/{file\_id}/permission\_settings](https://openapi.wps.cn/v7/files/%7Bfile_id%7D/permission_settings) |
| **HTTP Method** | `GET` |
| **API Description** | Get File Permission Configuration |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirement** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | file\_idRepresents Fileid,Referencedrive.v7\_list\_filesAPI Returnsdata.items[?].id | - |

## Query Parameters (Query)

| Attribute Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| keys | `array` | Yes | Permission-related setting enumeration (allow\_guest\_create\_upload : Allow users outside the team to upload) | `allow_guest_create_upload`, `share_entity`, `copy_content_entity`, `save_as_entity`, `upload_entity`, `rename_entity`, `move_entity` |

## Response body(Response)

**HTTPStatus code:** `200`  

**Response body format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | - |
| code | `integer` | - |
| msg | `string` | User-readable text information may return different text based on language or region. |

## Response body example

```
{
  "data": {
    "items": [
      {
        "key": "allow\_guest\_create\_upload",
        "value": "string"
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
