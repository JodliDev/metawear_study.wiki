# Use case 1: Adding a random notification

> We will add a notification that will fire twice at random between 13:00 and 21:00. The time of the notifications will be logged.
> Also, the notification will be repeated every 10 minutes until the user reacts by pressing the button.

After you have connected to the device, press _New_. Then, if not already selected, select the first tab named _BING_. You should see the following screen:

[[/images/usecase_notification/bing_main.jpg]]

There, you first have to create a Reminder, then a Random Timer and then add two Bings.
The order in which you add the Reminder, Random Timer and Bings is important because the Random Timer needs to start the Reminder (which already needs to exist at that point) and the Bings need to start the Random Timer (which needs to exist at that point as well).

Having to fire twice in a single random time span is a challenge, because the Random Timer can only fire once per time span. To overcome that problem, we will use the same 4-hour Random Timer twice (which sums up to 8 hours).
The first possible point in time for the first random notification will be at 13:10 and the last at 17:00.
The first possible point in time for the second random notification will be at 17:10 and the last at 21:00.


## (1) Creating the Reminder

[[/images/usecase_notification/reminder.jpg]]

> The Reminder is started by the Random Timer and will be fired every 10 minutes. It is stopped as soon as the user presses the button. You can either provide the number of iterations until the Reminder should stop by itself (if the user has not pressed the button) or, if you enter _0_, the Reminder will never stop unless the user presses the button.

At first you have to create a Reminder.
We want to log the timings of the Reminder on top of the timings of the notifications, so you have to check the option _Log timestamp and battery state_ for the Reminder.


## (2) Creating the Random Timer

[[/images/usecase_notification/random_timer.jpg]]

> The Random Timer will be started by the Bings. Its sole responsibility is to select a random point in time from a given time span. The Random Timer by itself does nothing. It needs to be started by a Bing.
The number of _possible points in time_ decides pn the precision of the Random Timer. The time frame will be divided by this number and one of these points in time will be chosen at random.

Enter 24 possible points in time in a time frame of 4 hours. This means that the randomly chosen point in time can be every ten minutes (4 hours = 240 minutes, 240 / 24 = 10 minutes).

Since we want to log the time of the notification, check the option _Log timestamp and battery state_.
Also, since we want to have a Reminder if the user does not react by pressing the button, check the option "_Add Reminder_".


## (3) Adding Bings

[[/images/usecase_notification/bing2.jpg]]

Add two Bings, one starting at 13:00 and one starting at 17:00.
Remember, we want to have two random notifications in the time span from 13:00 to 21:00. We created a Random Timer for the period of 4 hours. We will start this Random Timer at 13:00 and again at 17:00. This means, we will have one random notification between 13:00 and 17:00 and one between 17:00 and 21:00.
The Bings themselvs only exists for starting the Random Timer, meaning that they will be silent (without LED or vibration feedback).


## Finished

The screen with all configurations should look like this:

[[/images/usecase_notification/done.jpg]]

[Download the configuration](files/notification_configuration.json)




# Use case 2: Configuring the button

> We will create a button configuration where the device logs the number of button presses in succession as well, as the current acceleration for each button press.
> Also, the color of the LED will change depending on the number of button presses.
> However, when the battery level falls below 25 percent, the LED should blink red instead and the device will vibrate for 5 seconds.
> We will also make sure, that the button configuration will not be removed when the device loses power.

After you have connected to the device, press _New_ on the overview screen.
Then you have to select the second tab called _BUTTON_. You should see the following screen. Press _CONFIGURE BUTTON_.

[[/images/usecase_button/tab_button.jpg]]


## Define logging

[[/images/usecase_button/button_logging.jpg]]

Check the options _Log acceleration_ (1) and _Log number of button presses_ (2).
Also check the option _Restore this button configuration automatically when device reboots_ (3) at the bottom. Usually, all configurations will be lost as soon as the device reboots (for example when the device lost power because of low battery). With this option, you can make sure, that the button configuration is automatically restored. But keep in mind, that the time stamps for data entries, that were made after the reboot may be faulty.

If you are done, press _FORWARD_.

## Define button feedback

[[/images/usecase_button/button_feedback.jpg]]

(1) Define, that the device vibrates every time the button is pressed.

(2) Define that the LED color changes depending on the number of button presses.

(3) All button presses that are inside a 3-second time frame will be counted. To signal that the time frame has ended, define a green LED feedback. 

If you are done, press _FORWARD_.

## Define alternative button feedback for low battery

[[/images/usecase_button/button_battery.jpg]]

Check _Enable_ (1) to signal when the battery level has fallen below 25 percent (2). This will replace the normal button feedback and the device will blink red (3) instead and vibrate for 5 seconds (4).

If you are done, press _SAVE_.

## Finished

The screen with all configurations should look like this:

[[/images/usecase_button/done.jpg]]

[Download the configuration](files/button_configuration.json)