# Special Board Configurations

Some modules require setting up pins correctly, configuring on-board peripherals and/or triggering the module to turn it on. Here is a list of some popular GSM modules.
**If your board is missing and you have problems connecting, please refer to documentation (provided by the manufacturer).**

**P.S.** If you want to add more modules here, please [open an issue](https://github.com/vshymanskyy/TinyGSM/issues) and specify all the needed information.

## Arduino MKR GSM 1400

<img src="https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/500x375/f8876a31b63532bbba4e781c30024a0a/a/b/abx00018_front_1.jpg" width="360">

**GSM 1400** board defines `SerialGSM` serial and `GSM_DTR`, `GSM_RESETN` pins that are used to control the GSM module:

```cpp
#define TINY_GSM_MODEM_UBLOX
#include <TinyGsmClient.h>

#define SerialAT SerialGSM
...
void setup() {
  ...
  SerialAT.begin(115200);

  pinMode(GSM_DTR, OUTPUT);
  digitalWrite(GSM_DTR, LOW);
  delay(5);

  // Turn on the GSM module by triggering GSM_RESETN pin
  pinMode(GSM_RESETN, OUTPUT);
  digitalWrite(GSM_RESETN, HIGH);
  delay(100);
  digitalWrite(GSM_RESETN, LOW);
  ...

}
```

## Industruino GSM / GPRS Module

<img src="https://industruino.com/website/image/ir.attachment/8241_f2c2f12/datas" width="480">

**Industruino GSM** allows selecting `Serial1` or `Serial` with an on-board jumper. Pin `6` is used to turn it on and off.

```cpp
#define TINY_GSM_MODEM_SIM800
#include <TinyGsmClient.h>

// Select Serial1 or Serial depending on your module configuration
#ifndef __AVR_ATmega328P__
#define SerialAT Serial1
#endif
...
void setup() {
  ...
  SerialAT.begin(115200);

  // Turn on the GSM module with 1 second pulse on pin 6
  pinMode(6, OUTPUT);
  digitalWrite(6, HIGH);
  delay(1000);
  digitalWrite(6, LOW);
  ...
}
```

## Elecrow 32u4 with A7 GPRS/GSM

<img src="https://www.elecrow.com/wiki/images/thumb/c/cc/32U4_with_GSM_GPS.jpg/400px-32U4_with_GSM_GPS.jpg" >

Board configuration is taken directly from [documentation](https://www.elecrow.com/wiki/index.php?title=32u4_with_A7_GPRS/GSM):

```cpp
#define TINY_GSM_MODEM_A7
#include <TinyGsmClient.h>

#ifndef __AVR_ATmega328P__
#define SerialAT Serial1
#endif
...
void setup() {
  ...
  SerialAT.begin(115200);

  // Set up the GSM module
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(8, OUTPUT);
  digitalWrite(5, HIGH);
  digitalWrite(4, LOW);
  digitalWrite(8, LOW);
  delay(2000);
  digitalWrite(8, HIGH);
  delay(3000);
  ...
}
```

## Hologram Dash

<img src="https://e359b5dd3b395974d145-1ed2211cec421c6d603591ff5fcbd140.ssl.cf5.rackcdn.com/images/dash-hero.png" width="360">

**Hologram Dash** communicates with the GSM module via [System microcontroller](https://hologram.io/docs/reference/dash/datasheet/). Interestingly, it supports the `Passthrough` mode, that allows communicating with the GSM module directly. The only small issue is that the `modem` variable is already occupied by the core library, just pick another name for your modem, like `myModem`.
**Note**: This was tested with a 3rd party SIM only.

```cpp
#define TINY_GSM_MODEM_UBLOX
#include <TinyGsmClient.h>

#define SerialAT SerialSystem
...

TinyGsm myModem(SerialAT);  // Can't call it just 'modem', results in a name clash

void setup() {
  ...
  // Set up Passthrough
  HologramCloud.enterPassthrough();  // No need to select the baud rate, etc.
  delay(1000);
  ...
}
```

## TTGO T-Call SIM800

<img src="https://github.com/Xinyuan-LilyGO/TTGO-T-Call/raw/master/datasheet/board.jpg" width="360">

Board configuration is taken directly from [documentation](https://github.com/Xinyuan-LilyGO/TTGO-T-Call):

```cpp
#define TINY_GSM_MODEM_SIM800
#include <TinyGsmClient.h>

#define SerialAT Serial2
...
void setup() {
  ...
  SerialAT.begin(115200, SERIAL_8N1, 26, 27);

  // Set up the GSM module
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);

  digitalWrite(4, LOW);
  digitalWrite(5, HIGH);

  delay(2000);
  ...
}
```
