原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-permission/delete-role

# Delete Document Permission Role

**Label**:`File Permission Role`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/roles/{role\_id}/delete](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/roles/%7Brole_id%7D/delete) |
| **HTTP Method** | `POST` |
| **API Description** | The permission role of the document to be deleted may be referenced by authorization, and it is necessary to specify how the existing authorization will be handled after deletion. Currently, replacement and deletion are supported. |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Policy** | None |
| **Permission Requirements** | Query and Manage File Permissions(App authorization) `kso.file_permission.readwrite`Query and Manage File Permissions(User Authorization) `kso.file_permission.readwrite` |

## Path Parameters (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes | drive\_idIndicating Diskid, Refer todrive.list\_drivesAPI Returnsdata.items[?].id | - |
| role\_id | `string` | Yes | role\_idIndicating Permission Roleid,Referencelist\_rolesAPI Returnsdata.imems[?].id | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| policy | `string` | No | Delete Policy枚举值：removereplace |
| replace\_role\_id | `string` | No | Permission Role. Supports View Only/View/Comment/Edit/Manage (Corresponding API Parameter: Viewviewable(Public Network), View Onlyview\_only, Editeditable, Commentcommentable, Managemanageable, Shareshareable(Private Cloud), Deny Accessprohibited(Private Cloud)) and Custom Permission Role (Please obtain the custom permission role through the permission role listv7\_list\_drive\_rolesGetrole\_id;) |

## Request Body Example

```
{
  "policy": "remove",
  "replace\_role\_id": "string"
}

```

## Response Body(Response)

**HTTPStatus Codes:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| code | `integer` | - |
| msg | `string` | Human-readable text message that may return different textual information depending on the language or region. |

## Response Body Example

```
{
  "code": 0,
  "msg": "string"
}

```
