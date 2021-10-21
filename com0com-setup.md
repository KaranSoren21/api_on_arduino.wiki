## <h1>[com0com](https://sourceforge.net/projects/com0com/)</h1>
![com0com1](https://github.com/KaranSoren21/api_on_arduino/blob/main/Documentation/com0com.jpg) 
<p>com0com is an application that virtually creates a serial port. We have to create virtual serial ports for the Arduino board as COM3 and javascript of Johnny - Five files as COM4. These virtual ports handled to connect the serial port component from the Proteus design Suite to the node.js server that Johnny - Five uses. Using com0com, we can create and configure the required number of virtual ports. This way, we can link more than one Arduino board or other components in the simulation. We need to configure the virtual ports and some useful commands to do so. In figure 5.1, we can see the com0com setting, enter the name of the virtual port as COM3 and COM4. Click the checkbox on either side of the virtual port next to use Ports Class, and finally, click Apply. Johnny-Five uses the Firmata protocol to communicate with the Arduino board. So, we need to set the baud rate of our serial ports to 57600. To do this, open the Command Prompt and run the following line:  </p>

## <h1>Command for setting virtual port COM3</h1>
![com3](https://github.com/KaranSoren21/api_on_arduino/blob/main/Documentation/COM3_.jpg)

## <h1>Command for setting virtual port COM4</h1>
![com4](https://github.com/KaranSoren21/api_on_arduino/blob/main/Documentation/com4_.jpg)