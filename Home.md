# Alarm Morning <img align="left" src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/app/src/main/res/mipmap-xxhdpi/ic_launcher.png" alt="Icon">

**Alarm Morning is the smart alarm clock app that makes managing the alarm clock easy.**

Current version is [0.4](https://raw.githubusercontent.com/jmalenko/alarm-morning/blob/master/artifact/releases/Alarm%20Morning%20v0.4.apk), released on 2016-03-17. [Change Log](https://github.com/jmalenko/alarm-morning/wiki/Change-Log)

Current version is [0.4](https://github.com/jmalenko/alarm-morning/raw/master/artifact/releases/Alarm%20Morning%20v0.4.apk), released on 2016-03-17. [Change Log](https://github.com/jmalenko/alarm-morning/wiki/Change-Log)

# Screen shots

<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.4/01-calendar.png" alt="Alarm times for each calendar date" width="170">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.4/30-defaults.png" alt="Default alarm time for each weekday" width="170">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.4/05-ring.png" alt="Ringing alarm" width="170">
<img src="https://raw.githubusercontent.com/jmalenko/alarm-morning/master/artifact/screenshots/v0.4/40-settings.png" alt="Settings" width="170">


## Features

**Unique features** that minimize the alarm management and guarantee waking up in the morning:
* **Set the default alarm time for each weekday**. Most people have regular schedule that is set once (and may be changed for a particular calendar day).
* **The alarm time for a particular date is derived from the default alarm time of the weekday**. This alarm time can be quickly changed (or disabled).
* The usual features of an alarm clocks are implemented too:
  * **Customizable** – ring tone or music, max volume, increasing volume (fade in), vibration, snoozing …
  * **Reliable** – several technological check to make sure he alarm goes off

On the other hand, some of the usual features of the other alarm clock apps are **features intentionally not implemented**:
* Set two alarm clocks on one day. (Do you wake up more than once in the morning? Note that you can set a new alarm time for an afternoon nap once the morning alarm has passed.)
* Customize the alarm for each day. (Do you really want to hear one ringtone on Monday and another on Tuesday?)
* Barriers (like math problems and puzzles that need to be solved) to dismissing the alarm. (You really cannot trust yourself?)
* Night display for a desk clock. (There is Android Daydream for that.)

**Features to be implemented** in later versions (during 2016):
* **Nap alarm**. Quickly set and alarm 30 minutes from now.
* **Off days**. The alarm is automatically disabled on state or bank holidays. We keep the list of off days for several countries.
* **Mute the alarm when phone moves** (and the alarm is ringing).  This prevents waking up your partner while you are turning the alarm off.
* **Reminds you (at 10pm in the evening) to change the alarm time for the next day**. Useful if you get up at different times.
* **Check “the alarm is long enough before my first morning appointment” and reminds you**.
* **User defined actions while ringing** – on move, on shake (=on a strong and long move), on flip (device turned upside down), on button press.
* **Play fire alarm when the maximum period for snoozing elapses**. Makes you really wake up after 30 minutes of snoozing.
* **Localization**. The standard Android language and regional setting are insufficient, therefore user can set start of week (Monday vs Sundays), time format (22:11 vs 10:11pm) etc.
* **Integration with Google Voice**. All you need is to say „set alarm time to 8“.
* **Integration with Calendar**. Automatically creates short morning appointments. Handles the situation when the appointment is changed in the calendar.
* **Widget** on the home that shows next alarm time (or countdown) and allows a quick change.


# How it all started

My thinking about a smart alarm clock started after the disappointment with _all_ the alarm clock apps. My main hassle  was managing exceptions to my regular morning alarms.

I really hate doing the tasks manually when they may be automated.

I have quite a regular schedule. I have to be at work at 9:00 am. However, I work on a project that has meetings that start at 8:00 am on the Monday and Thursday. Add the fact that the project meetings may be canceled or that I may have a personal event in the morning (like a dentist appointment).

Therefore, I created Alarm Morning to solve exactly this use case.

The design was inspired by several principles:
* [The best interface is no interface](http://www.theverge.com/2015/3/17/8103593/golden-krishna-best-interface-is-no-interface-excerpt). The idea is that things should do ordinary things without user interaction. The user attention is required only if something is wrong (a meeting starts only 10 minutes after the alarm time).
* Maximize [Usability and User Experience](http://www.slideshare.net/domain7/ux-vs-usability).
  * Current strategy is to optimize the basic task – manage your morning alarm clock.
  * The strategy may shift based on the user feedback (and measures build into the app).

# About the author
The main author is Jaromír Malenko. This app was created to solve the author's real life problem (managing the alarm clock) and to practice programming (as he loves to do it but has little opportunities to do it).