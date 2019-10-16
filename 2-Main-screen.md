[[/images/main_screen.jpg|Main screen]]
This is the starting screen you are presented with when opening the app.

## (1) Connect to a device
This is the main way to work with a device. When connected to a device you can change its configurations, download or delete its saved log data or export its configuration into an external file (See [When connected to a single device](3.0-When-connected-to-a-single-device)).

## (2) Configure multiple devices
The option is meant for transferring the same configuration to multiple boards at the same time. In order to use this option, you have to create a JSON-file first by exporting the configuration from a device (see [Export](3.0-When-connected-to-a-single-device#7-export)). After choosing "Configure multiple devices" you will be asked to load a configurations file. Every device you connect to, will automatically be configured with the configuration from that file.

## (3) Backup
You can backup all device states that are saved in the app. Only the phone that started the configuration of a device can view and continue its configuration. Meaning, that when you connect a different phone to an already configured device, you will not be able to see its configurations and you need to first reset the device in order to configure it further or download its data. By using a backup from the original phone, you can circumvent this limitation.

## (4) Restore
Here you can load the board states from a file. Please note, that all board states that are currently saved in the app will be deleted first.

## (5) Server backup
When provided with a server-url, the app will automatically upload all datafiles and app state backups (state backups will be uploaded every time you disconnect from a board. For more details read [Automatically uploading data to a server](5-Automatically-uploading-data-to-a-server)