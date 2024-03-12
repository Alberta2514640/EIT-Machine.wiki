# Development of the GUI using PySimpleGUI
As stated in the design rationale for the software, we decided to use Python and the library PySimpleGUI. 

## Functionality of the GUI
The expected functionality of the GUI is as follows:
* Allow for switching between channels
  * 16 different channels
* Configure each of the individual channels
  * Separate parameters for each channel
  * Turn on/off the channel
* Configure the following parameters for each channel
  * Frequency
  * Amplitude
  * Offset
  * Phase
* Be able to parse the input data obtained from the ADCs 
* Export data obtained from ADCs
  * In raw format 
* Real-time preview for waveform using a graph
* Incorporate the pyEIT library into the GUI

## Planning & Implementation
As part of our initial process, we designed a mock up of the GUI using Figma, as presented below:
![](https://github.com/Alberta2514640/picoAWG/blob/capstone/AWG_DesktopApp/GUIDesign/Figma.png)
Our goal was to develop a simple, compact and fluid GUI. 

The main window was drawn using the PySimpleGUI Window() function, which takes in layouts to structure the window.
To implement switching between channels, a simple drop-down menu was created using the Combo() function from the PySimpleGUI library. Switching to a different channel would call the change_channel function and send data to the Raspberry Pi Pico. The implementation of the parameters of amplitude, frequency and phase involved value boxes using the Spin() function. The functionality of turning a channel on/off was implemented using the PySimpleGUI Slider() function. Modifying the slider would send a call to the _____ function, which would send a serial message to the embedded software, indicating that the channel status should be changed.

Below is a screenshot of the current implementation.
![](https://github.com/Alberta2514640/picoAWG/blob/capstone/AWG_DesktopApp/GUIDesign/Designed.png)

# Functions
Here is the documentation/explanation for the functions written for the GUI.

## Main functionality
### send_serial_message(message):
This function handles sending messages over a serial connection, in this case sending a message to the Raspberry Pi Pico.

**Parameters:**
* message: Takes in a message containing the message to be sent over the serial connection.


### make_window(mode, theme = None):
This function creates the main GUI window based off of the layout 

### change_channel(window)
This function handles the changing of channels and updates the parameters accordingly. It begins by saving the current channel parameters and statuses to the global variables and then sends a serial message containing a message and some data. Finally, it updates the window with the parameters of the selected channel.

**Parameters:**
* window: Takes in the current window so that the function can make modifications to it.


## Graphing
###