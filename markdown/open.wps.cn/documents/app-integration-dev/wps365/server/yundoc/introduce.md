原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/yundoc/introduce

# Overview of Cloud Document Business Domain

## Cloud Document Overview

Cloud Document Refers ToWPSOnline documents provided. Enterprises can create documents online or upload local files to cloud space. While ensuring centralized storage and secure management of enterprise documents, it also enables multi-device synchronization and multi-user online collaborative editing, greatly improving daily work efficiency.

Cloud documents also provide comprehensiveWPS 365 OpenAPIThrough interface integration, functionalities that can be implemented include but are not limited to:

* Create File Storage Space
* Upload, Download, Copy, Move Cloud Files
* Share file
* Manage File Permissions
* ...

## Terminology Explanation

### Driver Disk

Driver Disk, czyliDrive(drive\_idA drive is the basic unit for organizing files, which can be understood as file space, like team space. A file can only exist in one drive.

![UEPN5XBBACABC](https://cloudcdn.qwps.cn/open/_img/f1ac7f5138.png)
### Files

File, orfile(file\_idIt is a broad concept, including files, folders, or any unit stored in the drive disk.file\_id"Return in [String] form, it is a mixture"id(UniqueID)

file\_idYou can also refer to **Parent Directoryid(parent\_id)**, if it is the root directoryparent\_id Can send“0”

![GTM55XBBACQB2](https://cloudcdn.qwps.cn/open/_img/6106e4b1ff.png)
### Identity Ownership

Allotee is used to describe an identity, commonly used to specify the ownership of a drive. It typically appears in pairs as **allotee\_id** and **allotee\_type**. The content of allotee\_id depends on the allotee\_type; that is, when allotee\_type is user/group/app, the allotee\_id will be user\_id/group\_id/app\_id.

### Team Drive, Personal Drive, Application Drive

* **Team Drive**: The ownership of the drive belongs to the user group,allotee\_type=group. Members of the user group can operate files in the team drive according to their permissions. A team drive and user group together form**Document Library**, usually displayed here.

![LY2UVHBAAAQBA](https://cloudcdn.qwps.cn/open/_img/f7589be376.png)
* **Personal Drive**: The drive belongs to the user,allotee\_type=user. A Personal Drive is a drive owned by the user, and others can only access files through shareable links, most commonly“Personal Space”, one copy per person.
* **Application Drive**: The drive belongs to the application,allotee\_type=app. An Application Drive is similar to a Personal Drive; it is owned by the application identity, and others can only access files through shareable links. Currently, the Application DriveUIhas no display interface and can only be operated at the API level.

### Document Library

A Document Library is the combination of a user group and a drive, which means“Team Space”, it has members and can also operate documents.

* Document Library, Drive, User Group Their previous relationship was like this:

	+ If you want to collaborate on files with group members, you can directly create a document library. This way, you have a document library.1(Includes a user group and a drive.)
	+ If you initially only want to create a member collection without involving file operations, you can first create a user group. This gives you a user group.2
	+ If you already have a user group and need to operate files, you can2create a new drive under the user group. This way, you have a document library.2
* The document library list corresponds toUIThe interface is displayed here.

![XB3QZXJBADQGO](https://cloudcdn.qwps.cn/open/_img/9552ae84b6.png)
* Only enterprise regular users can create document libraries, meaning that during API calls, user authorization is required. Application identities can only create application drives for storing files, not document libraries.
