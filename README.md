# Offgrid

It pains me to release this project into the wild in its current state. In doing so, I hope that others can learn by example, contribute improvements, and create documentation.

This project is made for a Raspberry Pi 3B+, "Raspberry Pi Meet Arduino" hat, and a few external components. Reading through the code should indicate these components, but I can try to answer questions on what has been used where it isn't clear. I will not be able to answer troubleshooting questions regarding how to get hardware components connected and operational.

Code for the Arduino board may be found here: https://github.com/TheWandrr/offgrid_arduino

# Building and Installing


      > make
      > sudo make install

  *** Note that there may be additional packages to install. Let me know and I'll add them here to help others in the future.

# Purpose

The Raspberry Pi is connected via serial link to the Arduino. The functions of the Raspberry Pi are as follows:
  - Receive and decode periodically broadcast metrics/telemetry from serially connected Arduino
  - Rebroadcast metrics (topics) via MQTT
  - Store select (tagged) metrics into a SQLITE database.
  - Manage some local sensors as though they were attached to the Arduino directly

# Future Direction

Most of the code in this project has been in use for some time. Small changes have been made along the way when hardware was added (eg. solar) or when something needed to work better. It has arrived at a point where there are better ways to design the system, so further work will probably use only portions of the code herein but with a different system topology.

TheWandrr
2022-05-15
