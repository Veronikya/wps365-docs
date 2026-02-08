原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/query-ai-search-drive-status

# Query DriveAISearch Status

**Label**;`File Intelligent Search`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | <https://openapi.wps.cn/v7/files/ai_search/query_drive_status> |
| **HTTP Method** | `POST` |
| **API Description** | Used to obtain the overall inventory status of the team after enabling intelligent search |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate-Limiting Strategy** | None |
| **Permission Requirements** | Search Files(App authorization) `kso.file.search`Search Files(User Authorization) `kso.file_search.readwrite`Search Files(User Authorization) `kso.file.search` |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| drive\_ids | `array[string]` | No | Drive to Query |
| mode | `string` | No | Operation Business: Document Librarydrive(Default)My Cloud DocumentsprivateMy DevicestempShared ListshareRecent Listroaming枚举值：driveprivatetempshareroamingfile |
| scene | `string` | No | Scenario:ai\_qa(aiQ&A).ai\_graphic(Graph)枚举值：ai\_searchai\_qaai\_graphicai\_public\_knowledgeall |

## Request Body Example

```
{
  "drive\_ids": [
    "string"
  ],
  "mode": "drive",
  "scene": "ai\_search"
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名右三角展开子列表 | 类型 | 描述 |
| --- | --- | --- |
| data | `object` | Return Data for Team Overall Inventory Status |
| code | `integer` | - |
| msg | `string` | Human-readable text information that may return different text information depending on language or region. |

## Response Body Example

```
{
  "data": {
    "failed\_cnt": 0,
    "not\_support\_cnt": 0,
    "succ\_cnt": 0,
    "to\_update\_cnt": 0,
    "updating\_cnt": 0
  },
  "code": 0,
  "msg": "string"
}

```
