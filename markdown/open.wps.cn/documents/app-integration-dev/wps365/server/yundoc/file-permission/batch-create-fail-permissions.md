原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/batch-create-fail-permissions

# Batch Authorization (Single File)

**Label**:`File permissions`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/permissions/batch\_create](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/permissions/batch_create) |
| **HTTP Method** | `POST` |
| **API Description** | Batch create file permission items. If the authorization subject already exists, the corresponding permission roles will be updated. |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirement** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Request Headers (Headers)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| X-Kso-Id-Type | `string` | No | Type \* **internal** - Internal \* **external** - External | `internal`, `external` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idRepresent DriveidRefer todrive.v7\_list\_drivesInterface Return ofdata.items[?].id | - |
| file\_id | `string` | Yes | file\_idRepresent Fileid,Referencedrive.v7\_list\_filesInterface Return ofdata.items[?].idSupport Passing0Represent the Root Directory of the Drive | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| notify\_subject\_user | `boolean` | No | Notify Authorized User After Authorization, Default to Notify |
| overwrite | `boolean` | No | Override Sub-files or Not |
| role\_id | `string` | Yes | Permission Roles. Support View Only/View/Comment/Edit/Manage (Corresponding API Parameter: Viewviewable(Public)View Onlyview\_onlyEditeditableCommentcommentableManagemanageableShareshareable(Private Cloud)Access Deniedprohibited(Private Cloud)) and Custom Permission Roles (For Custom Permission Roles, Please Obtain Permission Role Listv7\_list\_drive\_rolesGetrole\_id;) |
| subjects | `array[object]` | Yes | Authorization Subject List |

## Request Body Example

```
{
  "notify\_subject\_user": true,
  "overwrite": true,
  "role\_id": "string",
  "subjects": [
    {
      "member\_tag": "string",
      "subject\_id": "string",
      "subject\_type": "company"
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
| msg | `string` | Human-readable text that may return different text information according to different languages or regions. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
