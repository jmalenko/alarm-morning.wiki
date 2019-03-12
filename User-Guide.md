# How set the morning alarm

1. Set the default alarm time for each weekday in *Menu → Default alarms*
2. Optional: Change alarm time for a particular calendar date.

Plus, you can add one-time alarms via the *+* icon on top-right or via the context menu *Add alarm*..

# Main screens

The main screen is Calendar. Here you see the alarms for each calendar day. The alarm times are derived from the defaults (see second screen) and may be changed for a particular calendar day.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/01-calendar.png" alt="Alarm times for each calendar date" width="230">

The default alarm time for each weekday can be set on another screen.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/30-defaults.png" alt="Default alarm time for each weekday" width="230">

The ring screen appears when the alarm goes off. It shows the information about the next appointment if there is one. It shows the one-time alarm note (if this alarm is one-time alarm and has a note).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/05-ring.png" alt="Ringing alarm" width="230">

After performing and action a screen appears for a while (half a second) telling you whats next – see the Feedback section.

There are many well thought-out features: The alarm always rings at the peak of minutes (when the second is null). If you keep the alarm ringing for e.g. 20 seconds and snooze it (for 10 minutes as defined in settings), then the next alarm will effectively ring after 9 minutes and 40 seconds. This is useful because you know the exact time including seconds when the alarm goes off. 

All the features are accessible from the menu.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/19-menu.png" alt="Menu" width="230">

# Features

## The morning alarm

The morning alarm time depends on:
1. Default alarm times for each weekday
2. Holidays

The derived alarm time can be changed (or disabled) manually.


## One-time alarm

You can add one-time alarms via the *+* icon on top-right or via the context menu *Add alarm*..

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/101-calendar with one-time alarm.png" alt="Calendar with one-time alarm" width="230">

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/102-calendar with 2 one-time alarms.png" alt="Calendar with two one-time alarms" width="230">


## Calendar with time to next alarm

Next to the day with the upcoming alarm, there is a "time to next alarm" indicator which is constantly updated. The indicator shows only the most significant units (days, hours, minutes).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/02-calendar with notification (minutes).png" alt="Next alarm in hours" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/03-calendar with notification (seconds).png" alt="Next alarm in minutes" width="230">

When the alarm is passed (was dismissed) then that particular day is disabled.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/08-calendar after passed alarm.png" alt="Calendar with a passed alarm" width="230">


## Change the alarm time

You can adjust the alarm time after touching on the particular day. The fact that the alarm time is changed (and differs from the default alarm time) is indicated by the word "Changed".

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/09-change time.png" alt="Change time – current time" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/10-change time.png" alt="Change time – new time" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/11-calendar with changed alarm.png" alt="Calendar with a changed time" width="230">

By touching and holding you display a context menu from the alarm can be disabled.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/20-calendar context menu.png" alt="Calendar context menu" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/35-defaults context menu.png" alt="Defaults context menu" width="230">

When you set and alarm time for a particular date, then a toast (a message in the lower part of the screen that blinks for few seconds) is displayed with "time to the alarm".

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.91/21-toast about the changed alarm.png" alt="Toast about the changed alarm" width="230">

While setting the default alarm times, if you set the alarm time for a weekday and there are other other weekdays which were set to the same alarm time, then a dialogue allows you to change the alarm time on such weekdays as well.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/33-defaults with one changed and dialog to change others.png" alt="Dialog to change others" width="230">


## Holidays

Alarm will NOT ring on holidays. The holiday calendar can be selected in the settings; there is a smart location detection so the best holiday calendar will be pre-selected for you.

In the following screenshot the alarm is off on Thursday, December 25 because it is Christmas in the United Kingdom (regardless of the 7:00 default alarm time on Thursdays).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/22-calendar with holiday.png" alt="Calendar with holidays" width="230">


## Check alarm time in the evening of the previous day

Perform the following check every evening: Compare alarm time on the next day and the beginning of the first appointment. If the alarm time is not long enough before the first appointment then notify the user and provide a one-click method to set the alarm time to the proper time.

In the following screenshots, first, you see that the next alarm time is at 7:00 as displayed in the widget. Second, the at 22:00, the check is performed and a notification about the appointment is displayed. Third, the user touches the "Set..." button and a dialog appears. Fourth, after choosing the time, the alarm time is set and the user is returned to the active application. In the widget, you see that the alarm time really changed to 6:15.

The user may have saved one click bu touching the "Set to 6:15" button in the notification (the time span between the alarm time and the beginning of the first appointment is configurable in the setting).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/90-check alarm time - before.png" alt="Check alarm time – notification" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/91-check alarm time - notification.png" alt="Check alarm time – dialog" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/92-check alarm time - set time.png" alt="Check alarm time – new value" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/93-check alarm time - after.png" alt="Check alarm time – new value" width="230">


## Night time bell (taps bugle call)

Play a ringtone at a specified time every day. The "church bell" ringtone in played by default.

This is an unobtrusive way of making the user aware of the time. The intention is to make the user go sleep.


## Voice

Just say „set alarm time for eight“ or "set timer for one hour" or variations. Requires Google Now.

The app shows a full-screen confirmation for a second a then returns to the previous app.

To do this			| Say "Ok Google" or “Hey Google”, then...
--------------------------------|------------------------------------------
Set new alarm			| "Set alarm for 6am”
.				| "Set alarm for 6am tomorrow”
Set alarm with name		| ~~“Set an alarm for 7 am called Medicine”~~
~~Set recurring alarm~~		| ~~"Set alarm for 7am every day of the week”~~
Ask about existing alarm	| ~~"When is my alarm set for?”~~
.				| ~~“When is my Friday alarm?”~~
.				| ~~"When is my medicine alarm?"~~
Ask about all alarms		| ~~“What alarms are set?”~~
Cancel an existing alarm	| ~~"Cancel my alarm"~~
.				| ~~"Cancel my medicine alarm”~~
Stop a ringing alarm		| ~~"Stop"~~
Snooze				| ~~"Snooze"~~
,				| ~~“Snooze for 10 minutes.”~~

Troubleshooting: Does Google Now sets the alarm in the default clock app and you want it to set it in Alarm Morning? Follow these steps:

1. Open Settings → Apps → Clock.

2. Click Disable.

3. Set an alarm by voice via Google Now e.g. by saying "set timer for one hour". Depending on your settings, you may need to start Google Now first and then say the command.

4. Google Now will ask you which of the alarm clock apps you want to use. Choose: always use "Alarm Morning by voice".

5. (Optional) Enable the default Clock app (by performing the steps 1 and 2, just click Enable).

## Feedback

The performed action is displayed for a while (half a second).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/50-blink snoozed.png" alt="Blink – snooze" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/51-blink dismiss.png" alt="Blink – dismiss" width="230">


## Localization for any region

The appearance respects the regional specifics. On the screenshots above, notice the correct use start of week (Monday vs Sunday), weekdays (eg. Iran has weekend only on Friday), date format (23.12. vs 12/23), time format (22:11 vs 10:11pm) etc.

The screenshots are created with "English (United Kingdom)" locale.

## Notifications

The notification appears 2 hours before the alarm time (this can be changed in the settings) and allows controlling the alarm – dismissing the alarm before the alarm time, snoozing and dimissing (when the alarm rings).

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/04-notification before ringing.png" alt="Notification before alarm time" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/06-notification when ringing.png" alt="Notification when ringing" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/07-notification when snoozed.png" alt="Notification when snoozed" width="230">

A notification informs about unusual situations.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.4/50-notification about skipped alarms.png" alt="Notification about skipped alarms" width="230">


## Alarm clock supported by Android

In recent versions, Android supports the alarm clock. Information about such an alarm clock is displayed at prominent system places like lock screen and notification. Touching the alarm time opens the Alarm Morning app.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/60-system alarm clock in lock screen.png" alt="System alarm clock in lock screen" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.5/61-system alarm clock in notifications.png" alt="System alarm clock in notifications" width="230">

## Widget

The widget shows the alarm time of the next alarm. After clicking the calendar is displayed.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/70-widget.png" alt="Widget" width="230">


# Wizard

The wizard is displayed on first start and lets the user quickly set the key settings.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/81-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/82-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/83-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/84-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/85-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/86-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/87-wizard.png" alt="Widget" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/88-wizard.png" alt="Widget" width="230">

When the wizard finishes, the calendar is displayed with the alarm times set as defined in the wizard.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/89-calendar after wizard.png" alt="Widget" width="230">


# Settings

There are many settings.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/40-settings.png" alt="Settings" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/41-settings.png" alt="Settings" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/42-settings.png" alt="Settings" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/43-settings.png" alt="Settings" width="230">

The settings are very customized.

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/45-settings - actions on device move.png" alt="Settings – actions on device move" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/46-settings - holidays.png" alt="Settings – holidays" width="230">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.9/47-settings - nap time.png" alt="Settings – nap time" width="230">
