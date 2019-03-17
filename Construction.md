  
## Construction Notes  

The program presumes the NeoPixel data connection will be connected to pin D5 on the BLE Beetle. I like to use the 3-pin JST connectors
for NeoPixels, so the controller can be disconnected from the lighting harness for reprogrammng.
While rated for 5V (easily provided by a USB power bank), the BLE Beetle can also happily run on the 3.7 VDC provided by a LiPo
(lithium-polymer) battery. Most NeoPixels will also happily run at this voltage, which makes powering small wearables like the collar
version of this project easier.
The plus and minus terminals are easy to find as their holes are in the shape of a **+** and a **-**. Here are some photos 
showing examples of wiring for USB and LiPo use.

<img src="https://github.com/KPRoche/BLE-Beetle-Belt/blob/master/images/IMG_3531.jpg" width='250px' align='left' alt-text='two BLE beetles showing output wiring for NeoPixels. One (short wires) includes a connector for LiPo power connection' >
<img src="https://github.com/KPRoche/BLE-Beetle-Belt/blob/master/images/IMG_3535.jpg" width='250px' align alt-text='close-up of two BLE beetles showing output wiring for NeoPixels. One (short wires) includes a connector for LiPo power connection' >
<br>
<img src="https://github.com/KPRoche/BLE-Beetle-Belt/blob/master/images/IMG_3532.jpg" width='250px' align = 'left' alt-text='close-up of BLE Beetle wired for NeoPixels and LiPo power connection'>
<img src="https://github.com/KPRoche/BLE-Beetle-Belt/blob/master/images/IMG_3534.jpg" width='250px' alt-text='close-up of BLE Beetle wired for NeoPixels, no extra power connection'>
After testing, I recommend covering the board with large heat-shrink tubing or (less-optimal) electrical tape.
<hr>


