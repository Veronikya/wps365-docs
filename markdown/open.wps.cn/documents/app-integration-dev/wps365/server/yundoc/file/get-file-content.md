原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file/get-file-content

# Content Extraction

**Label**Sorry, there is no text provided to translate. Could you please provide the text you would like to have translated?`Files`

## Request Description

| Field | Values |
| --- | --- |
| **Request Address** | [https://openapi.wps.cn/v7/drives/{drive\_id}/files/{file\_id}/content](https://openapi.wps.cn/v7/drives/%7Bdrive_id%7D/files/%7Bfile_id%7D/content) |
| **HTTP Method** | `GET` |
| **Interface Description** | Content Extraction |
| **Signature Method** | [KSO-1](https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Rate Limiting Strategy** | None |
| **Permission Request** | Query and Manage Files(App authorization) `kso.file.readwrite`Search File(App authorization) `kso.file.read`Query and Manage Files(User Authorization) `kso.file.readwrite`Search File(User Authorization) `kso.file.read` |

## Path Parameter (Path)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| drive\_id | `string` | Yes |  | - |
| file\_id | `string` | Yes |  | - |

## Query Parameters (Query)

| Property Name | Type | Required | Description | Optional Value |
| --- | --- | --- | --- | --- |
| format | `string` | No | Document Content Target Format | `kdc`, `plain`, `markdown` |
| include\_elements | `array` | No | Specify Extract Element. Default Element isparaAll elements will be exported, while additional elements will be selectively exported based on request parameters. | `para`, `table`, `component`, `textbox`, `all` |

## Response Body(Response)

**HTTPStatus Code:** `200`  

**Response Format** `application/json`

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| No dataNo data |

## Response Body Example

```
{
  "data": {
    "doc": {
      "comments": [
        {
          "blocks": [
            {
              "bounding\_box": {
                "x1": 0,
                "x2": 0,
                "y1": 0,
                "y2": 0
              },
              "component": {
                "media\_id": "string",
                "type": "image"
              },
              "id": "string",
              "index": 0,
              "page\_index": 0,
              "para": {
                "prop": {
                  "alignment": "left",
                  "def\_run\_prop": {
                    "bold": true,
                    "color": "string",
                    "font\_ascii": "string",
                    "font\_east\_asia": "string",
                    "size": 0
                  },
                  "list\_string": "string",
                  "outline\_level": 0
                },
                "runs": [
                  {
                    "id": "string",
                    "prop": {
                      "bold": true,
                      "color": "string",
                      "font\_ascii": "string",
                      "font\_east\_asia": "string",
                      "size": 0
                    },
                    "text": "string"
                  }
                ]
              },
              "rotate": 0,
              "table": {
                "rows": [
                  {
                    "cells": [
                      {
                        "blocks": [
                          {}
                        ],
                        "col\_span": 0,
                        "id": "string",
                        "row\_span": 0
                      }
                    ]
                  }
                ]
              },
              "tags": [
                {
                  "name": "string",
                  "value": "string"
                }
              ],
              "textbox": {
                "blocks": [
                  {}
                ]
              },
              "type": "para"
            }
          ],
          "references": [
            {
              "id": "string",
              "type": "run"
            }
          ]
        }
      ],
      "medias": [
        {
          "data": "string",
          "id": "string",
          "url": "string"
        }
      ],
      "prop": {
        "page\_count": 0,
        "page\_props": [
          {
            "dpi": 0,
            "offset\_angle": 0,
            "rotate": 0,
            "size": {
              "height": 0,
              "width": 0
            }
          }
        ]
      },
      "tree": {
        "blocks": [
          {}
        ],
        "children": [
          {}
        ],
        "outline\_level": 0
      }
    },
    "dst\_format": "kdc",
    "markdown": "string",
    "plain": "string",
    "src\_format": "docx",
    "version": "string"
  },
  "code": 0,
  "msg": "string"
}

```
