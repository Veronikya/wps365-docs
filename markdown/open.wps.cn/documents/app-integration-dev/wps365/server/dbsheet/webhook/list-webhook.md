原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/webhook/list-webhook

# Query All Hook Subscribe

## Request Description

| **Request Address** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/hooks](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/hooks)** |
| --- | --- |
| **Request Method** | GET |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage multidimensional tables (user authorization) `kso.dbsheet.readwrite`Manage multidimensional tables (application authorization) `kso.dbsheet.readwrite` |

## Request HeaderHeader)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Formats of Dates, etc.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see details["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, format as:`Bearer {access_token}` |

## Path ParameterPath)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |

## Query ParametersQuery)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| with\_detail | bool | No | Return hook Rule Details, Default false |

## Request Address Example

```
[GET] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/hooks?with_detail=true

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| hooks | object | Subscribed hook List |
| ∟ key | string | hook id |
| ∟ value | object | Hook Details |
| ∟ ∟ callback\_url | string | Callback URL |
| ∟ ∟ file\_id | string | Files id |
| ∟ ∟ hook\_id | string | hook id |
| ∟ ∟ user\_id | string | Initiate hook User |
| ∟ ∟ detail | object | [Subscription Rules Details](/app-integration-dev/wps365/server/dbsheet/webhook/create-webhook.html#hook-Subscription Rules Details)(Only When `with_detail=true` When returning) |
| ∟ ∟ ∟ command | string | Subscribe Command |
| ∟ ∟ ∟ data | object | Subscription rules, refer to different rule descriptions |

## Response Body Example

```
{
  "hooks": {
    "hook_id123": {
      "callback_url": "https://example.com/hook",
      "file_id": "abcdefg",
      "hook_id": "hook_id123",
      "user_id": "user_001",
      "detail": {
        "command": "create_record",
        "data": {
          "sheet_id": 1001
        }
      }
    }
  }
}

```
