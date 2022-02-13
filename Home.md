## Home Assistant Entities
**Entity Types in Bold** (Device class shown in parenthesis)

**Sensor**
* Temperature (temperature)
* Humidity (humidity)
* Illuminance (illuminance)

**Binary Sensor**
* Main Door (door)
* Nesting Box Lid (door)

**Cover**
* Chicken Door (door) - This is a current based cover in ESPHome, using the ADS1115 analog to digital converter.  PCB can accommodate either an actual IC (good luck finding that), or the ADS1115 arduino add on board

**Light**
* Coop Interior Light - An output for driving a 12V LED strip

**Select**
* Door Mode - Automatic / Manual operation

**Number**
* Door Setpoint - Illuminance when door opens/closes, when 'Automatic' Door Mode is selected
