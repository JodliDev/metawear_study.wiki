# General remarks

When downloading data, a few things have to be taken into consideration:

* **Data can only be downloaded once**! Because of limitations of the device itself, all downloaded data will be deleted as soon as its download has finished.

* When downloading data, only logs that fit to the current configuration of the device can be "seen" by the app. In other words, logs that were created with a different (older) configuration, are very likely to be lost when downloading the data. Also it is possible that logs from a different configuration will have faulty values.
For this reason, **it is advisable to always download data from the same phone (or by using its backup) that has created the configuration for these data**.

* Before the actual download starts, the app checks which types of data it can find on the device. **If there are other types of data on the device, they will not be downloaded and will be deleted instead**. In some cases, (for example, when the device was configured by another phone) the app will find data routes that can not automatically be classified and will ask you to classify them. If data is incorrectly classified the resulting values may be unusable (but normally the data type is checked while downloading).

* The device itself has no inbuilt clock, meaning that all time stamps are calculated when data is downloaded. In case the device has lost power, all data that was created after the power loss, may have faulty time stamps (until the device is reconfigured).
Also, when the clock on the phone was changed after configuring the device, time stamps will be influenced as well.

* When changing the configuration of the device, all already existing log data may become faulty.


* If the app finds data routes for the accelerometer and the button, it shows the option to _combine data from button and acceleration into an additional file_.
When this option is checked, an additional file (either _btn_count_acceleration_ or _btn_length_acceleration_) will be created where data from the button and the related data from the accelerometer will be combined together. Additionally, when multiple data entries from the accelerometer belong to a single data entry from the button, their calculated mean and standard deviation will be added to this file as well.

# Output files explained

All data will be saved in CSV-format (separated by semicolon).
Depending on the data type, there will be different columns, but all files will at least have the following columns:

* **mac**: the MAC address of the device.
* **date_formatted**: The formatted date string calculated from the time stamp (its formatting depends on the settings of your phone).
* **time_formatted**: The formatted time string calculated from the time stamp (its formatting depends on the settings of your phone).
* **timestamp**: The time stamp in miliseconds for the data entry (be aware that some software, for example most R packages, uses time stamps based on seconds; see <https://en.wikipedia.org/wiki/Unix_time>).

## Different output files

Depending on the data route, different output files are created:
* [bing_battery](#Columns-for-bing_battery): Contains logs of the battery charge (only created by timers).
* [acceleration](#Columns-for-acceleration): Contains data from the accelerometer (will be created when the option _Log acceleration_ in the button configuration is checked).
* [btn_count](#Columns-for-btn_count): Contains the number of button presses in succession (will be created when the option _Log number of button presses_ in the button configuration is checked).
* [btn_length](#Columnsfor-btn_length): Contains the duration of each button press (will be created when the option _Log length of button presses_ in the button configuration is checked).
* [btn_count_acceleration](#Columns-for-btn_count_acceleration): Contains the data from btn_count an acceleration combined with some additional computations.
* [btn_length_acceleration](#Columns-for-btn_length_acceleration): Contains the data from btn_length and acceleration combined.

### Columns for bing_battery

* **battery_percent*: The remaining battery charge in percent.
* **battery_voltage*: The remaining battery charge in Volt.

### Columns for acceleration

* **x_axis**, **y_axis**, **z_axis**: The value that was logged from the device.
* **x_angle**: The angle of the device calculated by the app, using the formula: _atan(x / &radic;(y&sup2; + z&sup2;) ) * 180 / PI_.
* **y_angle**: The angle of the device calculated by the app, using the formula: _atan(y / &radic;(x&sup2; + z&sup2;) ) * 180 / PI_.
* **z_angle**: The angle of the device calculated by the app, using the formula: _atan(z / &radic;(x&sup2; + y&sup2;) ) * 180 / PI_.

### Columns for btn_count

* **press_count**: The number of button presses in succession.

### Columns for btn_length

* **press_ms**: How long the button was pressed down (in miliseconds).

### Columns for btn_count_acceleration

* see [Columns for btn_count](#Columns-for-btn_count) and [Columns for acceleration](#Columns-for-acceleration)
* **acc_data_count**: The number of acceleration entries which belong to a button entry (normally, this should be the same number as press_count if the button was not pressed very quickly)
* **first_acc_timestamp**: The time stamp of the first acceleration entry that was found.
* **x_mean**, **y_mean**, **z_mean**: The calculated mean for the axis value from all matching acceleration entries.
* **x_std**, **y_std**, **z_std**: The standard deviation for the axis value from all matching acceleration entries.
* **x_min**, **y_min**, **z_min**: The lowest axis value from all matching acceleration entries.
* **x_max**, **y_max**, **z_max**: The highest axis value from all matching acceleration entries.

### Columns for btn_length_acceleration

* see [Columns for btn_count](#Columns-for-btn_count) and [Columns for acceleration](#Columns-for-acceleration)/[Columns for btn_count_acceleration](#Colums-for-btn_count-acceleration).


