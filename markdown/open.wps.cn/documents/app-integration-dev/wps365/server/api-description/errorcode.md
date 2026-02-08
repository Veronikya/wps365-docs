原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/errorcode

# General Error Codes

## Description of Response Format

After a user makes an API request, a corresponding response is returned. This includes response code, response message, response data, and recursively defined errors.  

Developers can determine HTTP whether the request was successful by checking the status code and response code field in the returned information.

| **Name** | **Parameter Type** | **Mandatory** | **Description** |
| --- | --- | --- | --- |
| code | integer | Yes | Response code. The value is `0`and on failure, it is usually a 9 Bit 10 -bit number, the first 3 bits http status code are consistent, |
| msg | string | Yes | Response Message |
| data | object | No | Response Data,json Data |
| more | object | No | Recursively Defined More Errors `{code, msg, more}` |

### Response Success

When an API request is successful, a status code is uniformly returned `code = 0`.

```
{
  "code": 0,
  "msg": "success",
  "data": {
    "key": "value"
  }
}

```

### Response Failure

When an API request fails, a**None** `0` status code is returned, you should pay attention to the `code` and `msg`
information in the result, you can check the meaning of the response code in the table below.  

Some failed request responses will return more recursively defined error information `more`, to help troubleshoot problems.

```
{
  "code": 400000007,
  "msg": "Invalid Request",
  "more": {
    "code": 400000001,
    "msg": "Traffic Exceeded",
    "more": {}
  }
}

```

## Error Code List

Below is a list of commonly used server error codes. Some unlisted error codes can be found in the specific API API documentation. You can use `Ctrl + F` the browser search function to find error code descriptions and troubleshooting tips.

### Succeeded

| **Error Code** | **Error Message** |
| --- | --- |
| 0 | Succeeded |

### Common Error Codes

| **Error Code** | **Error Message** |
| --- | --- |
| 400000001 | Traffic Exceeded |
| 400000002 | Request Parameter Format Error |
| 400000003 | Request Parameter Value Invalid |
| 400000004 | Unsupported request parameters |
| 400000005 | Returns if Lock Fails-Lock Occupied |
| 400000006 | Returns if Release Lock Fails-Lock Occupied or Non-existent |
| 400000007 | Invalid Request |
| 400000101 | Collection is Empty |
| 400000102 | Collection is Not Empty |
| 400000103 | Resource not found |
| 400000104 | Resource Already Exists |
| 400000105 | Exceed the limit |
| 400000106 | Length Limit Exceeded |
| 400000201 | Other Client Errors |
| 403000001 | No Permissions |
| 415000001 | Unsupported ContentType |
| 429000001 | Request is too frequent |
| 499000001 | Request canceled |
| 500000002 | Circuit breaker is open |
| 500000003 | Storage service error |
| 500000004 | Other server error |

### OAuth2 Error code

| **Error Code** | **Error Message** |
| --- | --- |
| 40000001 | InvalidRequest |
| 40000005 | InvalidScope |
| 40000999 | ClientError |
| 40100002 | UnauthorizedClient |
| 40100004 | UnsupportedResponseType |
| 40100008 | InvalidClient |
| 40100009 | InvalidGrant |
| 40100010 | UnsupportedGrantType |
| 40100011 | InvalidToken |
| 40300003 | AccessDenied |
| 40300010 | InsufficientScope |
| 50000006 | ServerError |
| 50300007 | TemporarilyUnavailable |

### User Error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400001004 | Invalid username or password |
| 400001006 | User does not exist |
| 400001007 | Password does not meet the requirements |
| 400001008 | Invalid user status |
| 400001014 | Invalid key ID |
| 400001017 | invalid code |
| 400001020 | Invalid username |
| 400001021 | Invalid user gender |
| 400001022 | Invalid user nickname |
| 400001023 | Username is already taken |
| 400001024 | Invalid user avatar |
| 400001025 | invalid authcode |
| 400001026 | invalid Cb |
| 401001003 | invalid session |
| 401001005 | User not signed in |

### Account Account error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400020002 | Account password error |
| 400020003 | Account does not exist |
| 400020004 | Account password does not meet the requirements |
| 400020005 | Account disabled |
| 400020006 | Invalid account activation code |
| 400020007 | Account avatar modification limit exceeded |
| 400020008 | Account nickname modification limit exceeded |
| 400020009 | Invalid account status |
| 400020010 | Invalid account nickname |
| 400020011 | Invalid account gender |
| 400020012 | Invalid account country code |
| 400020013 | Invalid account attribute |
| 400020014 | Invalid account avatar |
| 400020015 | Account nickname contains sensitive words |
| 400020016 | Account nickname exceeds length limit |
| 401020001 | Account not signed in |

### Organization structure error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400002001 | Enterprise is disabled |
| 400002002 | Account is disabled |
| 400002003 | Enterprise not authorized |
| 400002004 | Enterprise user limit exceeded |
| 400002005 | Enterprise does not exist |
| 400002006 | Department is not empty |
| 400002007 | Root department already exists |
| 400002008 | Invalid department name |
| 400002009 | Invalid department display name |
| 400002010 | Department name is already taken |
| 400002011 | Invalid enterprise name |
| 400002012 | Invalid key ID |
| 400002013 | Department sorting weight reconstruction in progress |
| 400002014 | Department member sorting weight reconstruction in progress |
| 400002015 | Invalid enterprise name |
| 400002016 | Invalid enterprise domain |
| 400002017 | Invalid enterprise code |
| 400002027 | Invalid user account |
| 400002028 | Invalid user nickname |
| 400002029 | Invalid user gender |
| 400002030 | User department Id Invalid list |
| 400002031 | User main department Id Invalid |
| 400002032 | Invalid user employee ID |
| 400002033 | Invalid user phone number |
| 400002034 | Invalid user job title |
| 400002035 | Invalid user phone |
| 400002036 | Invalid user email |
| 400002037 | Invalid user employee type |
| 400002038 | Invalid user employee status |
| 400002039 | Invalid user source |
| 400002040 | Department depth limit |
| 400002041 | Password does not meet the requirements |
| 400002042 | The same member third-party identifier is in use |
| 400002043 | User ThirdUnionId Occupied |
| 400002044 | The same department third-party identifier is in use |
| 400002045 | Department third-party Id Occupied |
| 400002046 | The number of user departments exceeds the limit |
| 400002047 | Invalid privilege value |
| 400002049 | Enterprise authorization expired |
| 400002050 | Batch creation of team members partially failed |
| 400002051 | User custom field already exists |
| 400002052 | User custom field exceeds the limit |
| 400002053 | User custom field value exceeds the limit |
| 400002054 | Custom field value contains special characters |
| 400002055 | Invalid user login name |
| 400002056 | Invalid user avatar |
| 400002057 | User LeaderId Invalid |
| 400002058 | Invalid user work location |
| 400002059 | User is not in the enterprise |
| 400002100 | Enterprise deleted |
| 400002101 | Enterprise is not empty |
| 400002102 | Default enterprise does not exist |
| 400002103 | Invalid enterprise attributes |
| 400002104 | Enterprise name contains sensitive words |
| 400002105 | Enterprise name is already taken |
| 400002106 | Enterprise Logo Occupied |
| 400002107 | Enterprise domain is already taken |
| 400002108 | Enterprise registration phone number is invalid |
| 400002109 | Enterprise registration phone number is already taken |
| 400002110 | Enterprise registration email is invalid |
| 400002111 | Enterprise registration email is already taken |
| 400002112 | Enterprise tenant code is already taken |
| 400002113 | Department does not exist |
| 400002114 | Invalid department attributes |
| 400002115 | Department name contains sensitive words |
| 400002116 | Department ParentId Invalid |
| 400002117 | Department Weight Invalid |
| 400002118 | Department Id Invalid |
| 400002119 | Department third-party Id Invalid |
| 400002120 | Department ExDeptId Invalid |
| 400002121 | Department ExDeptId Contains sensitive words |
| 400002122 | Department ExDeptId Occupied |
| 400002123 | Invalid department leader information |
| 400002124 | Department leader does not exist |
| 400002125 | User does not exist |
| 400002126 | User is disabled |
| 400002127 | User has been activated |
| 400002128 | User deleted |
| 400002129 | User activation error |
| 400002130 | Failed to create user |
| 400002131 | Invalid user attributes |
| 400002132 | Invalid username |
| 400002133 | User name contains sensitive words |
| 400002134 | Username is already taken |
| 400002136 | User login name contains sensitive words |
| 400002137 | Invalid user alias |
| 400002138 | User alias contains sensitive words |
| 400002139 | User alias is already taken |
| 400002140 | User nickname contains sensitive words |
| 400002141 | User nickname is already taken |
| 400002142 | User avatar is already taken |
| 400002143 | User phone number is already taken |
| 400002144 | User email is already taken |
| 400002145 | User ThirdUnionId Invalid |
| 400002146 | User account contains sensitive words |
| 400002147 | User account is already taken |
| 400002148 | User employee number is already taken |
| 400002149 | User ExUserId Invalid |
| 400002150 | User ExUserId Contains sensitive words |
| 400002151 | User ExUserId Occupied |
| 400002152 | Department member does not exist |
| 400002153 | Department member exists |
| 400002154 | Super admin does not exist |
| 400002155 | Super admin already exists |
| 400002156 | Super admin restriction error |
| 400002157 | System admin restriction error |
| 400002158 | Super admin operation error |

### User group error code

| **Error Code** | **Error Message** |
| --- | --- |
| 403013001 | Group member already exists |
| 403013002 | Group member does not exist |
| 403013003 | Group does not exist |
| 403013004 | Group already exists |
| 403013005 | Failed to add group reference |
| 403013006 | Cannot add group owner |
| 403013007 | Cannot delete group owner |
| 403013008 | Upload failed, please change the image and try again |
| 403013009 | Unable to enter. Edit the content and try again. |
| 403013010 | Failed to create group |
| 403013011 | Group administrator already exists |
| 403013012 | Group administrator does not exist |
| 403013013 | Cannot add members to this group |
| 403013014 | Group department count exceeded |
| 403013015 | Group description length exceeded |
| 403013016 | Group ID Corresponding conversion ID Not exist |
| 403013017 | Group name cannot be empty |
| 403013018 | Group name length exceeded |
| 403013019 | Group name duplicated |
| 403013020 | Group not in the recycle bin list |
| 403013021 | Group attribute value length exceeded |
| 403013022 | Group attribute does not exist |
| 403013023 | Group member count exceeded |
| 403013024 | Group member disabled |
| 403013025 | Group member not disabled |
| 403013026 | Group member has no default role |
| 403013027 | Group member's signature length exceeded |
| 403013028 | Group visible department quota exceeded |
| 403013029 | Group visible user quota exceeded |
| 403013030 | You are not the group owner |
| 403013031 | Enterprise department not belonging to the group is not allowed to join |
| 403013032 | Enterprise member not belonging to the group is not allowed to join |
| 403013033 | Group permissions ID Not exist |
| 403013034 | Group application authorized |
| 403013035 | Group reference already exists |
| 403013036 | Group reference does not exist |
| 403013037 | Failed to restore group |
| 403013038 | Group member role description length exceeded |
| 403013039 | Group member role already exists |
| 403013040 | Group member role length exceeded |
| 403013041 | Group member role name length exceeded |
| 403013042 | Group member role does not exist |
| 403013043 | Group index rebuilding |
| 403013044 | Group reference lacks required permissions |
| 403013045 | Sub-department does not exist |
| 403013046 | Personal group cannot be transferred to enterprise user |
| 403013047 | Group application unauthorized |
| 403013048 | Unsupported group business identifier |
| 403013049 | Unsupported group type |
| 403013050 | Unsupported group visibility type |
| 403013051 | Unsupported group member type |
| 403013052 | Unsupported group sorting method |
| 403013053 | User's joined group quota exceeded |
| 403013054 | Virtual group already exists |
| 403013055 | Virtual group does not exist |

### Drive Error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400008007 | Duplicate file name |
| 400008009 | File does not exist |
| 400008011 | drive Not exist |
| 400008014 | The task does not exist |
| 400008015 | File name is empty |
| 400008018 | Failed to extract document content |
| 400008019 | Access to the document is prohibited |
| 400008020 | Failed to summarize document content |
| 403008002 | Sharing permanently prohibited |
| 403008003 | The member for the shared link already exists |
| 403008004 | Failed to create the shared link |
| 403008005 | Current link version is too outdated,Please upgrade the client and use the new version link |
| 403008006 | File operation is in progress, please try again later |
| 403008007 | Batch file operation task failed |
| 403008008 | The file already exists. Do you want to overwrite it? |
| 403008009 | File upload is not complete |
| 403008010 | Not a member of the shared link |
| 403008011 | Selected files (folders) are only allowed to copy to this enterprise |
| 403008012 | The selected file (folder) can only be moved to this enterprise |
| 403008013 | The selected file (folder) can only be saved to this enterprise |
| 403008014 | Insufficient space |
| 403008015 | Failed to copy the file. |
| 403008016 | Save as file failed |
| 403008017 | Failed to move files. |
| 403008018 | Failed to update file |
| 403008019 | Failed to upload, Please try again. |
| 403008020 | Failed to download the file. Please try again later |
| 403008021 | File name is overwritten |
| 403008022 | Cannot delete the current version history |
| 403008023 | Invalid operation scene |
| 403008024 | Configuration information does not exist |
| 403008025 | Failed to get application directory |
| 403008026 | Common entry does not exist |
| 403008027 | Failed to decompress file(s) |
| 403008028 | Failed to modify the password for private folder |
| 403008029 | Failed to unlock private folder |
| 403008030 | Failed to lock private folder |
| 403008031 | Private folder is locked. |
| 403008032 | This operation is not supported for private folders |
| 403008033 | Incorrect verification code for private folder |
| 403008034 | Email address is required for binding. |
| 403008035 | Phone number is required for binding. |
| 403008036 | Verifying email address is required |
| 403008037 | The converted file has become a version history |
| 403008038 | Security team encryption in progress |
| 403008039 | Security team decryption in progress |
| 403008040 | The other party has been added. Please wait for the other party to approve |
| 403008041 | Deletion operation is prohibited during file recovery |
| 403008042 | Unsupported file type |
| 403008043 | The version is too low to use the upload feature. Please upgrade |
| 403008044 | Interface version is too low to use. Please upgrade |
| 403008045 | Team member not activated. Please wait for acceptance of the invitation before authorizing enterprise access. |
| 403008046 | This real-name user is disabled for sharing. |
| 403008047 | Server error. Please try again later |
| 403008048 | Not an authorized member of the security documents |
| 403008049 | Application team information not found |
| 403008050 | Associated file information does not exist |
| 403008051 | Cannot retrieve device information. |
| 403008052 | Cannot overwrite third-party files with the same name |
| 403008053 | Team does not belong to this application |
| 403008054 | Storage type not supported |
| 403008055 | Current enterprise is enabled.“Exclusive storage service.”Uploading documents via this client is not supported. Please save locally first. |
| 403008056 | invalid storeid |
| 403008057 | Drive name maximum 240 characters or letters. |
| 403008058 | Drive name cannot contain the following characters: /\;:\*?"\u003c\u003e |
| 403008059 | This feature drive is not available |
| 403008060 | Drive already exists |
| 403008061 | Cannot overwrite with the same name. WpsForm Files |
| 403008062 | Operation in progress, please wait. |
| 403008063 | Drive name minimum 1 characters or letters. |
| 403008064 | Creating roaming records is not allowed for files |
| 403008065 | The file does not support fast upload |
| 403008066 | Team files in the knowledge base cannot be exported. |
| 403008067 | A new team application has been submitted, please wait for administrator approval |
| 403008068 | drive Type Error |
| 403008069 | Moving files from different parent directories is not allowed |
| 403008070 | Current operation is prohibited by organization IP Cannot perform this operation |
| 403008071 | The enterprise administrator has disabled the current operation |
| 403008072 | Unsupported account type |
| 403008073 | Current file (folder) does not support sharing |
| 403008074 | File (folder) creation failed |
| 403008075 | File does not support incremental upload |
| 403008076 | The team administrator has disabled this operation |
| 500008002 | Storage service error |

### Storage-related error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400007014 | Request or file content does not match the hash value |
| 400007015 | Content uploaded is incomplete |
| 404007003 | Chunked upload task does not exist |
| 409007001 | Merging block tasks for chunked upload is in progress |

### Link Error code

| **Error Code** | **Error Message** |
| --- | --- |
| 404353001 | Link does not exist |

### Store error code

| **Error Code** | **Error Message** |
| --- | --- |
| 403419001 | Error querying authorization list |
| 403419002 | Error creating authorization allocation record |
| 403419003 | Error canceling authorization allocation record |
| 403419004 | Error querying authorization allocation record list |
| 403419005 | Eco-partner does not exist |
| 403419006 | Duplicate order request |
| 403419007 | Order creation failed |

### weboffice Collaboration domain error code

| **Error Code** | **Error Message** |
| --- | --- |
| 403410002 | Exceeds the limit |
| 500410002 | Files session Not exist |

### Rights feature error code

| **Error Code** | **Error Message** |
| --- | --- |
| 403420000 | Rights are invalid |
| 403420001 | The benefits have expired |
| 403420002 | Insufficient rights remaining |
| 403420003 | No task permissions |
| 404420000 | The task does not exist |

### mail Error code

| **Error Code** | **Error Message** |
| --- | --- |
| 400415001 | Organization email service is not enabled |
| 400415002 | Email does not exist |
| 400415003 | Email does not exist |
| 400415004 | Draft does not exist |
| 400415005 | Folder does not exist |
| 400415006 | Domain name does not exist |
| 400415007 | Person in charge information does not exist |
| 400415008 | Not supported yet |
| 400415009 | Mail group does not exist |
| 400415010 | Mail parsing failed |
| 400415020 | Email sending failed |
| 400415030 | Attachment size exceeds limit |
| 400415050 | Uploading files of this type is prohibited |
| 400415060 | Email address is already in use |
| 400415061 | Email name is already in use |
