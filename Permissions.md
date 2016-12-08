# Permissions used by Alarm Morning app

The app works correctly even if the user doesn't grant some options. However not allowing some critical options (like run at startup, prevent phone from sleeping, internet access) may lead to cases when the alarm doesn't go off even if the user would expect is to go off.

**Run at startup (RECEIVE_BOOT_COMPLETED)**

Required to set the alarm when device starts.

**Prevent phone from sleeping (WAKE_LOCK)**

Required to properly start ringing on the alarm time.

Required to prevent screen from dimming while ringing.

**Control vibration (VIBRATE)**

Required for vibrating when alarm rings.

**Read calendar (READ_CALENDAR)**

Required to read the calendar events. The information about next appointment is shown while the alarm is ringing.

**Access information about networks (ACCESS_NETWORK_STATE)**

Required by Google Firebase to enable Analytics and Crash reporting.

** Access to location (ACCESS_FINE_LOCATION)**

Required to get the location. The location determines the holidays in your region.

** Internet access (INTERNET)**

Required to use network. To update the list of holidays.