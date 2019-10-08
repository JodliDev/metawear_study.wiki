Configuring the device can become tricky because of its very limited resources. Especially when adding Bings it is very much possible that you will reach its limitations quickly. Depending on how many Button-functions you use

# Adding bings
This screen has three main functions: Bings, Reminder and Random Timers.
For Bings, Reminders and Random Timers you can choose to log the current battery level and timestamp each time it is fired.

## Bings
Bings are notifications that will be triggered regularly at a certain time of day. If chosen, they can also trigger a Reminder and / or Random Timer.
They can serve as a notification by using the vibration motor and / or LED or can be "silent" and only trigger a Reminder or Random Timer.
> Since MetaWear-devices dont have a built in clock, Bings are implemented by creating two timers. The actual Bing-timer fires every 24 hours indefinitely. Another timer "positions" the 24hour-timer to the right time of day.
> The "positioning"-timer is only used once and the app will automatically remove it (when it is connected) as soon as the Bing has started. This will free up some resources on the device.


## Reminder
Reminders are meant to be started by a Bing and serve to remind a participant to react to the Bing. A Reminder will be either repeated a set number of times or indefinitely until the button is pressed.

## Random Timers
Random Timers are meant to be used as an Extension of a Bing to randomize the time of a notification. Normally, you would create one or several "silent" Bings (without vibration or LED) that will start a Random timer.
When creating a Random timer you will be asked to provide a timeframe and the number of possible points in time.  When the random timer is started, one of these points in time is chosen at random and after this time the Random Timer fires.
> ### Example:
> Number of points in time: 4
> Provided timeframe: 1 hour
> The Random Timer will fire either after 15, 30, 45 or 60 minutes.

**Be aware that the random timer can only run once at a time. If it is started by several Bings at overlapping times, the behavior is undefined.**


# Configuring the button


# Adding a boot macro