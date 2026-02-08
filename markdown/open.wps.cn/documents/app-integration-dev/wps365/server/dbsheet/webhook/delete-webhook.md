原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/webhook/delete-webhook

# Cancel Hook Subscribe

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/hooks/{hook\_id}/delete](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/hooks/%7Bhook_id%7D/delete)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirement** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see[Signature Method](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| hook\_id | string | To be canceled hook id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/hooks/{hook_id}/delete

```

## Request Body (Body)

```
{
  "file_id": "abcdefg",
  "hook_id": "hook_id123"
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| deleted | bool | Whether canceled successfully hook.true Indicates Success |

## Response Body Example

```
{
  "deleted": true
}

```
