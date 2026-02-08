原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/sheets/batch-create-sheet

# Batch Create Sheets

**Label**:`Multidimensional Table`

## Request Description

| Field | Values |
| --- | --- |
| **Request URL** | [https://openapi.wps.cn/v7/dbsheet/{file\_id}/sheets/batch\_create](https://openapi.wps.cn/v7/dbsheet/%7Bfile_id%7D/sheets/batch_create) |
| **HTTP Method** | `POST` |
| **Interface Description** | None |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Requirement** | Manage Multidimensional Tables(App authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables(User Authorization) `kso.dbsheet.readwrite` |

## Path Parameter (Path)

| Attribute Name | Type | Required | Description | Optional Values |
| --- | --- | --- | --- | --- |
| file\_id | `string` | Yes | Files ID | - |

## Request Body(Body)

**Request Body Format:** `application/json`

| 属性名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| No dataNo data |

## Request Body Example

```
{
  "sheets": [
    {
      "fields": [
        {
          "default\_value": "string",
          "default\_value\_type": "string",
          "number\_format": "string",
          "id": "string",
          "name": "string",
          "type": "string"
        }
      ],
      "name": "string",
      "position": {
        "after\_sheet\_id": 0,
        "before\_sheet\_id": 0
      },
      "views": [
        {
          "id": "string",
          "name": "string",
          "records\_count": 0,
          "type": "string"
        }
      ]
    }
  ]
}

```

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Body Format:** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| No dataNo data |

## Response Body Example

```
{
  "data": {
    "sheets": [
      {
        "fields": [
          {
            "default\_value": "string",
            "default\_value\_type": "string",
            "number\_format": "string",
            "id": "string",
            "name": "string",
            "type": "string"
          }
        ],
        "id": 0,
        "name": "string",
        "primary\_field\_id": "string",
        "views": [
          {
            "id": "string",
            "name": "string",
            "records\_count": 0,
            "type": "string"
          }
        ]
      }
    ]
  },
  "code": 0,
  "msg": "string"
}

```
