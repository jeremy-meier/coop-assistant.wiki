1. Linear actuator to open/close door (Motor Drive?)
2. LCD screen for configuration 
3. Timer for fixed open/close time
4. Light sensor for dawn/dusk opening, with offset minutes
5. Temperature and humidity sensors
5. Sensor to prevent closing door with chicken in it
6. Integrated with Home Assistant via MQTT
7. Manual open/close switch on coop exterior.
8. How to deal with power outage?
9. Use captive portal for wifi/mqtt configuration
9. Enclosure?

MQTT Integration
1. Use 'Cover' for door 
> * https://www.home-assistant.io/integrations/cover.mqtt/
> * State at the minimum
> * Also perhaps position?  Would need feedback on linear actuator, or some other method of measuring position.
2. Mode - Set time vs. light
> * Not sure how to represent this in Home Assistant
3. Use 'Sensor' for temperature/humidity


