# Enclosure / Mounting
The project is designed to be mounted on a DIN rail inside the coop.  The enclosure is not designed to be weather proof.  The following components were used in the initial prototype:
* [13" aluminum DIN rail](https://www.amazon.com/gp/product/B088FC2KB8/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* [BUD Industries DMB-4774 enclosure](https://www.amazon.com/gp/product/B005UP57E4/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)
  * The PCB for this project is designed to exactly fit inside this enclosure. For other applications, you'll likely have to do some modifications.
* [12V power supply](https://www.amazon.com/gp/product/B00MEKLTKY/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
  * This power supply is DIN rail mountable to make the assembly clean, but any 12V power supply should do, so long as it can output 3A.  Using a different linear actuator may increase power supply requirements.

# Printed Circuit Board (PCB)
A custom PCB contains circuitry necessary for interfacing with the microcontroller, driving the motor and coop light.  Rev A of the PCB (attached to this repo) was built, tested, and used in a coop.  There were a few small bugs with Rev A (see Issues queue) which were addressed in Rev B of the PCB (also attached).  However Rev B has never actually been built, so all documentation here will reference the Rev A design.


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