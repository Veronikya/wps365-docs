原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/dbsheet/parameters-description

# Field/Field Type Description

## General Properties

| Property | Description | Input Value | Sample |
| --- | --- | --- | --- |
| name | Display Name of the Field | string | "Order Number" |
| type | Type of the Field | string | "Date" |
| id | Unique Identifier of the Field | string | "sA" |

id Value Automatically Assigned After Field Creation, Cannot Set Manually.

## 1.Date Date

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Date | Date | number\_format, default\_value\_type, default\_value |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Date Format Configuration | Standard Numeric Format String | "yyyy\"Year\"m\"Month\"d\"Sun\" aaaa hh:mm;@": 2000Year1Month1Sun Monday 11:11 |
| default\_value\_type | Automatically Fill Date | RecordCreateTime Record Creation Time, Normal Specified Date, Will Not Automatically Fill If Not Passed |  |
| default\_value | Automatically Filled Value | If default\_value\_type As Normal Then This Parameter Must Be Passed | "2024/11/23" |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Date",
            "type": "Date",
            "data": {
                "number_format": "yyyy\"Year\"m\"Month\"d\"Sun\";@",
                "default_value_type": "Normal",
                "default_value": "2024/11/23"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Date",
                "type": "Date",
                "id": "S",
                "data": {
                    "default_value": "2024/11/23",
                    "default_value_type": "Normal",
                    "number_format": "yyyy\"Year\"m\"Month\"d\"Sun\";@"
                }
            }
        ]
    }

```

### Value:

string Date String in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Date\":\"2025/11/15\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Date\":\"2025/11/15\"}",
                "id": "f"
            }
        ]
    }

```

## 2.Time Time

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Time | Time | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Time Format Configuration | Standard Numeric Format String | "hh:mm:ss;@":"11:11:11";"[$-409]h:mm:ss AM/PM;@": "04:00:00 PM" |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Time",
            "type": "Time",
            "data": {
                "number_format": "hh:mm:ss;@"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Time",
                "type": "Time",
                "id": "V",
                "data": {
                    "number_format": "hh:mm:ss;@"
                }
            }
        ]
    }

```

### Value:

string Time String in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Time\":\"11:12:15\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Time\":\"11:12:15\"}",
                "id": "g"
            }
        ]
    }

```

## 3.Number Number

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Number | Number | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Numeric Format Configuration | Standard Numeric Format String | "#,##0.000\_ ": 1,234.001 |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Number",
            "type": "Number",
            "data": {
                "number_format": "0_ "
            }
        }
    ],

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Number",
                "type": "Number",
                "id": "W",
                "data": {
                    "number_format": "0_ "
                }
            }
        ]
    }

```

### Value:

int/float Number in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Number\":125}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Number\":125}",
                "id": "h"
            }
        ]
    }

```

## 4.Currency Currency

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Currency | Currency | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Currency Format Configuration | Standard Numeric Format String | "$#,##0.000\_ ": $1,234.001 |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Currency",
            "type": "Currency",
            "data": {
                "number_format": "$#,##0.000_ "
            }
        }
    ],

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Currency",
                "type": "Currency",
                "id": "X",
                "data": {
                    "number_format": "$#,##0.000_ "
                }
            }
        ]
    }

```

### Value:

int/float Currency Value in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Currency\":125}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Currency\":125}",
                "id": "j"
            }
        ]
    }

```

## 5.MultiLineText Multi-line text

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| MultiLineText | Multi-line text | unique\_value |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| unique\_value | Prevent Duplicate Entry Enabled | bool | true |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Multi-line text",
            "type": "MultiLineText",
            "data": {
                "unique_value": false
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Multi-line text",
                "type": "MultiLineText",
                "id": "Y",
                "data": {
                    "unique_value": false
                }
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Multi-line text\":\"some text\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Multi-line text\":\"some text\"}",
                "id": "l"
            }
        ]
    }

```

## 6.Percent Percentage

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Percent | Percentage | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Percentage Format Configuration | Standard Numeric Format String | "0.00%": 12.34% |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Percentage",
            "type": "Percent",
            "data": {
                "number_format": "0.00%"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Percentage",
                "type": "Percent",
                "id": "Ze",
                "data": {
                    "number_format": "0.00%"
                }
            }
        ]
    }

```

### Value:

int/float Percentage Value in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Percentage\":98}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Percentage\":98}",
                "id": "f"
            }
        ]
    }

```

## 7.ID ID Card

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| ID | ID Card | unique\_value |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| unique\_value | Prevent Duplicate Entry Disabled | bool | true |

CreateField Request Sample

```
    "fields": [
        {
            "name": "ID Card",
            "type": "ID",
            "data": {
                "unique_value": true
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "ID Card",
                "type": "ID",
                "id": "T",
                "data": {
                    "unique_value": true
                }
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"ID Card\":\"110101***********9\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"ID Card\":\"110101***********9\"}",
                "id": "g"
            }
        ]
    }

```

## 8.Phone Phone Number

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Phone | Phone Number | unique\_value |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| unique\_value | Prevent Duplicate Entry Disabled | bool | true |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Phone Number",
            "type": "Phone",
            "data": {
                "unique_value": true
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Phone Number",
                "type": "Phone",
                "id": "Ze",
                "data": {
                    "unique_value": true
                }
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Phone Number\":\"138*******0\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Phone Number\":\"138*******0\"}",
                "id": "h"
            }
        ]
    }

```

## 9.LastModifiedBy Last Modifier

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| LastModifiedBy | Last Modifier | watch\_all, watched\_field |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| watch\_all | Monitor All Fields, Defaults to true | bool | true |
| watched\_field | Monitor Specified Field id Array, When watch\_all=false Must Fill | []string | ["FV","GB"] |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Last Modifier",
            "type": "LastModifiedBy",
            "data": {
                "watch_all": true
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Last Modifier",
                "type": "LastModifiedBy",
                "id": "U",
                "data": {
                    "watch_all": true
                }
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

This Is an Automatic Field, No Manual Entry Supported

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Last Modifier\":\"Zhang San\"}",
                "id": "h"
            }
        ]
    }

```

## 10.LastModifiedTime Last Modify Time

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| LastModifiedTime | Last Modify Time | watch\_all, watched\_field, number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| watch\_all | Monitor All Fields, Defaults to true | bool | true |
| watched\_field | Monitor Specified Field id Array, When watch\_all=false Must Fill | []string | ["FV","GB"] |
| number\_format | Time Format Configuration | Standard Numeric Format String | "[$-409]h:mm:ss AM/PM;@": 2:30:00 PM |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Last Modify Time",
            "type": "LastModifiedTime",
            "data": {
                "watch_all": true
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Last Modify Time",
                "type": "LastModifiedTime",
                "id": "U",
                "data": {
                    "watch_all": true,
                    "number_format": "yyyy/m/d hh:mm:ss;@"
                }
            }
        ]
    }

```

### Value:

string Time String in Defined Format

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Last Modify Time\":\"2024/12/10 10:10:10\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Last Modify Time\":\"2024/12/10 10:10:10\"}",
                "id": "h"
            }
        ]
    }

```

## 11.Formula Equation

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Formula | Equation | formula, number\_format | value\_type |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| formula | Equation | Formula String | "=[Single Item Profit]\*[Quantity]" |
| number\_format | Numeric Format Configuration | Standard Numeric Format String | "0.00%": 12.34% |
| value\_type | Formula Result Type | Fvt\_number/Fvt\_Text... | formula=[Multi-line text]: value\_type=Fvt\_Text |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Equation",
            "type": "Formula",
            "data": {
                "formula": "=[Single Item Profit]*[Quantity]",
                "number_format": "0.00%",
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Equation",
                "type": "Formula",
                "id": "Hj",
                "data": {
                    "formula": "=[Single Item Profit]*[Quantity]",
                    "number_format": "0.00%",
                    "value_type": "Fvt_number"
                }
            }
        ]
    }

```

### Value:

string/int/float... Formula results that meet the definition format. Specific categories can use the return values in value\_type Come to Judge

CreateRecord Request Sample

This Is an Automatic Field, No Manual Entry Supported

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Equation\":125}",
                "id": "h"
            }
        ]
    }

```

## 12.AutoNumber Bullets & Numbering

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| AutoNumber | Bullets & Numbering | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Numeric Format Configuration | Standard Numeric Format String | "000000": 000001 |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Bullets & Numbering",
            "type": "AutoNumber",
            "data": {
                "number_format": "000000"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Bullets & Numbering",
                "type": "AutoNumber",
                "id": "Hj",
                "data": {
                    "number_format": "000000"
                }
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

This Is an Automatic Field, No Manual Entry Supported

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Bullets & Numbering\":\"000001\"}",
                "id": "h"
            }
        ]
    }

```

## 13.CreatedTime Time Created

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| CreatedTime | Time Created | number\_format |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| number\_format | Numeric Format Configuration | Standard Numeric Format String | "yyyy-mm-dd hh:mm;@": 2024-12-10 10:10 |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Time Created",
            "type": "CreatedTime",
            "data": {
                "number_format": "yyyy-mm-dd hh:mm;@"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Time Created",
                "type": "CreatedTime",
                "id": "Hj",
                "data": {
                    "number_format": "yyyy-mm-dd hh:mm;@"
                }
            }
        ]
    }

```

### Value:

string Time String in Defined Format

CreateRecord Request Sample

This Is an Automatic Field, No Manual Entry Supported

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Time Created\":\"2024-12-10 10:10\"}",
                "id": "h"
            }
        ]
    }

```

## 14.Link Connect

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Link | Connect | link\_sheet, link\_view, is\_auto, multiple\_links, filter | link\_field, support\_multi |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| link\_sheet | Related Tableid | int | 12 |
| link\_view | Related Table Viewid | string | "Y" |
| is\_auto | Auto-associate? | bool | true |
| multiple\_links | Allow linking to multiple records? | bool | true |
| filter | Optional, Auto-associate Condition, Only associate as needed | FieldLinkFilter | AND Document Status=Reviewed. |
| link\_field | Related Fieldid | string | "FV" |
| support\_multi | Is Multi-Select Supported? | bool | true |

FieldLinkFilter

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| mode | Filter Criteria Mode | string | "And" |
| conditions | Filter Condition | []FieldLinkCondition | [{"current\_sheet\_field\_id":"B","link\_sheet\_field\_id":"B"}] |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Connect",
            "type": "Link",
            "data": {
                "link_sheet": 12,
                "link_view": "Y",
                "is_auto": true,
                "multiple_links": true,
                "filter": {
                    "mode": "And",
                    "conditions": [
                        {
                            "current_sheet_field_id": "B",
                            "link_sheet_field_id": "B"
                        }
                    ]
                }
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Connect",
                "type": "Link",
                "id": "Hj",
                "data": {
                    "link_sheet": 12,
                    "link_view": "Y",
                    "is_auto": true,
                    "multiple_links": true,
                    "filter": {
                        "mode": "And",
                        "conditions": [
                            {
                                "current_sheet_field_id": "B",
                                "link_sheet_field_id": "B",
                            }
                        ]
                    }
                }
            }
        ]
    }

```

### Value:

[]string Related Recordsid

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Connect：数据表(2)\":[\"H\"]}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Connect：数据表(2)\":[\"H\"]}",
                "id": "h"
            }
        ]
    }

```

## 15.Lookup Quote

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Lookup | Quote | link\_field, lookup\_field, aggregation, base\_type, filter, lookup\_sheet\_id |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| link\_field | Associated Fields id | string | "FV" |
| lookup\_field | Reference the fields to be referred in the associated table.id | string | "FV" |
| aggregation | Aggregation Function Categories. Optional: ToString(Join Strings), Origin(Original Field), Sum(Sum), Counta(Count), Average(Average), Max(Maximum), Min(Minimum), Unique(Remove Duplicates), CountaUnique(Unique Count) | string | "ToString" |
| base\_type | Referenced Field Type 1. Referenced Field,2.Statistics Field,3.Lookup Field. Type is1Then, you don't need to passlookupSheetIdandfilterit | string | "1" |
| filter | Automatic Reference Condition, Similar to automatic association, this is a filter condition. Here only statistics field and lookup field can usefilter | FieldLinkFilter | AND Document Status=Reviewed. |
| lookup\_sheet\_id | Referenced Table, this field is usually andlinkFieldmutually exclusive, because there is a referenced table, so you don't need tolinkFieldspecify it | int | 12 |

FieldLinkFilter
Reference 14.Link

CreateField Request Sample

```
    "fields": [
        {
            "name": "Quote",
            "type": "Lookup",
            "data": {
                "aggregation": "ToString",
                "link_field": "Gr",
                "lookup_field": "Dm",
                "base_type": "MultiLineText"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Quote",
                "type": "Lookup",
                "id": "Hj",
                "data": {
                    "aggregation": "ToString",
                    "link_field": "Gr",
                    "lookup_field": "Dm",
                    "base_type": "MultiLineText"
                }
            }
        ]
    }

```

### Value:

[]struct Actual Type Value of Referenced Record

CreateRecord Request Sample

This Is an Automatic Field, No Manual Entry Supported

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Quote文本 (数据表(2))\":[\"AA\"]}",
                "id": "h"
            }
        ]
    }

```

## 16.Url Link

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Url | Link | display\_text |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| display\_text | Display as Button and Specify Button Name. If not filled, it will display | string | "Click Here to Visit" |

CreateField Request Sample

```
    "fields": [
        {
            "name": "Link",
            "type": "Url",
            "data": {
                "display_text": "Click Here to Visit"
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Link",
                "type": "Url",
                "id": "Hj",
                "data": {
                    "display_text": "Click Here to Visit"
                }
            }
        ]
    }

```

### Value:

struct Hyperlink Struct

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| address | Hyperlink URL | string | "<https://www.baidu.com>" |
| displayText | Hyperlink Display Text, Display text is effective only in non-button mode | string | "Baidu" |

CreateRecord Request Sample

```
    "records": [
        {
            "fields_value": "{\"Link\":{\"address\":\"https://www.baidu.com\",\"displayText\":\"Baidu\"}}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Link\":[{\"address\":\"https://www.baidu.com\",\"displayText\":\"https://www.baidu.com\"}]}",
                "id": "h"
            }
        ]
    }

```

## 17. SingleSelect Single Option

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| SingleSelect | Single Option | items, allow\_add\_item\_while\_inputting |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| items | Export Options | []FieldSelectItem | "{"color":4283466178,"value":"Female"}" |
| allow\_add\_item\_while\_inputting | Allow Adding Options while Inputting | bool | true |

### FieldSelectItem

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| color | Option Color | int | 4283466178 |
| value | Option Value | string | "Female" |
| id | Export Optionsid, Only Return Value Contains | string | "G" |

CreateField Request Sample

```
    "fields": [
        {
        "name": "   Single Option",
            "type": "SingleSelect",
            "data": {
                "items": [
                    {
                        "value": "Export Options1"
                    }, 
                    {
                        "value": "Export Options2"
                    }
                ]
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Single Option",
                "type": "SingleSelect",
                "id": "Hj",
                "data": {
                    "items": [
                        {
                            "color": 4292930553,
                            "value": "Export Options1",
                            "id": "G"
                        },
                        {
                            "color": 4283466179,
                            "value": "Export Options2",
                            "id": "H"
                        }
                    ]
                }
            }
        ]
    }

```

### Value:

string Selected Option Value

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Single Option\":\"Export Options1\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Single Option\":\"Export Options1\"}",
                "id": "h"
            }
        ]
    }

```

## 18. MultipleSelect Multiple Options

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| MultipleSelect | Multiple Options | items, allow\_add\_item\_while\_inputting |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| items | Export Options | []FieldSelectItem | "{"color":4283466178,"value":"Female"}" |
| allow\_add\_item\_while\_inputting | Allow Adding Options while Inputting | bool | true |

### FieldSelectItem

Reference 17. SingleSelect

CreateField Request Sample

```
    "fields": [
        {
        "name": "   Multiple Options",
        "type": "MultipleSelect",
            "data": {
                "items": [
                    {
                        "value": "Export Options1"
                    }, 
                    {
                        "value": "Export Options2"
                    }
                ]
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Single Option",
                "type": "SingleSelect",
                "id": "Hj",
                "data": {
                    "items": [
                        {
                            "color": 4292930553,
                            "value": "Export Options1",
                            "id": "G"
                        },
                        {
                            "color": 4283466179,
                            "value": "Export Options2",
                            "id": "H"
                        }
                    ]
                }
            }
        ]
    }

```

### Value:

[]string Selected Option Value

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Multiple Options\":[\"Export Options1\",\"Export Options2\"]}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Multiple Options\":[\"Export Options1\",\"Export Options2\"]}",
                "id": "h"
            }
        ]
    }

```

## 19. Rating Ratings

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Rating | Ratings | max |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| max\_value | Maximum Rating Value | int | 5 |

CreateField Request Sample

```
    "fields": [
        {
        "name": "   Ratings",
        "type": "Rating",
            "data": {
                "max_value": 5
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Ratings",
                "type": "Rating",
                "id": "Hj",
                "data": {
                    "max_value": 5
                }
            }
        ]
    }

```

### Value:

int

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Ratings\":3}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
                "fields": "{\"Ratings\":3}",
                "id": "h"
            }
        ]
    }

```

## 20. Contact Contacts

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Contact | Contacts | default\_value\_type, default\_value, multiple\_contacts, notice\_new\_contact | support\_multi |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| default\_value\_type | Fill-in Person Type. Optional: RecordCreator, Record Creator; Normal, Combination defaultValue=Useruid Fill in Specific Person | string | "RecordCreator" |
| multiple\_contacts | Supports Multiple Contacts | bool | true |
| notice\_new\_contact | Notify Contact | bool | true |
| support\_multi | Supports Multiple Contacts, Only Return Value Contains, Do Not Fill When Creating/Updating | bool | true |

CreateField Request Sample

```
    "fields": [
        {
        "name": "   Contacts",
        "type": "Contact",
            "data": {
                "default_value_type": "RecordCreator",
                "multiple_contacts": true,
                "notice_new_contact": true
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Contacts",
                "type": "Contact",
                "id": "Hj",
                "data": {
                    "default_value_type": "RecordCreator",
                    "default_value_array": [
                        {
                            "avatar": "https://www.baidu.com/img/PCtm_d9c8750bed0b3c7d089fa7d55720d6cf.png",
                            "company_id": "1234567890",
                            "id": "1234567890",
                            "nick_name": "Zhang San"
                        }
                    ],
                    "multiple_contacts": true,
                    "notice_new_contact": true
                }
            }
        ]
    }

```

### Value:

[]struct Contact Struct Array

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| id | Contactsid | string | "1234567890" |
| nickname | Contact Nickname | string | "Zhang San" |
| avatar\_url | Contact Avatar | string | "<https://www.baidu.com/img/PCtm_d9c8750bed0b3c7d089fa7d55720d6cf.png>" |

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Contacts\":[{\"id\":\"1234567890\",\"nickname\":\"Zhang San\",\"avatar_url\":\"https://www.baidu.com/img/PCtm_d9c8750bed0b3c7d089fa7d55720d6cf.png\"}]}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Contacts\":[{\"id\":\"1234567890\",\"nickname\":\"Zhang San\",\"avatar_url\":\"https://www.baidu.com/img/PCtm_d9c8750bed0b3c7d089fa7d55720d6cf.png\"}]}",
                "id": "h"
            }
        ]
    }

```

## 21. Attachment Attachments

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Attachment | Attachments | only\_upload\_by\_camera |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| only\_upload\_by\_camera | Does it only support user photo uploads | bool | true |

CreateField Request Sample

```
    "fields": [
        {
        "name": "   Attachments",
        "type": "Attachment",
            "data": {
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Attachments",
                "type": "Attachment",
                "id": "Hj",
                "data": {
                    "only_upload_by_camera": true
                }
            }
        ]
    }

```

### Value:

[]struct Attachment Struct Array

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| uploadId | Attachmentsid | string | "1234567890" |
| fileName | Attachment Name | string | "Zhang San Avatar" |
| size | Attachment Size | int | 12345 |
| source | Attachment Source, Currently SupportedCloudOrUpload\_Ks3 | string | "Cloud" |
| type | Attachment type | string | "image/png" |
| linkUrl | Optional, Attachment URL | string | "<https://www.baidu.com>" |
| imgSize | Optional, Attachment Dimensions (File Type) | string | "1234\*5678" |

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Attachments\":[{\"uploadId\":\"1234567890\",\"fileName\":\"Zhang San Avatar\",\"size\":12345,\"source\":\"Cloud\",\"type\":\"image/png\",\"linkUrl\":\"https://www.baidu.com\",\"imgSize\":\"1234*5678\"}]}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Attachments\":[{\"uploadId\":\"1234567890\",\"fileName\":\"Zhang San Avatar\",\"size\":12345,\"source\":\"Cloud\",\"type\":\"image/png\",\"linkUrl\":\"https://www.baidu.com\",\"imgSize\":\"1234*5678\"}]}",
                "id": "h"
            }
        ]
    }

```

## 22. Address Address

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Address | Address | address\_level, detailed\_address, preset\_address |  |

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| address\_level | Address hierarchy: Province/City/District/Street/Community; 1: Province, 2: Province/City, ... 5: Province/City/District/Street/Community | int | 1 |
| detailed\_address | Enable Detailed Address, If enabled, users will be required to input detailed address beyond province, city, district, street, and community | bool | true |
| preset\_address | Preset Specified Area Value | FieldAddressPreset | "{"address":"Haidian District, Beijing"}" |

FieldAddressPreset

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| detail | Detailed address | string | "Haidian District, Beijing" |
| districts | Fill In According To Set Address Hierarchy | []string | such as address\_level=3, ["Guangdong Province","Zhuhai City","Xiangzhou District"] |

CreateField Request Sample

```
    "fields": [
        {
        "name": "Address",
        "type": "Address",
            "data": {
                "address_level": 3,
                "detailed_address": true,
                "preset_address": {
                    "detail": "Qian Island Ring Road329Kingsoft Software Park",
                    "districts": [
                        "Guangdong Province",
                        "Zhuhai City",
                        "Xiangzhou District"
                    ]
                }
            }
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Address",
                "type": "Address",
                "id": "Hj",
                "data": {
                    "address_level": 3,
                    "detailed_address": true,
                    "preset_address": {
                        "detail": "Qian Island Ring Road329Kingsoft Software Park",
                        "districts": [
                            "Guangdong Province",
                            "Zhuhai City",
                            "Xiangzhou District"
                        ]
                    }
                }
            }
        ]
    }

```

### Value:

struct Address Structure

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| districts | Hierarchical Address | []string | ["Guangdong Province","Zhuhai City","Xiangzhou District"] |
| detail | Detailed address | string | "Qian Island Ring Road329Kingsoft Software Park" |

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Address\":{\"districts\":[\"Guangdong Province\",\"Zhuhai City\",\"Xiangzhou District\"],\"detail\":\"Qian Island Ring Road金山软件园\"}}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Address\":{\"districts\":[\"Guangdong Province\",\"Zhuhai City\",\"Xiangzhou District\"],\"detail\":\"Qian Island Ring Road金山软件园\"}}",
                "id": "h"
            }
        ]
    }

```

## 23. Note Rich Text

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Note | Rich Text |  |  |

This field's definition has no unique attributes

CreateField Request Sample

```
    "fields": [
        {
        "name": "Rich Text",
        "type": "Note",
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Rich Text",
                "type": "Note",
                "id": "Hj",
            }
        ]
    }

```

### Value:

struct Rich Text Structure

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| fileId | Filesid | string | "1234567890" |
| summary | File Summary | string | "Zhang San Self Introduction" |
| modifyDate | File Modification Time | string | "2024/12/09 12:00:00" |

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Rich Text\":{\"fileId\":\"1234567890\",\"summary\":\"Zhang San Self Introduction\",\"modifyDate\":\"2024/12/09 12:00:00\"}}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Rich Text\":{\"fileId\":\"1234567890\",\"summary\":\"Zhang San Self Introduction\",\"modifyDate\":\"2024/12/09 12:00:00\"}}",
                "id": "h"
            }
        ]
    }

```

## 24. Checkbox Checkbox

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Checkbox | Checkbox |  |  |

This field's definition has no unique attributes

CreateField Request Sample

```
    "fields": [
        {
        "name": "Checkbox",
        "type": "Checkbox"
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Checkbox",
                "type": "Checkbox",
                "id": "Hj"
            }
        ]
    }

```

### Value:

bool

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Checkbox\":true}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Checkbox\":true}",
            "id": "h"
            }
        ]
    }

```

## 25. Complete Progress

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Complete | Progress |  |  |

This field's definition has no unique attributes

CreateField Request Sample

```
    "fields": [
        {
        "name": "Progress",
        "type": "Complete"
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Progress",
                "type": "Complete",
                "id": "Hj"
            }
        ]
    }

```

### Value:

int

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Progress\":100}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Progress\":100}",
                "id": "h"
            }
        ]
    }

```

## 26. Email Email

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| Email | Email |  |  |

This field's definition has no unique attributes

CreateField Request Sample

```
    "fields": [
        {
        "name": "Email",
        "type": "Email"
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Email",
                "type": "Email",
                "id": "Hj",
            }
        ]
    }

```

### Value:

string

CreateRecord Request Sample

```
    "records": [
        {
        "fields_value": "{\"Email\":\"1234567890@qq.com\"}"
        }
    ]

```

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Email\":\"1234567890@qq.com\"}",
                "id": "h"
            }
        ]
    }

```

## 27. CreatedBy Created By

### Definition:

| Field type | Description | Specific Properties of the Field | Only Responds to Specific Properties |
| --- | --- | --- | --- |
| CreatedBy | Created By |  |  |

This field's definition has no unique attributes

CreateField Request Sample

```
    "fields": [
        {
        "name": "Created By",
        "type": "CreatedBy"
        }
    ]

```

GetField Response Sample

```
    "data": {
        "fields": [
            {
                "name": "Created By",
                "type": "CreatedBy",
                "id": "Hj",
            }
        ]
    }

```

### Value:

struct Creator Structure

| Property | Description | Input Content and Effect | Sample |
| --- | --- | --- | --- |
| id | Created Byid | string | "1234567890" |
| nickName | Creator Nickname | string | "Zhang San" |

CreateRecord Request Sample

This Is an Automatic Field, Does Not Need To Be Passed

CreateRecord Response Sample

```
    "data": {
        "records": [
            {
            "fields": "{\"Created By\":{\"id\":\"1234567890\",\"nickName\":\"Zhang San\"}}",
                "id": "h"
            }
        ]
    }

```

## Sample

### CreateField:

Request

```
{
    "fields": [
        {
            "name": "Date",
            "type": "Date",
            "data": {
                "number_format": "yyyy\"Year\"m\"Month\"d\"Sun\";@",
                "default_value_type": "Normal",
                "default_value": "2024/11/23"
            }
        },
        {
            "name": "Date",
            "type": "Date",
            "data": {
                "number_format": "yyyy/mm/dd",
                "default_value_type": "RecordCreateTime"
            }
        },
        {
            "name": "Time",
            "type": "Time",
            "data": {
                "number_format": "hh:mm:ss;@"
            }
        },
        {
            "name": "Number",
            "type": "Number",
            "data": {
                "number_format": "0_ "
            }
        },
        {
            "name": "Currency",
            "type": "Currency",
            "data": {
                "number_format": "$#,##0.000_ "
            }
        },
        {
            "name": "Multi-line text",
            "type": "MultiLineText",
            "data": {
                "unique_value": false
            }
        },
        {
            "name": "Percentage",
            "type": "Percentage",
            "data": {
                "number_format": "0.00%"
            }
        },
        {
            "name": "ID Card",
            "type": "Id",
            "data": {
                "unique_value": true
            }
        },
        {
            "name": "Phone Number",
            "type": "Phone",
            "data": {
                "unique_value": false
            }
        },
        {
            "name": "Last Modifier",
            "type": "LastModifiedBy",
            "data": {
                "watch_all": true
            }
        },
        {
            "name": "Last Modify Time",
            "type": "LastModifiedTime",
            "data": {
                "number_format": "hh:mm:ss;@",
                "watch_all": true
            }
        },
        {
            "name": "Equation",
            "type": "Formula",
            "data": {
                "formula": "=[Number]+[Currency]",
                "number_format": "0_ "
            }
        },
        {
            "name": "Bullets & Numbering",
            "type": "AutoNumber",
            "data": {
                "number_format": "000000"
            }
        },
        {
            "name": "Time Created",
            "type": "CreatedTime",
            "data": {
                "number_format": "yyyy-mm-dd hh:mm;@"
            }
        },
        {
            "name": "Link",
            "type": "Url",
            "data": {
                "display_text": "点击访问"
            }
        },
        {
            "name": "Single Option",
            "type": "SingleSelect",
            "data": {
                "allow_add_item_while_inputting": true,
                "items": [
                    {
                        "value": "Export Options1",
                        "id": "1"
                    },
                    {
                        "value": "Export Options2",
                        "id": "2"
                    }
                ]
            }
        },
        {
            "name": "Multiple Options",
            "type": "MultipleSelect",
            "data": {
                "allow_add_item_while_inputting": false,
                "items": [
                    {
                        "value": "多选Export Options1",
                        "id": "1"
                    },
                    {
                        "value": "多选Export Options2",
                        "id": "2"
                    }
                ]
            }
        },
        {
            "name": "Ratings",
            "type": "Rating",
            "data": {
                "max": 5
            }
        },
        {
            "name": "Contacts",
            "type": "Contact",
            "data": {
                "default_value_type": "RecordCreator",
                "notice_new_contact": true
            }
        },
        {
            "name": "Contacts-指定人",
            "type": "Contact",
            "data": {
                "default_value_type": "Normal",
                "default_value": "28******14",
                "multiple_contacts": true
            }
        },
        {
            "name": "Attachments",
            "type": "Attachment",
            "data": {
                "only_upload_by_camera": false
            }
        },
        {
            "name": "Address",
            "type": "Address",
            "data": {
                "address_level": 3,
                "detailed_address": true,
                "preset_address": {
                    "detail": "预设Address详情",
                    "districts": [
                        "Guangdong Province",
                        "Zhuhai City",
                        "Xiangzhou District"
                    ]
                }
            }
        },
        {
            "name": "Rich Text",
            "type": "Note"
        },
        {
            "name": "Checkbox",
            "type": "Checkbox"
        },
        {
            "name": "Progress",
            "type": "Complete"
        },
        {
            "name": "Email",
            "type": "Email"
        },
        {
            "name": "Created By",
            "type": "CreatedBy"
        }
    ],
    "prefer_id": false
}

```

Back

```
{
    "code": 0,
    "msg": "",
    "data": {
        "fields": [
            {
                "name": "Date",
                "type": "Date",
                "id": "T",
                "data": {
                    "default_value": "2024/11/23",
                    "default_value_type": "Normal",
                    "number_format": "yyyy\"Year\"m\"Month\"d\"Sun\";@"
                }
            },
            {
                "name": "Date2",
                "type": "Date",
                "id": "U",
                "data": {
                    "default_value": "",
                    "default_value_type": "Normal",
                    "number_format": "yyyy/mm/dd"
                }
            },
            {
                "name": "Time",
                "type": "Time",
                "id": "V",
                "data": {
                    "number_format": "hh:mm:ss;@"
                }
            },
            {
                "name": "Number",
                "type": "Number",
                "id": "W",
                "data": {
                    "number_format": "0_ "
                }
            },
            {
                "name": "Currency",
                "type": "Currency",
                "id": "X",
                "data": {
                    "number_format": "$#,##0.000_ "
                }
            },
            {
                "name": "Multi-line text",
                "type": "MultiLineText",
                "id": "Y",
                "data": {
                    "unique_value": false
                }
            },
            {
                "name": "Percentage",
                "type": "Percentage",
                "id": "Z",
                "data": {
                    "number_format": "0.00%"
                }
            },
            {
                "name": "ID Card",
                "type": "ID",
                "id": "a",
                "data": {
                    "unique_value": false
                }
            },
            {
                "name": "Phone Number",
                "type": "Phone",
                "id": "b",
                "data": {
                    "unique_value": false
                }
            },
            {
                "name": "Last Modifier",
                "type": "LastModifiedBy",
                "id": "c",
                "data": {
                    "watch_all": true
                }
            },
            {
                "name": "Last Modify Time",
                "type": "LastModifiedTime",
                "id": "d",
                "data": {
                    "number_format": "hh:mm:ss;@",
                    "watch_all": true
                }
            },
            {
                "name": "Equation",
                "type": "Formula",
                "id": "e",
                "data": {
                    "formula": "=[Number]+[Currency]",
                    "number_format": "0_ ",
                    "value_type": ""
                }
            },
            {
                "name": "Bullets & Numbering",
                "type": "AutoNumber",
                "id": "f",
                "data": {
                    "number_format": "000000"
                }
            },
            {
                "name": "Time Created",
                "type": "CreatedTime",
                "id": "g",
                "data": {
                    "number_format": "yyyy-mm-dd hh:mm;@"
                }
            },
            {
                "name": "Link",
                "type": "Url",
                "id": "h",
                "data": {
                    "display_text": "点击访问"
                }
            },
            {
                "name": "Single Option",
                "type": "SingleSelect",
                "id": "i",
                "data": {
                    "allow_add_item_while_inputting": true,
                    "items": [
                        {
                            "color": 4283466178,
                            "id": "I",
                            "value": "Export Options1"
                        },
                        {
                            "color": 4281378020,
                            "id": "J",
                            "value": "Export Options2"
                        }
                    ]
                }
            },
            {
                "name": "Multiple Options",
                "type": "MultipleSelect",
                "id": "j",
                "data": {
                    "allow_add_item_while_inputting": true,
                    "items": [
                        {
                            "color": 4283466178,
                            "id": "K",
                            "value": "多选Export Options1"
                        },
                        {
                            "color": 4281378020,
                            "id": "L",
                            "value": "多选Export Options2"
                        }
                    ]
                }
            },
            {
                "name": "Ratings",
                "type": "Rating",
                "id": "k",
                "data": {
                    "max": 5
                }
            },
            {
                "name": "Contacts",
                "type": "Contact",
                "id": "l",
                "data": {
                    "default_value": "",
                    "default_value_type": "Normal",
                    "multiple_contacts": false,
                    "notice_new_contact": false,
                    "support_multi": false
                }
            },
            {
                "name": "Contacts-指定人",
                "type": "Contact",
                "id": "m",
                "data": {
                    "default_value": "",
                    "default_value_type": "Normal",
                    "multiple_contacts": true,
                    "notice_new_contact": false,
                    "support_multi": true
                }
            },
            {
                "name": "Attachments",
                "type": "Attachment",
                "id": "n",
                "data": {
                    "only_upload_by_camera": false
                }
            },
            {
                "name": "Address",
                "type": "Address",
                "id": "o",
                "data": {
                    "address_level": 3,
                    "detailed_address": true
                }
            },
            {
                "name": "Rich Text",
                "type": "Note",
                "id": "p",
                "data": null
            },
            {
                "name": "Checkbox",
                "type": "Checkbox",
                "id": "q",
                "data": null
            },
            {
                "name": "Progress",
                "type": "Complete",
                "id": "r",
                "data": null
            },
            {
                "name": "Email",
                "type": "Email",
                "id": "s",
                "data": null
            },
            {
                "name": "Created By",
                "type": "CreatedBy",
                "id": "t",
                "data": null
            }
        ]
    }
}

```

### CreateRecord:

Request

```
{
    "prefer_id": false,
    "records": [
        {
            "fields_value": 经过 json.stringify 的下述 json 字符串
        }
    ]
}

```

```
{
  "Date": "2025/11/15",
  "Time": "11:12:15",
  "Number": 125,
  "Currency": 215,
  "Multi-line text": "yesit'sright",
  "Percentage": 98,
  "ID Card": "110101**************9",
  "Phone Number": "18800000000",
  "Link": {
    "address": "https://www.baidu.com",
    "displayText": "Baidu"
  },
  "Single Option": "Export Options1",
  "Multiple Options": [
    "多选Export Options1",
    "多选Export Options2"
  ],
  "Ratings": "2",
  "Contacts": [
    {
      "id": "281653414",
      "nickname": "nickName1"
    }
  ],
  "Address": {
    "districts": [
      "Guangdong Province",
      "Zhuhai City",
      "Xiangzhou District"
    ],
    "detail": "Qian Island Ring Road金山软件园"
  },
  "Rich Text": {
    "fileId": "GEYDAMJTHE3DKMJYHE2DURKDINBUQS2ZGRAUGUKIKE",
    "summary": "Rich Text简略内容",
    "modifyDate": "2025/12/31"
  }
}

```

Back

```
{
    "code": 0,
    "msg": "",
    "data": {
        "records": [
            {
                "fields": 经过 json.stringify 的下述 json 字符串,
                "id": "V"
            }
        ]
    }
}

```

```
{
  "Equation": 340,
  "Created By": {
    "avatar": "https://imagebucket.test.wpscdn.cn/281*********************************808808488955443",
    "id": "280026893",
    "nickName": "霧雨澪音"
  },
  "Time Created": "2024/12/09 17:47:18",
  "Single Option": "Export Options1",
  "Address": {
    "detail": "Qian Island Ring Road金山软件园",
    "districts": [
      "Guangdong Province",
      "Zhuhai City",
      "Xiangzhou District"
    ],
    "type": "Address"
  },
  "Checkbox": false,
  "Multi-line text": "yesit'sright",
  "Multiple Options": [
    "多选Export Options1",
    "多选Export Options2"
  ],
  "Rich Text": {
    "fileId": "GEYDAMJTHE3DKMJYHE2DURKDINBUQS2ZGRAUGUKIKE",
    "modifyDate": "1970/01/01 00:00:00",
    "summary": "Rich Text简略内容"
  },
  "Number": 125,
  "Date": "2025/11/15",
  "Time": "11:12:15",
  "Last Modify Time": "2024/12/09 17:47:18",
  "Last Modifier": {
    "avatar": "https://imagebucket.test.wpscdn.cn/281*********************************808808488955443",
    "id": "280026893",
    "nickName": "霧雨澪音"
  },
  "Phone Number": "18800000000",
  "Percentage": 98,
  "Ratings": 2,
  "Bullets & Numbering": 2,
  "Contacts": {
    "id": "281653414"
  },
  "Currency": 215,
  "Link": [
    {
      "address": "https://www.baidu.com",
      "displayText": "Baidu"
    }
  ],
  "ID Card": "110101**************9",
  "Progress": 0
}

```

# View/View Type Description

## General Properties

| Property | Description | Input Value | Sample |
| --- | --- | --- | --- |
| name | Display Name of the Field | string | "Form View" |
| type | Type of the Field | string | "Form" |
| id | Unique Identifier Of This View | string | "Bs" |

### Supported View Types

| Type | Description | Enter value |
| --- | --- | --- |
| Grid | Table view | "Grid" |
| Kanban | Kanban View | "Kanban" |
| Gallery | Album View | "Gallery" |
| Form | Form View | "Form" |
| Gantt | Gantt View | "Gantt" |
| Query | Query View | "Query" |

## Sample

```
{
    "name": "Form View",
    "type": "Form",
    "id": "Bs"
}

```

# Filter/Filter Type Description

## 1. Criteria Content Filter

| Property | Description | Input Value | Sample |
| --- | --- | --- | --- |
| field | Display Name of the Field | string | "Name" |
| operator | Filter rule | string | "intersected" |
| values | Field Value | array[string] | ["DB Sheet", "12345"] |

### operator Selectable Type

| Type | Description | Input Value |
| --- | --- | --- |
| Equals | Equal to | "Equals" |
| NotEqu | Does Not Equal | "NotEqu" |
| Greater | Greater Than | "Greater" |
| GreaterEqu | Greater Than Or Equal To | "GreaterEqu" |
| Less | Less Than | "Less" |
| LessEqu | Less Than Or Equal To | "LessEqu" |
| GreaterEquAndLessEqu | Between (Inclusive) | "GreaterEquAndLessEqu" |
| LessOrGreater | Between (Exclusive) | "LessOrGreater" |
| BeginWith | Begins with | "BeginWith" |
| EndWith | Ends With | "EndWith" |
| Contains | Includes | "Contains" |
| NotContains | Excludes | "NotContains" |
| Intersected | Equals to | "Intersected" |
| Empty | Is Empty | "Empty" |
| NotEmpty | Not Empty | "NotEmpty" |

Each Filter Rule Independently RestrictsvaluesThe Maximum Number Of Elements Allowed In The ArrayvaluesWhen the number of elements exceeds the threshold, this filter rule will be disabled.“Empty, Not Empty”Do Not Allow Filling In Elements;“Between”Allow Up To2Elements;“Equals to”Allow65535Elements; Other rules allow up to1Elements

All Current Matches Are Text Matches

## Use criteria Filter Samples

```
"filter": {
    "mode": "AND", // Optional。表示各Filter Condition之间的逻辑关系。只能是"AND"Or"OR"。缺ProvinceValuesAs"AND"
    // 可通过criteriaArrayDefine Namefilter的条件, criteria内不可在同一个Field上Define Name多个条件
    "criteria": [
        {
            "field": "Name", // 根据 preferId 与否，需要填入Field NameOrFieldid
            "operator": "intersected"
            "values": [ 
                "DB Sheet"
                "12345"
            ]
        },
        {
            "field": "数量",
            "operator": "Greater",
            "values": [
                "1"
            ]
        },
    ]
}

```
