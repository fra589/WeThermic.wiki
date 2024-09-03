<p align="center">(Recommended procedure with Microsoft Windows)</p>

Prerequisites: Before starting, you must have correctly installed the driver (available here: https://www.wemos.cc/en/latest/ch340_driver.html) and connected your Wemos D1 mini card.

The firmware (part of the software managing the hardware) and the application (part managing the web interface) of the WeThermic weather station are available (already compiled and ready to use) here: https://github.com/fra589/WeThermic/releases

1) Download the latest available release of both elements:
  - WeThermic.firmware\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
  - WeThermic.application\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
2) Download the "Flash download tool" software here: https://www.espressif.com/en/support/download/other-tools
  - Unzip and run the unzipped program: flash_download_tool_<version>.exe
<p align="center"><img align="center" width="80%" src="https://github.com/user-attachments/assets/df4e3046-ee23-4163-bdef-d7daa41f1958" /></p>

  - Click OK.
<p align="center"><img align="center" src="https://github.com/user-attachments/assets/e74b6183-09a2-471a-9ed5-2db7c9eda94f" /></p>

  - Check the first line, 
    - click on the ![image](https://github.com/user-attachments/assets/be0abb00-6d5c-48d6-8517-9b9ffe1bd8d2) button on the same line to select the firmware file,
    - enter the address = 0x0 in the box to the right of the line,
  - check the second line
    - select the application file,
    - enter the address 0x200000,
  - at the bottom of the window, select the COM port on which the Wemos D1 mini card is connected as well as the communication speed (BAUD) at 460800,
<p align="center"><img align="center" src="https://github.com/user-attachments/assets/3d4e803b-da03-4f06-a678-e8537fb44f7a" /></p>

  - finally, click on the START button:

  - At the end of the upload to the Wemos D1 card, the flashing program displays "FINISH" in blue:
<p align="center"><img align="center" src="https://github.com/user-attachments/assets/38a80c22-de72-4e17-9e48-7fa1bef4b909" /></p>

<p align="center" style="bold">
Your Wemos D1 mini card is ready<br />to operate your WeThermic weather station.
</p>




