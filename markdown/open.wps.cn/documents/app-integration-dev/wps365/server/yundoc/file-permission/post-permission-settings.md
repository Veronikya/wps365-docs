原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/post-permission-settings

# Set File Permission Configuration Items

**Label**;`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/files/{file\_id}/permission\_settings](https://openapi.wps.cn/v7/files/%7Bfile_id%7D/permission_settings) |
| **HTTP Method** | `POST` |
| **Interface Description** | Set Special Configuration Items for File Permissions |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | file\_idIndicates Fileid,Referencedrive.v7\_list\_filesInterface Returndata.items[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| settings | `array[object]` | Yes | - |

## Request Body Example

```
{
  "settings": [
    {
      "key": "allow\_guest\_create\_upload",
      "value": "string"
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable Text Information, May Be Returned Differently Depending on Language or Region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
