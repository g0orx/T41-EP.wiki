# T41-EP Wiki

I have made the following changes to my version of the T41-EP SDT.

Having used the MCP23017 port expander in a previous project I decided to make a PCB to mount the Encoders and switches on a single board that would be interfaced using the I2C bus.  The advantage is that there are less connections to the Main board (only uses one of the 10 way ribbon cables), has enough ports to include the switches on the encoders and has 2 left over that are used as outputs for LEDs.  Currently I have been using the LEDs for debugging the board, but they could be used to indicate more status.

I did not like the heat generated from the original power supply and I had also blown a couple of them from shorting out one of the voltages when testing the other boards. I have used the PicoPSU in an OpenHPSDR project so designed a simple board to allow one of these to be plugged in and used. In addition it also has the speaker outputs. Note that you could use a standard ATX power supply as well. The advantage of the PicoPSU is that there are versions that will run from 13.8v.

Below are some images of the boards.

## Front Panel using MCP23017 port expanders.

### Schematic - FrontPanel_Schematic.pdf
### Gerber Files - FrontPanel-1.4.zip

Front Panel - Front
![FrontPanel Front](https://github.com/g0orx/T41-EP/blob/main/FrontPanel/FrontPanel_Front.png)

![FrontPanel Front](https://github.com/g0orx/T41-EP/blob/main/FrontPanel/PXL_20230310_103726204.jpg)

Front Panel - Back
![FrontPanel Back](https://github.com/g0orx/T41-EP/blob/main/FrontPanel/FrontPanel_Back.png)

![FrontPanel Back](https://github.com/g0orx/T41-EP/blob/main/FrontPanel/PXL_20230310_103743937.jpg)


## Power supply for ATX 20 pin supply

Power Supply - Front
![PowerSupply Front](https://github.com/g0orx/T41-EP/blob/main/Power/T41Power_Front.png)

Power Supply - Back
![PowerSupply Front](https://github.com/g0orx/T41-EP/blob/main/Power/T41Power_Back.png)

PicoPSU - DC DC Converter

![PowerSupply PicoPSU](https://github.com/g0orx/T41-EP/blob/main/Power/picopsu-80-dc-dc-power-converter.jpg)

