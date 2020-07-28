## WLan

The access to the Wlan is configured in the "wlan.ini" directly on the root directory of the sd-card. Just insert the corresponding SSID and password before the startup of the ESP32.

After power on the connection status is indicated by 3x blinking of the red onboard LED.

WLan-Status indication:
* fast blinkik (< 1 second): connection still pending
* slow blinking (1 second on/off): WLan connection established

It is normal, that at first one or two times a pending connection is indicated

Configuration
