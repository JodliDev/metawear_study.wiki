# When programing a device generally use _New_ instead of _Continue_
You can either use _New_ or _Continue_ when configuring a device.
When using _New_ all configurations on the board will be reset.
Using _Continue_ has a few drawbacks when configuring the device:
* Certain configurations can only be removed by reseting the whole device. They will not interfear with the currentconfigurations but may need additional resources on the board.
* Configurations that have been created by another phone will not show up in the app and will not be removed unless the device has been reset.

# All configurations will be lost when the device looses power
The configuration is saved on volatile storage, meaning that **when the device looses power, its configuration will be lost**. You can save the button configuration by using a macro, which is saved on the non-volatile storage.

# Download-timings my be faulty when the device has lost power
The device itself has no inbuilt clock, meaning that all timestamps are calculated when data is downloaded. In case the device has lost power, all timestamps before the device lost power should still be correct but all data that where created after the power loss may have faulty timestamps (until the device is reconfigured).
Also, when the clock on the phone was changed after configuring the device, timestamps in the data will be influenced.

# TimeoutException
When the device is out of resources and the app fails to successfully end the configuration, a TimoutException will show up in the logs. Unfortunately the same error also occurs when the configuration failed because there where issues with the connection meaning that it is sometimes har to tell if the configurations failes because the device is out of resources, the connection was faulty, the device is crashed or other reason.

# The Gyro-sensor is used for randomisation
The MetaMotion R has no randomisation capabilities. For that reason we use the data of the gyro-sensor to create "very random" behavior. Because of this, old devices without a Gyro-sensor can not use Random Timers and also the gyro-sensor can not be used for other purposes as well.

# Firmware versions below 1.4.5
There is a bug in old versione of the MetaWear firmware. It is not advisable to use bings with a firmware below 1.4.5 because span of timers on the device can randomly change drastically under certain conditions.

See <https://mbientlab.com/community/discussion/comment/8251/#Comment_8251>
