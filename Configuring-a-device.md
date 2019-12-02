Configuring the device can become tricky because of its very limited resources. Especially, when adding Bings it is very possible that you will reach its limitations quickly (if that happens you will get an error called _TimeoutException_). Depending on the button configuration, the number of Bings and whether you set a Reminder or Random Timer, you may only be able to configure one to seven Bings.
Also, the configuration is saved to a volatile storage, meaning that **when the device loses power, its configuration will be lost** (see [Battery life](Things-to-look-out-for#battery-life)). You can save the button configuration by using a macro, which is saved on the non-volatile storage.

> Be aware, that the app is not able to check the current configuration of the device but rather remembers it from last time by saving it on the phone. This can cause troubles if the original configuration is lost (e.g., due to power loss) or changed (e.g, due to a new configuration by another phone): As your phone is not able to detect such deviations, it will wrongfully show the device's old configuration!

On the configuring screen there are three tabs where different configurations can be set: [Bings](#bings), [Button](#Configuring-the-button) and [On reboot](#Adding-a-Boot-Macro).

# Bings

[[/images/configuring_bings.jpg|Adding Bings]]

This screen has three main functions: Adding Bings, Reminder and Random Timer.


## (1) How to add Bings

Bings are notifications that will be triggered daily at a certain time of day. They can also trigger a Reminder and / or Random Timer.
They can serve as a notification by using the vibration motor and / or LED or can be "silent" and only trigger a Reminder or Random Timer.
> Since MetaWear devices do not have a built-in clock, Bings are implemented by creating two timers. The actual Bing timer fires every 24 hours indefinitely. Another timer "positions" the 24-hour timer to the right time of day.
> The "positioning" timer is only used once and the app will automatically remove it (when it is connected) as soon as the Bing has started. This will set free some resources on the device.

> Changes in summer-, wintertime or time zones are *not* taken into account.


## (2) How to add Reminder

Reminders have to be initiated by a Bing and serve to remind a participant to react to the Bing. A Reminder will either be repeated a set number of times or indefinitely until the button is pressed.

## (3) How to add Random Timer

Random Timers are meant to be used as an extension of a Bing to randomize the time of a notification. Normally, you would create one or several "silent" Bings (without vibration or LED) that will start a Random Timer.

When creating a Random Timer, you will be asked to set a time frame and the number of possible points in time. The time frame is divided by the given number of possible points in time. When the Random Timer is started one of these points in time is chosen for the Bing to fire.

> ### Example:
> Number of points in time: 4
>
> Provided time frame: 1 hour
>
> The Bing will fire at random either after 15, 30, 45 or 60 minutes.

**Note that the Random Timer can only run once at a time. If it is started by several Bings at overlapping times, its behavior is undefined.**


# Configuring the button

You can set a variety of different feedback and logging options.

It is also possible to define if the current selected button configuration should be saved as a macro to be restored in case the device reboots (meaning that the button configuration will not be lost when the device loses power - as it normally would be). 
> You can only save the button configuration as macro once. If you want to change it you have to reset the whole device first.

## Logging

You can define that when the button is pressed down, the current acceleration of the device is saved into the internal storage of the device.
Also, you can either log how long the button was pressed down each time (in miliseconds) or how many times the button was pressed in succession (in an interval of three seconds).

## Button feedback

Depending on the selected logging features different kinds of options for feedback are available.
If you selected to log the _number of button presses_, you can predefine feedback for when the 3-second interval has ended.
You can also set that the color of the LED changes depending on the number of clicks (cycling through green, blue, and red).

When you have selected to log the _length of button presses_, you can define that the LED should be activated for as long as the button is pressed down (instead of the default blinking).

## Button feedback when battery is low

You can define that the button feedback should be dependent on the battery level. When the battery level falls below defined a threshold the normal feedback for pressing the button is then replaced by a different feedback.

# Adding a Boot Macro

Sometimes it is important to inform the user when the device was rebooted and lost its configuration (for example, to signal that the Bings have stopped working). You can set a Boot Macro that will give feedback as soon as the device (re)boots.