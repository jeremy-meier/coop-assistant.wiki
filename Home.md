# Enclosure / Mounting
The project is designed to be mounted on a DIN rail inside the coop.  The enclosure is not designed to be weather proof.  The following components were used in the initial prototype:
* [13" aluminum DIN rail](https://www.amazon.com/gp/product/B088FC2KB8/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [BUD Industries DMB-4774 enclosure](https://www.amazon.com/gp/product/B005UP57E4/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)
  * The PCB for this project is designed to exactly fit inside this enclosure. For other applications, you'll likely have to do some modifications.
* [12V power supply](https://www.amazon.com/gp/product/B00MEKLTKY/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
  * This power supply is DIN rail mountable to make the assembly clean, but any 12V power supply should do, so long as it can output 3A.  Using a different linear actuator may increase power supply requirements.

# Printed Circuit Board (PCB)
A custom PCB contains circuitry necessary for interfacing with the microcontroller, driving the motor and coop light.  Rev A of the PCB (attached to this repo) was built, tested, and used in a coop.  There were a few small bugs with Rev A (see Issues queue) which were addressed in Rev B of the PCB (also attached).  However Rev B has never actually been fabricated, so all documentation here will reference the Rev A design.  I do recommend anyone building the project use rev B, as using rev A at this point would require rework to address the issues documented in the queue.

## ESP8266 Micro
Supported in ESPHome, and I had several of these lying around.  The PCB is designed such that the 8266 can either be soldered directly, or headers can be used to allow it to be removed later.  The Coop Assistant project utilizes 100% of available I/O on the 8266, so future expansion would require a different device or some sort of logic expansion.  Because of the tight I/O constraints, careful attention must be paid to pullup/down during boot.  [This article](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/) contains some helpful information about the 8266 its I/O pins.

## ADS1115 Analog to Digital Converter (ADC)
The current based cover in ESPHome requires a measurement of the current passing through each half of the H-bridge motor drive.  The ADS1115 is well supported in ESPHome and has adequate resolution for measuring this current.  Due to availability of the raw ADS1115 IC, a second option is provided on the PCB for connecting the [Adafruit ADS1115 Module](https://www.adafruit.com/product/1085).  Either will work, but if using the raw IC, be sure to populate the I2C pullups for the bus (the Adafruit module contains built in pullups).

## Chicken Door Motor Drive
The [HIP4082](https://www.renesas.com/us/en/document/dst/hip4082-datasheet) is used to provide a PWM motor drive for the chicken door.  While the linear actuator initially used with this project is relatively slow moving, the PWM option does provide the ability to control the speed at which the door closes to avoid crushing your chickens.  The HIP4082 drives the four MOSFETs of the H-bridge. Current shunts in the (R26 and R27 on the RevA PCB) allow monitoring of current through each of the two legs of the bridge.  In order for the ADS1115 to measure average current in each leg, the voltage across the shunt passes through a low pass filter before being measured by the ADC.

## Temperature/Humidity Sensor
I had a number of these DHT22 temperature + humidity sensors lying around, so I used them.  I'm sure there are other options you could connect up to the I2C bus used by other parts of the Coop Assistant and save the pin currently used by the DHT's one wire digital communication protocol.

## Ambient Light Sensor
The [VEML7700](https://www.vishay.com/optical-sensors/list/product-84286/) was selected as an ambient light sensor because it uses the I2C protocol already being used by other parts on the Coop Assistant and it can directly provide Lux measurements.  Although not yet supported in ESPHome, there is an Arduino C++ library available for the sensor.  Due to the way the sensor operates, [an alternate library](https://github.com/MojaveTom/Adafruit_VEML7700) was selected for use with this project that implements the auto ranging logic recommended in the datasheet for this part.  A small wrapper for this library was written to support the sensor in ESPHome (see veml7700_sensor.h).

The RevA PCB has a provision for an alternate light measurement method using a phototransistor.  The VEML7700 works well enough that the alternate circuit can be removed.

## Coop Light
A PWM output from the 8266 is used to drive the Coop Light output running at 100Hz.  While the circuit was designed for an [LED strip](https://www.amazon.com/gp/product/B075L4M9BJ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) running along the top of the coop, it should be possible to drive any 12V load using this output depending on the needs of the coop.  The circuit is designed to output up to 1A @ 12V.

## Misc
The door sensors and local control option utilize five I/O pins.  Each of these has spare pull up and pull down capability, but none of those spares were used.

## +5V Power Supply
[MIC4575](https://www.microchip.com/en-us/product/MIC4575) based supply powers the ESP8266.  The supply is designed to output up to 250mA.  This is a really basic Buck topology operating in continuous current mode.  The IC is an older device, but I had a lot of trouble sourcing parts with similar specs.  It relies on a decent ESR in the output cap for stable operation, something I missed on the initial design.  

## +3.3V Power Supply
[LP2980](https://www.ti.com/lit/ds/symlink/lp2980-n.pdf?ts=1645487021107)Linear supply used as clean power for the ADS1115 ADC.  Maximum output current 50mA.

# Linear Actuator / Chicken Door
The initial installation used [This cheap actuator from Amazon](https://www.amazon.com/gp/product/B00NM8H5SW/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)

However, the selection of the actuator depends a lot on your application and how your coop is built.  The size of door opening, how far it needs to travel, the amount of effort required to open/close the door all play a factor.  It's even possible you could use a different type of motor or mechanical design to open/close, presuming it operates at 12V.

# Other Sensors
* [Other Door Sensors](https://www.amazon.com/gp/product/B08FT91C1G/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
  * These are completely optional, and the coop assistant will work fine without them.  They are useful if you'd like Home Assistant to take some action when these doors change state.  Any old NC (Normally Closed) magnetic door/window sensor with a reed switch should work fine.
* [Coop light LED strip](https://www.amazon.com/gp/product/B075L4M9BJ/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
  * Really any light that can be powered by 12V output can be used here, keeping output current at or below 1A. These rope lights are super convenient and can be attached with the adhesive to the top of the coop. I don't recommend using the light to extend your hen's egg output.
* [Push Button Station for Manual Operation](https://www.amazon.com/Button-Station-Arrows-Roller-Shutter/dp/B073L9JX53/ref=sr_1_7?crid=1RX7MUA5O6UGY&keywords=up+down+stop+switch&qid=1645452754&sprefix=up+down+stop+switch%2Caps%2C184&sr=8-7)
  * The Assistant has the capability to add a local switch to control the chicken door actions (Open / Close / Stop).  Any NO/NO/NC switch like this should work, although I have not yet installed this functionality into my coop.  