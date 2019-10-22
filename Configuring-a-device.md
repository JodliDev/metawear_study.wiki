Configuring the device can become tricky because of its very limited resources. Especially when adding Bings it is very much possible that you will reach its limitations quickly (if that happens, you will get an error called _TimeoutException_). Depending on the button-configuration and the number of used Bings and if you set a Reminder or Random Timer, you may only be able to configure one to seven Bings.
Also, the configuration is saved on volatile storage, meaning that **when the device looses power, its configuration will be lost**. You can save the button configuration by using a macro, which is saved on the non-volatile storage.

> Be aware that the app is not able to check the current configuration of the board but rather remembers it from last time by saving it on the phone. This means that when you configure a device on one phone and then the configuration is changed elsewhere (either because the device lost power for a while or it was configured by another phone), the phone will still show the boards old configuration and will not realize the changes!

In the configuring screen there are three tabs where different configurations can be set: [Bings](#bings), [Button](#Configuring-the-button) and [On reboot](#Adding-a-Boot-Macro).

# Bings

[[/images/configuring_bings.jpg|Adding Bings]]

This screen has three main functions: Bings, Reminder and Random Timers.
You can choose for each seperately to log the current battery level and timestamp each time it is fired.


## (1) Adding Bings

Bings are notifications that will be triggered regularly at a certain time of day. If chosen, they can also trigger a Reminder and / or Random Timer.
They can serve as a notification by using the vibration motor and / or LED or can be "silent" and only trigger a Reminder or Random Timer.
> Since MetaWear-devices dont have a built in clock, Bings are implemented by creating two timers. The actual Bing-timer fires every 24 hours indefinitely. Another timer "positions" the 24hour-timer to the right time of day.
> The "positioning"-timer is only used once and the app will automatically remove it (when it is connected) as soon as the Bing has started. This will free up some resources on the device.

> Changes in summer-, wintertime or timezones are *not* considered.


## (2) Reminder

Reminders are meant to be started by a Bing and serve to remind a participant to react to the Bing. A Reminder will be either repeated a set number of times or indefinitely until the button is pressed.

## (3) Random Timers

Random Timers are meant to be used as an Extension of a Bing to randomize the time of a notification. Normally, you would create one or several "silent" Bings (without vibration or LED) that will start a Random timer.
When creating a Random timer you will be asked to provide a timeframe and the number of possible points in time. The timeframe is divided by the given number of possible points in time and when the random timer is started, one of these points in time is chosen at random and after this time the Random Timer fires.

> ### Example:
> Number of points in time: 4
> Provided timeframe: 1 hour
> The Random Timer will fire at random either after 15, 30, 45 or 60 minutes.

**Note that the random timer can only run once at a time. If it is started by several Bings at overlapping times, its behavior is undefined.**


# Configuring the button

You can set a variety of different feedback- and logging-options.

It is also possible to define if the current selected button configuration should be saved as a macro and will be restored when the device reboots (meaning that the button configuration will not be lost when the device looses power - as it normally would be). 
> You can only save the button configuration as macro once. If you want to change it, you have to reset the whole device first.

## Logging

You can define that everytime the button is pressed down, the current acceleration of the device is saved into the internal log of the device.
Also, you can either log the length of time everytime the button was pressed down (in miliseconds) or how many times the button was pressed in succession (in an interval of three seconds).

## Button feedback

Depending on the selected logging features,  different kind of options for feedback are available.
When you selected to log the _number of button presses_, you can define feedback for when the 3 seconds interval has ended.
You can also set that the color of the LED changes depending on the number of clicks (cycling through green, blue and red).

When you selected to log the _length of button presses_ you can define that the LED should be activated for as long as the button is pressed down (instead of the default blinking).

##Button feedback when battery is low

You can define that the button feedback is dependent on the battery level. When the battery level falls below a threshold, the normal feedback for pressing the button is then replaced by different feedback.

# Adding a Boot Macro

Sometimes it is important to inform the user when the device was rebooted and lost its configuration (for example, to signal that the Bings have stopped working). You can set a Boot Macro that will give feedback as soon as the device (re)boots.