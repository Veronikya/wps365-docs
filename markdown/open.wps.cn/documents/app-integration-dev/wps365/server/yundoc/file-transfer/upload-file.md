原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/file-transfer/upload-file

# Upload Object File

Upload Files in Three Steps:
1, Use[Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file)Interface, Get Information for Uploading File
📌 **2Construct through the upload information of the interface response body. HTTP Request to upload entity file to cloud storage.**
3, Use[File Upload Completed](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/complete-upload-file)Interface, Submit Upload Completion Information

## Request Description

| **Request Address** | [Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file)Address Returned by Interface url |
| --- | --- |
| **Request Method** | **[Request File Upload Information](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file)Method Returned by Interface method** |
| **Signature Method** | [KSO-1](/documents/app-integration-dev/wps365/server/api-description/signature-description) |
| **Permission Request** | Query and manage files (application authorization) `kso.file.readwrite`Query and manage files (user authorization) `kso.file.readwrite` |

## Request HeadersHeader)

See More Detailed Response Body Parameters Information:[Request File Upload Info Interface Response Body](/documents/app-integration-dev/wps365/server/yundoc/file-transfer/get-upload-file#desc-rich-text)

## Request BodyBody)

File Content (File Stream)

## Response BodyResponse)

Storage return results are inconsistent. Please identify the required parameters for the next step based on the actual storage.`etag` Typically Lies In header In.
