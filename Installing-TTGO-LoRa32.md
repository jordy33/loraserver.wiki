### Setting up your development environment

One of the first challenges is getting everything properly set up for development. The first thing you’ll need to install is the Arduino IDE [[here]](https://www.arduino.cc/en/Main/Software)

Once you have the IDE set up, the next step is to add the Espressif ESP32 core.
The instructions are in the Github repo [[here]](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/mac.md), and they work as documented. Make absolutely certain you get the latest Arduino core for the ESP32! Older versions have a bug in the implementation of micros() that will cause the LMIC library (which we’ll cover later) to stop working. Without getting into all the details, with an older version of the core the value returned by micros() will reset to zero periodically, and this causes the LMIC library to schedule actions for a time that is never reached.

After installing the Espressif core, you’ll also need to install the Silicon Labs CP210x USB to UART Bridge VCP Drivers. [[here]](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

### Execute the Arduino IDE

Ensure you have installed both the SPIFFS and U8G2 libraries as shown (ignore the others shown in this pic) using “Sketch->Include Library->Manage Libraries”

1. Goto https://github.com/matthijskooijman/arduino-lmic
2. Choose ‘Clone or download’
3. Download and modify ZIP

There is one more step to take before the LMIC library is ready to go.  Find the config.h file for the LMIC library, and open it in your editor of choice.  Near the top of the file there are a couple lines that define the frequency range:
```
//#define CFG_eu868 1
#define CFG_us915 1
```
I’m in the Mexico, so I uncommented CFG_us915 and commented out the European option.  While you are in this header file, confirm that the correct Semtech transceiver is configured:

```
// This is the SX1272/SX1273 radio, which is also used on the HopeRF
// RFM92 boards.
//#define CFG_sx1272_radio 1
// This is the SX1276/SX1277/SX1278/SX1279 radio, which is also used on
// the HopeRF RFM95 boards.
#define CFG_sx1276_radio 1
```

The TTGO LoRa32 board uses a sx1276 radio, so that’s the one you should have uncommented.  If you are interested, this is also where you can turn up the log levels and define where they are output.  I set the level to debug (2) because I wanted to learn as much as possible about what was going on in there at runtime, and configured the failures to be written out to the Arduino Serial port since that’s where the serial monitor is connected:
```
#define LMIC_DEBUG_LEVEL 2
#define LMIC_FAILURE_TO Serial
```

4. Mark the location
5. Go to Arduino IDE
6. Select ‘Sketch->Include Library->Add .ZIP Library’
7. Select the downloaded Arduino-lmic-master.zip file from your download location

The TTGO LoRa32 board I picked up uses a Semtech sx1276 chip to handle the LoRa communications. This is just a transceiver though, it does not implement the full LoRaWAN stack like some other products (notably those from Microchip, which is used in the The Things Uno). To get LoRaWAN working, there is a port of the IBM LMIC (LoRaMAC-in-C) library [[here]](https://github.com/matthijskooijman/arduino-lmic)for the Arduino platform that provides the stack. Add this to your Arduino library list in the usual manner.  If you want to dig into the dirty details on the LMIC library, there is a handy PDF out there that covers it well. [[here]](https://www.developpez.net/forums/attachments/p195381d1450200851/environnements-developpement/delphi/web-reseau/reseau-objet-connecte-lorawan-delphi/lmic-v1.5.pdf/)  There is one more step to take before the LMIC library is ready to go.  Find the config.h file for the LMIC library, and open it in your editor of choice.  Near the top of the file there are a couple lines that define the frequency range:

The US band plan defines 72 channels. 
The first 64 (0-63) are 125kHz channels starting from 902.3 and spaced 200kHz apart. 
The next 8 (64-71) are 500kHz channels starting at 903 and spaced, IIRC, 600kHz apart. 
You probably want to have a loop call LMIC_disableChannel on 0-7, 16-64, and 66-71.


