# Powering GSM Modules

Some GSM modules come without integrated power converter, so it may require some specific power supply.
For example this cheap SIM800L module:
<img src="https://s3.amazonaws.com/cdn.freshdesk.com/data/helpdesk/attachments/production/6015435279/original/blob1455097079862.png" width="200px">

```
Operating Voltage - 3.6V to 4.2V
Operating Current - up to 2A
```

Since we don't get standard voltage regulators at this voltage, we need to use adjustable voltage regulators.
Here are some options to correctly power your GSM module.

**WARNING:**
One should be very careful to not to disconnect the `GND` before the `VCC` and always connect `GND` before `VCC`. Otherwise it can use the low voltage serial pins as ground and can destroy the module instantly.

## Liner voltage regulators

<img src="http://www.daycounter.com/Calculators/VoltageRegulator.gif" width="256">

One of the cheapest options, is to use LM317 or LM338.
Here is the [resistor value calculator](http://www.daycounter.com/Calculators/Voltage-Regulator-Resistor-Divider-Calculator.phtml)

## Buck DC-DC converter

<img src="http://i.ebayimg.com/images/g/LSoAAOSw9NdXvHj9/s-l300.jpg" width="256">

This is much more efficient than a liner voltage regulator. Any 2A-rated DC-DC converter would do.

## 18650 battery or a 3.7v Li-Po cell

<img src="http://ph-live-01.slatic.net/p/4000mah-li-ion-18650-battery-set-of-4-blue-8540-1742001-1-product.jpg" width="256">
<img src="http://www.myrccorner.com.my/image/cache/data/ttan/SKU139221_4-500x500-228x228.jpg" width="180">

Cool, those batteries voltage is generally in the range of 3.7V - 4.2V (3.7V nominal and 4.2V when charging).

## Diode

<img src="http://uk.rs-online.com/largeimages/R8430709-01.jpg" width="256">

With a 5V power supply, we can use a 1N4007 diode, as it has a 0.7V drop.

## Lab PSU (Power Supply)

<img src="https://images-na.ssl-images-amazon.com/images/I/514hEOQXZAL._SX342_.jpg" width="256">

If you use a bench power supply, never turn it off/on when it's still connected to your board.
The PSU's output is very unstable when it's being turned on/off, and can destroy your modem.
First turn on the supply, when it has settled to the desired voltage, connect the modem. To turn off the supply, first disconnect the modem, then turn off the power supply.
