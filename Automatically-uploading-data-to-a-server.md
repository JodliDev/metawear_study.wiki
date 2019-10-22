On the main page of the app you can provide an url to a server-address. MetaWear Admin will automatically try to upload all data to this server-address.

> When providing the following url: www.example.com/somefolder
> MetaWear Admin will assume that the follwing url exists: https://www.example.com/somefolder/wearable_sync.php

> When providing the following url: www.example.com/somefolder/other_name.xyz
> MetaWear Admin will assume that the follwing url exists: https://www.example.com/somefolder/other_name.xyz

The server must be able to accept all sent data. The easiest way to do that, is to copy both files in the backend-folder (XXX) to your server location.

# The backend folder
(XXX)

## wearable_sync.php (XXX)
This file will accept and store all data sent to the server. If not existing, it will create a new folder named _wearable_data_ where all data will be stored into.

## .htaccess (XXX)
This file makes sure that all data in the automatically created folder _wearable_data_ can not be accessed from outside to protect you participants data.
You will need to access the file structure of your server via FTP or other means to download uploaded data.


# Server-requirements
Your server needs to support PHP and PHP needs to have permission to create files and folders (on a linux-server, also make sure that the folder containing _wearable_sync.php_ has set the correct permissions as well).
It also needs to support htaccess-files or you need to make sure that the automatically created _wearable_data_-folder is not accessible from outside to protect your participants data!


# Behavior of Wearable Admin
Wearable Admin will try to automatically upload log-data-files whenever you successfully download data from a device.
It will also upload an app-backup whenever you disconnect from a device.
* When uploading fails, Wearable Admin will **not** try again at a later time meaning that this file will just be skipped.
* Also syncing with the server is **one way**. Data will automatically be uploaded but never be downloaded
* No data will ever be deleted on the server. If you wish to delete files from the server you will have to do that manually by yourself.