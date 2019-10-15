# General
When downloading data a few things have to taken into consideration:

First and foremost **data can only be downloaded once**! Because of a firmware-limitation all downloaded data will be deleted as soon as its download is finished.
Before the actual download starts, the app checks which types of data it can find on the device. In some cases (for example when the device was configured by another phone) the app will find data-routes that can not automatically be classified and will ask you to classify it.
The important thing to note is that **only data that was listed before will be stored on the phone and only in the classified form**. If there are other types of data on the device, they will be deleted while downloading! Also, if data is incorrectly classified, the resulting log file may be unusable.

Secondly the device has no inbuilt clock, meaning that all timestamps are actually calculated by the phone. When the device was rebooted for whatever reason (for example because it lost power), it is very likely that timestamps become faulty because the phone will not be able to calculate the time differences properly.
This also means, that when the clock on the phone was changed after configuring the device, timestamps in the data will be influenced.

Lastly, when changing the configuration of the device, all already existing log data may become faulty.

# Output-Files explained