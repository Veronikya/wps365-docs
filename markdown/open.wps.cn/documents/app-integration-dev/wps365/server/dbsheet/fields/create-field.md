原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/fields/create-field

# Create Field

## Request Description

| **Request URL** | **[https://openapi.wps.cn/v7/coop/dbsheet/{file\_id}/sheets/{sheet\_id}/fields](https://openapi.wps.cn/v7/coop/dbsheet/%7Bfile_id%7D/sheets/%7Bsheet_id%7D/fields)** |
| --- | --- |
| **Request Method** | POST |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Requirements** | Manage Multidimensional Tables (User Authorization) `kso.dbsheet.readwrite`Manage Multidimensional Tables (App Authorization) `kso.dbsheet.readwrite` |

## Request Header (Header)

| **Header Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| Content-Type | string | Yes | Use:`application/json` |
| X-Kso-Date | string | Yes | RFC1123 Date format, e.g.: `Wed, 23 Jan 2013 06:43:08 GMT` |
| X-Kso-Authorization | string | Yes | KSO-1 Signature Value, see["Signature Method"](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| Authorization | string | Yes | Authorization Credential, formatted as:`Bearer {access_token}` |

## Path Parameter (Path)

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| file\_id | string | Files id |
| sheet\_id | integer | Data Table id |

## Request Body (Body)

| **Name** | **Parameter Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| fields | array[object] | Yes | Data Table Fields, see[Multidimensional Table Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| prefer\_id | boolean | No | Use Field id Instead of Field Name to Identify Field, Default is false. For true Hour Lookup Type linkField and lookupField Fields Need to be Passed id |

## Request URL Example

```
[POST] https://openapi.wps.cn/v7/coop/dbsheet/{file_id}/sheets/{sheet_id}/fields

```

## Request Body Example

```
{
  "fields": [
    {
      "name": "日期",
      "type": "Date",
      "data": {
        "number\_format": "yyyy\"年\"m\"月\"d\"日\";@",
        "default\_value\_type": "Normal",
        "default\_value": "2024/11/23"
      }
    },
    {
      "name": "日期",
      "type": "Date",
      "data": {
        "number\_format": "yyyy/mm/dd",
        "default\_value\_type": "RecordCreateTime"
      }
    },
    {
      "name": "Hour间",
      "type": "Time",
      "data": {
        "number\_format": "hh:mm:ss;@"
      }
    },
    {
      "name": "数字",
      "type": "Number",
      "data": {
        "number\_format": "0\_ "
      }
    },
    {
      "name": "货币",
      "type": "Currency",
      "data": {
        "number\_format": "$#,##0.000\_ "
      }
    },
    {
      "name": "多行文本",
      "type": "MultiLineText",
      "data": {
        "unique\_value": false
      }
    },
    {
      "name": "百分比",
      "type": "Percentage",
      "data": {
        "number\_format": "0.00%"
      }
    },
    {
      "name": "身份证",
      "type": "Id",
      "data": {
        "unique\_value": true
      }
    },
    {
      "name": "电话",
      "type": "Phone",
      "data": {
        "unique\_value": false
      }
    },
    {
      "name": "最后修改者",
      "type": "LastModifiedBy",
      "data": {
        "watch\_all": true
      }
    },
    {
      "name": "最后修改Hour间",
      "type": "LastModifiedTime",
      "data": {
        "number\_format": "hh:mm:ss;@",
        "watch\_all": true
      }
    },
    {
      "name": "公式",
      "type": "Formula",
      "data": {
        "formula": "=[数字]+[货币]",
        "number\_format": "0\_ "
      }
    },
    {
      "name": "编号",
      "type": "AutoNumber",
      "data": {
        "number\_format": "000000"
      }
    },
    {
      "name": "创建Hour间",
      "type": "CreatedTime",
      "data": {
        "number\_format": "yyyy-mm-dd hh:mm;@"
      }
    },
    {
      "name": "超链接",
      "type": "Url",
      "data": {
        "display\_text": "点击访问"
      }
    },
    {
      "name": "单选项",
      "type": "SingleSelect",
      "data": {
        "allow\_add\_item\_while\_inputting": true,
        "items": [
          {
            "value": "选项1",
            "id": "1"
          },
          {
            "value": "选项2",
            "id": "2"
          }
        ]
      }
    },
    {
      "name": "多选项",
      "type": "MultipleSelect",
      "data": {
        "allow\_add\_item\_while\_inputting": false,
        "items": [
          {
            "value": "多选选项1",
            "id": "1"
          },
          {
            "value": "多选选项2",
            "id": "2"
          }
        ]
      }
    },
    {
      "name": "等级",
      "type": "Rating",
      "data": {
        "max": 5
      }
    },
    {
      "name": "联系人",
      "type": "Contact",
      "data": {
        "default\_value\_type": "RecordCreator",
        "notice\_new\_contact": true
      }
    },
    {
      "name": "联系人-指定人",
      "type": "Contact",
      "data": {
        "default\_value\_type": "Normal",
        "default\_value": "281653414",
        "multiple\_contacts": true
      }
    },
    {
      "name": "附件",
      "type": "Attachment",
      "data": {
        "only\_upload\_by\_camera": false
      }
    },
    {
      "name": "地址",
      "type": "Address",
      "data": {
        "address\_level": 3,
        "detailed\_address": true,
        "preset\_address": {
          "detail": "预设地址详情",
          "districts": [
            "广东省",
            "珠海市",
            "香洲区"
          ]
        }
      }
    },
    {
      "name": "富文本",
      "type": "Note"
    },
    {
      "name": "复选框",
      "type": "Checkbox"
    },
    {
      "name": "进度",
      "type": "Complete"
    },
    {
      "name": "邮箱",
      "type": "Email"
    },
    {
      "name": "创建人",
      "type": "CreatedBy"
    }
  ],
  "prefer\_id": false
}

```

## Response Body

| **Name** | **Parameter Type** | **Description** |
| --- | --- | --- |
| code | integer | Response Code. Non- 0 Indicates Failure, Refer to["Status Code Description"](/documents/app-integration-dev/wps365/server/api-description/errorcode) |
| msg | string | Response Message |
| data | object | Response Data |
| ∟ fields | array[object] | Data Table Fields, see[Multidimensional Table Parameter Description](/documents/app-integration-dev/wps365/server/dbsheet/parameters-description) |
| more | object | More Error Information |

## Response Body Example

```
{
  "code": 0,
  "msg": "",
  "data": {
    "fields": [
      {
        "name": "日期",
        "type": "Date",
        "id": "P",
        "data": {
          "default\_value": "2024/11/23",
          "default\_value\_type": "Normal",
          "number\_format": "yyyy\"年\"m\"月\"d\"日\";@"
        }
      },
      {
        "name": "日期2",
        "type": "Date",
        "id": "Q",
        "data": {
          "default\_value": "",
          "default\_value\_type": "Normal",
          "number\_format": "yyyy/mm/dd"
        }
      },
      {
        "name": "Hour间",
        "type": "Time",
        "id": "R",
        "data": {
          "number\_format": "hh:mm:ss;@"
        }
      },
      {
        "name": "数字",
        "type": "Number",
        "id": "S",
        "data": {
          "number\_format": "0\_ "
        }
      },
      {
        "name": "货币",
        "type": "Currency",
        "id": "T",
        "data": {
          "number\_format": "$#,##0.000\_ "
        }
      },
      {
        "name": "多行文本",
        "type": "MultiLineText",
        "id": "U",
        "data": {
          "unique\_value": false
        }
      },
      {
        "name": "百分比",
        "type": "Percentage",
        "id": "V",
        "data": {
          "number\_format": "0.00%"
        }
      },
      {
        "name": "身份证",
        "type": "ID",
        "id": "W",
        "data": {
          "unique\_value": false
        }
      },
      {
        "name": "电话",
        "type": "Phone",
        "id": "X",
        "data": {
          "unique\_value": false
        }
      },
      {
        "name": "最后修改者",
        "type": "LastModifiedBy",
        "id": "Y",
        "data": {
          "watch\_all": true
        }
      },
      {
        "name": "最后修改Hour间",
        "type": "LastModifiedTime",
        "id": "Z",
        "data": {
          "number\_format": "hh:mm:ss;@",
          "watch\_all": true
        }
      },
      {
        "name": "公式",
        "type": "Formula",
        "id": "a",
        "data": {
          "formula": "=[数字]+[货币]",
          "number\_format": "0\_ ",
          "value\_type": ""
        }
      },
      {
        "name": "编号",
        "type": "AutoNumber",
        "id": "b",
        "data": {
          "number\_format": "000000"
        }
      },
      {
        "name": "创建Hour间",
        "type": "CreatedTime",
        "id": "c",
        "data": {
          "number\_format": "yyyy-mm-dd hh:mm;@"
        }
      },
      {
        "name": "超链接",
        "type": "Url",
        "id": "d",
        "data": {
          "display\_text": "点击访问"
        }
      },
      {
        "name": "单选项",
        "type": "SingleSelect",
        "id": "e",
        "data": {
          "allow\_add\_item\_while\_inputting": true,
          "items": [
            {
              "color": 4283466178,
              "id": "G",
              "value": "选项1"
            },
            {
              "color": 4281378020,
              "id": "H",
              "value": "选项2"
            }
          ]
        }
      },
      {
        "name": "多选项",
        "type": "MultipleSelect",
        "id": "f",
        "data": {
          "allow\_add\_item\_while\_inputting": true,
          "items": [
            {
              "color": 4283466178,
              "id": "I",
              "value": "多选选项1"
            },
            {
              "color": 4281378020,
              "id": "J",
              "value": "多选选项2"
            }
          ]
        }
      },
      {
        "name": "等级",
        "type": "Rating",
        "id": "g",
        "data": {
          "max": 5
        }
      },
      {
        "name": "联系人",
        "type": "Contact",
        "id": "h",
        "data": {
          "default\_value": "",
          "default\_value\_type": "Normal",
          "multiple\_contacts": false,
          "notice\_new\_contact": false,
          "support\_multi": false
        }
      },
      {
        "name": "联系人-指定人",
        "type": "Contact",
        "id": "i",
        "data": {
          "default\_value": "",
          "default\_value\_type": "Normal",
          "multiple\_contacts": true,
          "notice\_new\_contact": false,
          "support\_multi": true
        }
      },
      {
        "name": "附件",
        "type": "Attachment",
        "id": "j",
        "data": {
          "only\_upload\_by\_camera": false
        }
      },
      {
        "name": "地址",
        "type": "Address",
        "id": "k",
        "data": {
          "address\_level": 3,
          "detailed\_address": true
        }
      },
      {
        "name": "富文本",
        "type": "Note",
        "id": "l",
        "data": null
      },
      {
        "name": "复选框",
        "type": "Checkbox",
        "id": "m",
        "data": null
      },
      {
        "name": "进度",
        "type": "Complete",
        "id": "n",
        "data": null
      },
      {
        "name": "邮箱",
        "type": "Email",
        "id": "o",
        "data": null
      },
      {
        "name": "创建人",
        "type": "CreatedBy",
        "id": "p",
        "data": null
      }
    ]
  }
}

```
