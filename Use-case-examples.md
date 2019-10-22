# Adding a random notification

> We will add a notification that will fire twice at random between 13:00 and 21:00. The time of the notifications will be logged.
> Also, the notification will be repeated every 10 minutes until the user reacts by pressing the button.

After you have connected to the device, press _New_ on the overview screen.

[[/images/usecase_notification/bing_main.jpg]]

If not already selected, select the first tab named _BING_. There, you first have to create a Reminder, then a Random Timer and then add two Bings.
The order we add the Reminder, Random Timer and Bings is important because the Random Timer needs to start the Reminder (which needs  to already exist at that point, and the Bings need to start the Random Timer (which needs to exist at that point as well).
Having to fire twice in a single timespan is a challenge because the board can only fire once per timespan. To overcome that problem, we will use a 4 hour Random Timer twice (which sums up to 8 hours).
The first possible point in time for the first random notification can be at 13:10 and the last at 17:00.
The first possible point in time for the second random notification can be at 17:10 and the last at 21:00.


## (1) Creating the Reminder

[[/images/usecase_notification/reminder.jpg]]

> The Reminder is started by the Random Timer and will be fired every 10 minutes. It is stopped as soon as the user presses the button. You can either provide the number of iteration until the reminder should stop by itself (if the user has not pressed the button), or if you enter _0_, the reminder will never stop unless the user presses he button.
At first we have to create a Reminder.
We want to log the timings of the reminder on top of the timings of the notifications, so we check the option _Log timestamp and battery state_ for the Reminder.


## (2) Creating the Random Timer

[[/images/usecase_notification/random_timer.jpg]]

> The Random Timer will be started by the Bings. Its sole responsibility is to select a random point in time from a given timespan.The Random Timer by itself does nothing. It needs to be started by a Bing.
The number of possible points in time decides the precision of the Random Timer. The timeframe will be divided by this number and one if these points in time will be chosen at random.
We will use 24 possible points in time in a timeframe of 4 hours. This means that the randomly chosen point in time can be every ten minutes (4 hours = 240 minutes, 240 / 24 = 10 minutes).

Since we want to log the time of the notification, we will check the option _Log timestamp and battery state_.
Also, since we want to have a Reminder if the user does not react by pressing the button we also check the option "Add Reminder".


## (3) Adding Bings

[[/images/usecase_notification/bing2.jpg]]

Remember that we want to have two random notifications in the timespan from 13:00 to 21:00. We created a Random Timer for the period of 4 hours. We will start this Random Timer at 13:00 and again at 17:00. This means that we will have on random notification from 13:00 to 17:00 and one from 17:00 to 21:00.
The Bings itself only exist for starting the Random Timer, meaning that they will be silent (without LED or vibration feedback).


## Finished

[Download the configuration](files/notification_configuration.json)
The screen with all configurations should look like this:

[[/images/usecase_notification/done.jpg]]


# Configuring the button

> We will create a button configuration where the device logs the number of button presses in succession aswell as the current acceleration for each button press.
> Also, when the battery level is above 25 percent, the color of the LED will change color depending on the number of button presses.
> When the battery level falls below 25 percent, the LED should instead blink red and the device will vibrate for 5 seconds.
> We will also make sure that the button configuration will not be removed when the device looses power.

After you have connected to the device, press _New_ on the overview screen.
Then you have to select the second tab called _BUTTON_.

[[/images/usecase_button/tab_button.jpg]]

Press _CONFIGURE BUTTON_

## Define logging

[[/images/usecase_button/button_logging.jpg]]

Check the options _Log acceleration_ (1) and _Log number of button presses_ (2).
Also check the option _Restore this button configuration automatically when device reboots_ at the bottom. Normaly all configurations will be lost as soon as the boards reboots (for example when the device lost power because of low battery). With this option you can make sure that the button configuration is automatically restored. But keep in mind that the timestamps for dataentries that were made after the reboot, may be faulty.

If you are done press _FORWARD_

## Define button feedback

[[/images/usecase_button/button_feedback.jpg]]

(1) We will define that the device vibrates every time the button is pressed

(3) All button presses that are inside a 3-second timewindow  will be counted. We will define green LED feedback that signals the end of that timewindow. 

If you are done press _FORWARD_

## Define alternative button feedback for low battery

[[/images/usecase_button/button_battery.jpg]]

When the battery level falls below 25 percent, the normal button feedback will be replaced and instead the device will blink red and vibrate for 5 seconds.
