# When programing a device generally use _New_ instead of _Continue_
You can either use _New_ or _Continue_ to configure a device.
When using _New_ all configurations on the board will be reset.
When using _Configure_ you can view and change the current configuration on the board.
Using _Continue_ has a few drawbacks when configuring the device:
* Certain configurations can only be removed by reseting the whole device. They will not interfere with the current configurations, but may need additional resources on the board.
* Because there is no way to actually check the configuration of the device, the current state of the device is just saved inside the app and loaded when the board is connected again. But if the device lost power or was configured by another phone, all displayed configuration may not be correct.
* Configurations that have been created by another phone will also not be removed unless the device has been reset.

# Battery life
In general the device should have a battery life of about on week (depending on its configuration and use). When you need to use the device for a longer period of time, it is essential that you make sure that it does not loose power (by recharging) for two reasons:

## All configurations will be lost when the device looses power
Configuration are saved on volatile storage, meaning that **when the device looses power, its configuration will be lost**. You can save the button configuration by using a macro, which is saved on the non-volatile storage.

## Download-timings my be faulty when the device has lost power
The device itself has no inbuilt clock, meaning that all timestamps are calculated when data is downloaded. In case the device has lost power, all data that was created after the power loss, may have faulty timestamps (until the device is reconfigured).
Also, when the clock on the phone was changed after configuring the device, timestamps will be influenced as well.

# TimeoutException
When the device is out of resources and the app fails to successfully end the configuration, a TimoutException will show up in the logs. Unfortunately the same error also occurs when the configuration failed because there where issues with the connection. Because of that, it is sometimes hard to tell if the configuration failes because the device is out of resources, the connection was faulty, the device has crashed or other for another reason.

# The Gyro-sensor is used for randomisation
The MetaMotion R has no randomisation capabilities. For that reason MetaWear Admin programs the device to use the data of its gyro-sensor to create "very random" behavior. Because of this, old devices without a Gyro-sensor can not use Random Timers and also the gyro-sensor can not be used for other purposes as well.

# Firmware versions below 1.4.5
There is a bug in old versions of the MetaWear firmware. It is not advisable to use bings on devices with a firmware below 1.4.5 because their timings can randomly change drastically under certain conditions.

See <https://mbientlab.com/community/discussion/comment/8251/#Comment_8251>
