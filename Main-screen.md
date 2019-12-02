[[/images/main_screen.jpg|Main screen]]

This is the starting screen you are presented with when opening Metawear Admin.

## (1) Connect to a device
When connected to a device, you can change its configurations, download or delete its saved log data or export its configuration into an external file (See [When connected to a single device](When-connected-to-a-single-device)).

## (2) Configure multiple devices
This option is meant for transferring the same configuration to multiple devices at the same time. In order to use that option you need a configuration file which you get by exporting the configuration from a device (see [Export](When-connected-to-a-single-device#7-export)).
After choosing _Configure multiple devices_ you will be asked to load up a configuration file. Every device you connect to will automatically be configured with the configuration from that file.

## (3) Backup
You can backup all device states that are saved in the app. Only the phone that started the configuration of a device can view and continue its configuration. This means that when you connect a different phone to an already configured device, you will not be able to see its configuration. First, you will need to reset the device in order to configure it further or download its data from the second phone. By using a backup from the original phone, you can circumvent this limitation.

## (4) Restore
Here you can load board states from a backup. Please note that all board states currently saved in the app will be deleted first.

## (5) Server backup
When provided with a server URL, the app will automatically try to upload all data files and app state backups (for more details read [Automatically uploading data to a server](Automatically-uploading-data-to-a-server))