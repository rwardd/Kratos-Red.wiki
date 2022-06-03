# Kratos-Red-4 Progress
## Progress Update 1
Communicating with both sensors using I2C, able to get a heat map of the GRID-EYE sensor.  Development of heart rate and SPO2 detection underway.

![Heatmap](https://github.com/rwardd/Kratos-Red/blob/main/photos/progress1.jpg)

## Progress Update 2
Communication with the MAX30102 working through I2C1 on the particle argon board.

## Progress Update 3
Spo2 and Heart Rate algorithm implemented correctly, currently displaying on the terminal.  Next step is to communicate over ble to the dongle .

## Progress Update 4
Dongle <-> Argon communication complete, can send heart rate and spo2 values over ble, to be processed in Python and sent to web dashboard.

Web Dashboard has been configured at tago.io

## Progress Update 5
Integration with GRID-EYE sensor complete, sending all data to dashboard over ble.

## Progress Update 6
Implemented OLED functionality to display heart rate and spo2.
![dash](https://github.com/rwardd/Kratos-Red/blob/main/photos/image.png)