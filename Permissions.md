# Permissions used by Alarm Morning app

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
