原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/webhook/create-webhook

# Create Subscription

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/hooks/create](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/hooks/create)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage multidimensional tables (User Authorization) `kso.dbsheet.readwrite`Manage multidimensional tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header )

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date Format, Example: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, See["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Token, Format As:`Bearer {access_token}` |

## Path Parameter (Path )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/hooks/create

```

## Request Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| command | string | hook Subscription Command, Optional Values:`create_record`:Add Record in Data Table,`update_sheet`:Modify Record in Data Table,`remove_record`:Delete Record in Data Table,`update_records_parent`:Parent-Child Record Changes in Data Table |
| data | object | hook Subscription Rule, Based On `command` Select Specific Rule. See [Hook Subscription Rule Details](#hook-Subscription Rule Details) |
| callback\_url | string | Callback URLUsed To Receive hook Triggered Notifications. This Endpoint Should Accept JSON Formatted POST Request |

## Hook Subscription Rule Details

### Add Record in Data Table (HookRuleCreateRecord )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| sheet\_id | int64 | Data Table id |

### Modify Record in Data Table (HookRuleUpdateSheet )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| sheet\_id | int64 | Data Table id |
| include\_formula\_result\_change | bool | Monitor Formula Result Changes, Default is `false`(Do Not Monitor Formula Result Changes) |
| skip\_after\_match\_create\_and\_fill | bool | Avoid Duplicate Triggers When Creating or Modifying Records, Default is `false`(Still Trigger) |

### Delete Record in Data Table (HookRuleRemoveRecord )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| sheet\_id | int64 | Data Table id |
| record\_ids | array[string] | Monitored Deleted Record idTo listen for all record deletions, pass an empty array. |

### Change in parent-child relationship within the table (HookRuleRecordParent )

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| sheet\_id | int64 | Data Table id |
| record\_ids | array[string] | Record with monitored parent-child relationship change idTo listen for all records, pass an empty array. |

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| hook\_id | string | Created hook Corresponding hook id |

## Response Body Example

```
{
  "hook\_id": "abc123"
}

```
