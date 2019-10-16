# Version 0.91 (released 2019-10-16)

What's in this version:
* Re-implementation of move and shake gesture detection
* Little tweaks


# Version 0.93 (released 2019-08-08)

What's in this version:
* Check alarm time – Watch for new events and check alarm time accordingly. Use only between check alarm time and alarm time.
* Auto snooze and auto-dismiss
* Use snooze button to set the snooze period – Press and hold the snooze button, then drag in a direction (like minutes on a clock), release the button.
* Leaving the app when the alarm is ringing invokes snooze.
* Added details to analytics – number of snoozes…


# Version 0.92 (released 2019-06-13)

What's in this version:
* Added one-time alarms. You can have several alarms during one day.
* Added auto-snooze and auto-dismiss after a period of time
* Set snooze time when snoozing. (Move the snooze button to a direction like minutes on the clock)
* Several bug fixes
* Added translations (crowd-translated via Crowdin.com at https://crowdin.com/project/alarm-morning): 
  * Balinese
  * Chinese Simplified
  * Chinese Traditional
  * Chinese Traditional, Hong Kong
  * Chinese Traditional, Singapore
  * Dutch
  * Macedonian (FYROM)
  * Polish
  * Portuguese
  * Romanian
  * Spanish
  * Spanish, Colombia

# Version 0.91

Unreleased, for testing only.

# Version 0.9 (released 2017-02-27)

What's in this version:
* Polishing and bug fixes across whole app.
* Holidays - Preselect country according to device location.

# Version 0.8 (released 2016-12-08)

What's in this version:
* Holidays - the alarm is off on holidays. The holidays are defined by country.
* Wizard can be started from Settings. The preset values correspond to current settings (if possible).
* Google Voice integration ("set alarm for 7am", "set timer for 1 hour").
* Wizard has a new screen to set holiday.
* Ring - blink action (snoozed, dismissed) when it's performed.

# Version 0.7 (released 2016-10-31)

What's in this version:
* Check alarm time in the evening of the previous day
* Night time bell (taps bugle call). Include the "church bell" ringtone in the app.
* Ring - show location of next meeting
* Wizard - new slide for "check alarm time" and "nighttime bell"
* Analytics events and crash reports (Firebase)

# Version 0.6 (released 2016-08-17)

What's in this version:
* Wizard created - automatically run on first start, allows quick setup
* Appearance - weekend color adjusted to a darker shade
* Fix - crashes on Marshmallow when the permissions are not set

# Version 0.5 (released 2016-08-10)

What's in this version:
* Appearance in Calendar - color weekend days in different color
* Appearance in Defaults - color weekend days in different color
* Localization in Defaults - week starts with proper day (Sunday vs Monday)
* Localization in Defaults - sort weekdays in natural order in the dialogue
* Ring - next appointment is XXX
* Widget - fit content into 1x1 block
* Localization to Czech – strings, day starts with uppercase, format of date (dd.mm.), format of time (hh:mm) 
* Bug fixes

# Version 0.4 (released 2016-03-17)

What's in this version:
* Changed: Revamped ring screen - show more information (date, alarm time)
* New: Slide to dismiss alarm (on ring screen)
* New: "Mute alarm for 10 seconds". This stops ringtone and vibration for 10 seconds.
* New: Events that can be configured when ringing
  * on hardware key press
  * on move
  * on flip (turn upside down)
  * on shake
  * on proximity
* New: Nap time: 1. new setting, 2. when setting the alarm time for today and 
* New: Alarm Clock in Android
* New: Widget with next alarm
* New: When a default is changed, ask to change other defaults that are set to the same alarm time 
* New: Use context menu in Calandar and Defaults


# Version 0.3 (released 2016-02-16)

What's in this version:
* New: Snooze alarm
* New: Notifications
  * Notification appears before the alarm time (advance time is configurable)
  * Allows actions: Dismiss alarm before alarm time, dismiss alarm, snooze alarm
* New: Settings for alarm - max volume, increasing volume, vibrate, snooze time
* New: Link to website
* Changed: Ringing is in full-screen
* Changed: If alarm time is set on a particular day to the same value as the default, then the text "Changed" is not displayed by the day
* Changed: One accent color is consistently used


# Version 0.21 (released 2016-01-15)

What's in this version:
* Changed: Layout (colors, icons in menu)
* Fix: The calendar always starts with current date (the calendar rows are shifted when date changes).

The Home and Changelog pages created in Wiki.


# Version 0.2 (released 2015-12-30)

What's in this version:
* New: Show **state of alarm** in calendar view. The states are:
  * Default – the alarm time is derived from defaults; the state text is hidden for this state text;
  * Changed – when the user changes the alarm time;
  * Passed – when today's alarm time was in the past.
* New: Show the **time to next alarm** by the next alarm in calendar view.
* New: Show the **toast with time to next alarm** when the alarm time is changed in calendar view.
* New: Show the alarm time in grey if the alarm time is was in the past.
* New: **Skip lock screen when alarm goes off**.
* Changed: Changed icon.
* Changed: Periodically refresh calendar view to update current date and time to next alarm
* Changed: Layout (colors, margins)

Note that manifest (incorrectly) contains the version name 0.1.

# Version 0.1 (released 2015-12-22)

The application with the basic set of features:

* New: **Defaults** – View and change the default alarm time for each day of week. Alarm can be unset.
* New: **Calendar** – View the alarm time for each calendar day. The alarm time is derived from the defaults. The alarm time can be changed to another time or turned off. Calendar shows next 30 days.
* New: **Ring** – The alarm goes off on the correct time. The volume is set to maximum while the ring tone is playing. User can dismiss the alarm.
* New: **Settings** – Set ring tone.