# General

When downloading data, a few things have to taken into consideration:

* **Data can only be downloaded once**! Because of limitations of the device itself all downloaded data will be deleted as soon as its download is finished.

* When downloading data, only logs that fit to the current configuration of the device can be "seen" by the app. In other words, logs that where created in a different (older) configuration, are very likely to be lost when downloading the data. Also, timestamps are calculated by the app and are not stored on the device itself. Because of this, logs that were created with a different configuration most likely will have faulty timestamps.
For this reason, **it is adviseable to always download data from the same phone (or by using its backup) that has created the configuration for these data**.

* Before the actual download starts, the app checks which types of data it can find on the device. **If there are other types of data on the device, they will not be downloaded and will be deleted instead**. In some cases (for example when the device was configured by another phone) the app will find data-routes that can not automatically be classified and will ask you to classify it. If data is incorrectly classified, the resulting values may be unusable.

* The device itself has no inbuilt clock, meaning that all timestamps are calculated when data is downloaded. In case the device has lost power, all timestamps before the device lost power should still be correct but all data that where created after the power loss may have faulty timestamps (until the device is reconfigured).
Also, when the clock on the phone was changed after configuring the device, timestamps in the data will be influenced.

* When changing the configuration of the device, all already existing log data may become faulty.


> If the app finds data-routes for the accelerometer and the button, it shows the option to _combine data from button and acceleration into an additional file_.
When this option is checked, an additional file (either _btn_count_acceleration_ or _btn_length_acceleration_) will be created where data from the button and the related data from the accelerometer will be combined together. Additionally, when multiple datasets from the accelerometer belong to a single dataset from the button, their calculated mean and standard deviation will be in this file as well.

# Output-Files explained

All data will be saved in CSV-format (seperated by semicolon).
Depending on the datatype, there will be different columns, but all files will at least have the following columns:

* **mac**: the mac-address of the device.
* **date_formatted**: the formated date-string calculated from the timestamp (its formating depends on the settings of the phone).
* **time_formatted**: the formated time-string calculated from the timestamp (its formating depends on the settings of the phone).
* **timestamp**: the timestamp in milliseconds for the dataset (see <https://en.wikipedia.org/wiki/Unix_time>).

## Different output files

Depending on the data-route, different output files are created:
* [acceleration](#acceleration): contains data from the accelerometer (will be created when the option _Log acceleration_ in the button configuration is checked).
* [btn_count](#Columns-for-btn_count): contains the number of button presses in succession (will be created when the option _Log number of button presses_ in the button configuration is checked).
* [btn_length](#Columnsfor-btn_length): contains the length of how long the button was pressed down for each button press (will be created when the option _Log length of button presses_ in the button configuration is checked).
* [btn_count_acceleration](#Columns-for-btn_count_acceleration): contains the data from btn_count, acceleration combined with some additional computations.
* [btn_length_acceleration](#Columns-for-btn_length_acceleration): contains the data from btn_length and acceleration combined.


### Columns for acceleration

* **x_axis**, **y_axis**, **z_axis**: The value that was logged from the device.
* **x_angle**: The angle of the device calculated by the app, using the formular: _atan(x / &radic;(y&sup2; + z&sup2;) ) * 180 / PI_.
* **y_angle**: The angle of the device calculated by the app, using the formular: _atan(y / &radic;(x&sup2; + z&sup2;) ) * 180 / PI_.
* **z_angle**: The angle of the device calculated by the app, using the formular: _atan(z / &radic;(x&sup2; + y&sup2;) ) * 180 / PI_.

### Columns for btn_count

* **press_count**: the number of button presses in succession.

### Columns for btn_length

* **press_ms**: how long the button was pressed down (in milliseconds)

### Columns for btn_count_acceleration

* see [Columns for btn_count](#Columns-for-btn_count) and [Columns for acceleration](#Columns-for-acceleration)
* **acc_data_count**: the number of acceleration-datasets which belong to the button-dataset (nomrally this should be the same number as press_count if the button was not pressed very quickly)
* **first_acc_timestamp**: the timestamp of the first acceleration-dataset that was found
* **x_mean**, **y_mean**, **z_mean**: the calculated mean for the axis-value from all matching acceleration-datasets
* **x_std**, **y_std**, **z_std**: the standart deviation for the axis-value from all matching acceleration-datasets
* **x_min**, **y_min**, **z_min**: the lowest axis-value from all matching acceleration-datasets
* **x_max**, **y_max**, **z_max**: the highest axis-value from all matching acceleration-datasets

### Columns for btn_length_acceleration

* see [Columns for btn_count](#Columns-for-btn_count) and [Columns for acceleration](#Columns-for-acceleration)


