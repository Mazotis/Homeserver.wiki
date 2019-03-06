# Connecting a Arduino/ESP8266/other devices via TCP socket
## Goals of this setup
You may configure a specific playclient request upon receiving a command from another device/Iot detector/arduino etc. that supports TCP sockets. This is useful in many cases, for example:
* Motion sensing: connecting a arduino/ESP8266 device linked to a PIR sensor/ultrasonic sensor to your light setup
* Temperature sensing: connecting a device that reads temperature to a heater component linked to your Lightserver setup.
* RFID reading: running a Lightserver request upon scanning a rfid tag
* ...and much more

## Basic configuration
Your device must send two strings (delayed by about 100ms to prevent bugs) to the Lightserver HOST and PORT (as defined in the SERVER section of play.ini). The first string is the length of the second string, padded to 4 characters. The second string is "tcp" + the request name (of your choice) as defined in the TCP-PRESETS section of play.ini. For example, you may have this section in play.ini:
```
[TCP-PRESETS]
livingon = ./playclient.py --on --priority 1 --group livingroom --subgroup lights
```
So, upon receiving the livingon request (tcplivingon to be exact), the command "./playclient.py --on --priority 1 --group livingroom --subgroup lights" will run - which will in this case allow all living room lights to be turned on.

The arduino-with-wifi/ESP8266 device must send two strings in this case: "0011" (as there are 11 characters in the second string) and "tcplivingon", delayed by 100ms. Here is a simple example on how to do this in the arduino IDE:
```
void sendTCP(String packetSize, String commandtorun) {
  const uint16_t port = ***YOUR-LIGHTSERVER-PORT***;
  const char * host = "***YOUR-LIGHTSERVER-HOST***";

  WiFiClient client;

  if (client.connect(host, port))
  {
     Serial.println("Connected to server...");
     client.print(packetSize);
     delay(100);
     client.print(commandtorun);

     Serial.println("Command sent ... ");
  } else {
     Serial.println("connection failed ... ");
  }

  if (!client.connected())
  {
     Serial.println();
     Serial.println("disconnecting ... ");
     client.stop();
  }  
}
```