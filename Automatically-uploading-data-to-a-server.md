This section is meant for people with at least minimum knowledge about server administration.

On the main page of the app you can provide an URL to a server address. MetaWear Admin will automatically try to upload all data to this server address. In order to use this feature, you need to set up a suitable server structure yourself.
The server needs to be able to interpret PHP scripts and it is recommended that it can also handle htaccess-files.


Device state backups will be uploaded every time you disconnect from a device. Downloaded log data will be uploaded as soon as they are downloaded successfully.
* Every upload will only be triggered once. When uploading fails, MetaWear Admin will **not** try again at a later time, meaning that this file will just be skipped.
* Also, syncing with the server is **one-way**. Data will automatically be uploaded but never be downloaded.
* No data will ever be deleted on the server. If you wish to delete files from the server, you will have to do that manually by yourself.


> When providing the following URL: www.example.com/somefolder
> MetaWear Admin will assume that the following URL exists: https://www.example.com/somefolder/wearable_sync.php

> When providing the following URL: www.example.com/somefolder/other_name.xyz
> MetaWear Admin will assume that the following URL exists: https://www.example.com/somefolder/other_name.xyz

The server must be able to accept all sent data. The easiest way to do that, is to copy both files in the backend folder (XXX) to your server location.

# The backend folder
(XXX)

## wearable_sync.php (XXX)
This file accepts and stores all data sent to the server in a folder named _wearable_data_. If this folder does not exist, it will automatically be created.

## .htaccess (XXX)
This file makes sure that all data in the automatically created folder _wearable_data_ can not be accessed by third parties to protect your participants' data.
You will need to access the file structure of your server via FTP or other means to download uploaded data.


# Server requirements
Your server needs to support PHP, and PHP needs to have permission to create files and folders (on a Linux server, also make sure that the folder containing _wearable_sync.php_ has set the correct permissions).
It also needs to support htaccess files. If not, you need to make sure that the automatically created _wearable_data_ folder is not accessible by third parties to protect your participant's data!