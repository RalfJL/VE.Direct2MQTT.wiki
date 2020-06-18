## Instructions

1. Please download the folder VE.Direct2MQTT and store it in your Arduino IDE sketch folder
2. Edit the config.h file
3. Compile and download it into your ESP32 board

## Config file
You should at least modify the following entries
1. `#define USE_SSL`<br>If you have a SSL enabled MQTT server<br>change to `#define NO_USE_SSL` if you do not have SSL 
2. `#define USE_OTA`<br>If you want over the air updates of the firmware. A webserver is needed. If you do not want OTA please rename it to `#define NO_USE_OTA`
3. `#define USE_ONEWIRE`<br>If you have One Wire temperature sensors attached to your board. Please also note to set `#define ONEWIRE_PIN 22` to the pin where the signal line of the One Wire sensors is attached to.<br>If you do not have one wire sensors rename it to `#define NO_USE_ONEWIRE`
4. set arrays `ssid[]` and  `pw[]` to your WiFi SSID's and passwords.<br>You can add several WiFi base stations. The one with the best signal strength is used.
5. set arrays `mqtt_server[]`, `mqtt_port[]`, `mqtt_clientID[]`, `mqtt_username[]` and `mqtt_pw[]` to fit your MQTT server/s.<br>You can have one or more MQTT servers, just as you like.<br>Be sure to use the right port 1883-NoSSL 8883-SSL and make **sure you have a unique clientID** or your device will be kicked out by another MQTT client
6. Set `String MQTT_PREFIX` to your prefered MQTT topic.<br>This is the prefix for all messages to the MQTT broker
7. If you are using OTA set `#define SKETCH_NAME "name of your binary"` to the name of your sketches binary file.
8. Check that `#define VEDIRECT_RX 33` and `#define VEDIRECT_TX 32` is reflecting your setup.<br>VEDIRECT_TX is not needed, because the ESP32 is not sending any messages to your VE.Direct device.<br>VEDIRECT_RX is connected to the TX line of your VE.Direct device and must be a pin that can be used by the HardwareSerial of the ESP32
