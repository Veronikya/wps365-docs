原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/id-convert

# ID Convert

WPS Open Platform On 2024 Year 5 Month Launched A New Version Of The Interface, The New Interface Differs In Standards From The Old Interface, With Some Parameter Values Being Different. If An Application Has Already Integrated The Old Platform Interface And Obtained Data, When Integrating The New Interface, It Is Necessary To Perform Compatibility Matching On The Data Obtained From Both Interfaces.
Through This Interface, The Parameters Involved In The Old And New Differences Can Be Converted Into The Corresponding Parameter Values, Facilitating Application Developers In Data Mapping Or Cleaning.

## ID Conversion Interface

Usage Notes:

* When Using This Interface, Ensure That The Application Obtaining Data From Both The Old And New Interfaces Is The Same Application. app\_id.
* This Interface Only Supports Old id Converted To New id, Does Not Support New id Converted To Old id.

Supported Conversion id Types Are As Follows:

| **id\_type Input Parameters** | **Return New Platform id Type** | **Description** |
| --- | --- | --- |
| company\_id | company\_id | Old Platform Enterprise id, Converted To New Platform Enterprise id |
| dept\_id | dept\_id | Old Platform Department id, Converted To New Platform Department id |
| company\_uid | user\_id | Old Platform Enterprise Users id, Converted To New Platform user\_id |
| open\_id | user\_id | Old Platform open\_id, Converted To New Platform user\_id |
| union\_id | user\_id | Old Platform union\_id, Converted To New Platform user\_id |
| group\_id | group\_id | Old Platform Team id, Converted To New Platform Team id |
| file\_id | file\_id | Old platform file/folder id converted to new platform file/folder id |

### Request Description

| **Request URL** | **<https://openapi.wps.cn/v7/id_convert>** |
| --- | --- |
| **Request Method** | POST |
| **Permission Requirements** | None |

### Request Header

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Usage:`application/json` |
| Authorization | string | Yes | Authorization Token, Format:`Bearer {access_token}` |

### Request Body (Body)

| **Name** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id\_type | string[enum] | Yes | id Type `company_id`;`dept_id`;`group_id`;`file_id`;`union_id`;`open_id`;`company_uid` |
| ids | array[string] | Yes | Old Interface Data id Array, Maximum Length 20 |
| company\_id | string | No | Old Interface Data Enterprise IDConversion Company\_uid Is Mandatory. |

### Request URL Example

```
[POST] https://openapi.wps.cn/v7/id_convert

```

### Request body example

```
{
  "id\_type": "company\_uid",
  "ids": [
    "Ao\*\*\*\*\*DE",
    "Bo\*\*\*\*\*DE",
    "Co\*\*\*\*\*DE"
  ],
  "company\_id": "X\*\*\*\*\*E"
}

```

### Response body

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| code | integer | Response code. Non 0 Indicates failure, refer to[Status code description](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| data | object[map] | Response data |
| ∟ src\_id -> dst\_id | key[string] -> value[string] | Key-value pair.key Before conversion id Values `src_id`.value For Converted id Values `dst_id` |

### Response Body Example

```
{
  "data": {
    "Ao\*\*\*\*\*DE": "1\*\*\*\*\*o9",
    "Bo\*\*\*\*\*DE": "2\*\*\*\*\*o9",
    "Co\*\*\*\*\*DE": "3\*\*\*\*\*o9"
  },
  "code": 0
}

```
