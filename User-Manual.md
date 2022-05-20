# USER MANUAL

* [A. Python Prerequisites](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#a-python-prerequisites)
  * [1. Tesseract 4.0.0 Binaries:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#1-tesseract-400-binaries)
  * [2. Adding Path to Environment Variables:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#2-adding-path-to-environment-variables)
  * [3. Installing Python:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#3-installing-python)
  * [4. Installing OpenCV Binaries:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#4-installing-opencv-binaries)
  * [5.Installing Python Libraries:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#5installing-python-libraries)
* [B. ESP32 CAM Prerequisites](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#b-esp32-cam-prerequisites)
  * [1. Installing Arduino IDE:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#1-installing-arduino-ide)
  * [2. Setting Up Arduino IDE:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#2-setting-up-arduino-ide)
  * [3. Setting Up ESP32 CAM Hardware:](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#3-setting-up-esp32-cam-hardware)
* [C. Program Usage and Operation](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/wiki/User-Manual#c-program-usage-and-operation)

## A. Python Prerequisites

### 1. Tesseract 4.0.0 Binaries:

[Index of /Tesseract Files](https://digi.bib.uni-mannheim.de/tesseract/) in link for 64 bit:
[Download for 64 bit](https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-w64-setup-v4.1.0.20190314.exe)

Download binary exe file for setup. Execute the file. Use default settings for setup.

![1](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/1.png)

Use default language for setup.

![2](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/2.png)

Press Next button.

![3](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/3.png)

Press I Agree button.

![4](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/4.png)

Press Next > button.

![5](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/5.png)

Use default selection, press Next > button.

![6](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/6.png)

Use default installation folder, and press Next > button.

![7](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/7.png)

Press Install Button.

![8](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/8.png)

Press Next> button “when Setup was completed successfully” message is shown.

![9](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/9.png)

Press Finish to close Setup.

### 2. Adding Path to Environment Variables:

For accessing simply to tesseract command, add path to environment variables.

To access System Properties, press Windows+R keys, to run.

![10](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/10.png)

Type "sysdm.cpl" and press OK button. Then, select Advanced Tab.

![11](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/11.png)

Press, "Envrironment Variables…" button. It is necessary to restart the computer to save the changes.

![12](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/12.png)

On "User Variables" segment, select "Path" and press "Edit".

![13](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/13.png)

Press New and type, Tesseract Path as “C:\Program Files\Tesseract-OCR” Press OK. Close all Windows.

### 3. Installing Python:

To download binary files for Python IDE go [Download Python | Python.org](https://www.python.org/downloads/).

Select Download Button:

![14](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/14.png)

Run executable file. 

![15](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/15.png)

Use default settings, press Next.

![16](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/16.png)

You can use Install for all user selection if you want, or us for only one user. Press Install.

![17](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/17.png)

Wait for installation.

![18](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/18.png)

When the installation completed press Close button.

It can also be used Microsoft Store to install app. Run Microsoft store, type python in search bar. And select version to install.


### 4. Installing OpenCV Binaries:

Open the [OpenCV Page]( https://opencv.org/releases/).

![19](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/19.png)

Select version and press Windows button. Download executable file. Run file and use default settings.


### 5.Installing Python Libraries:

Open terminal for Windows:  Press Windows+R button. Type cmd.
On terminal:

Type: <i> pip install pytesseract </i>.

![20](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/20.png)

Type: <i> pip install opencv-python </i>.

![21](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/21.png)


## B. ESP32 CAM Prerequisites

### 1. Installing Arduino IDE:

Go [Arduino Product Website](https://www.arduino.cc/en/software),  and download for Windows. 

![22](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/22.png)

Select Win7 and newer.

![23](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/23.png)

Select JUST DOWNLAD button.

Run downloaded executable file. Use default settings for setup. It can also be selected Windows App Download option to use Windows Store interface.

### 2. Setting Up Arduino IDE:

In Arduino IDE go to File > Preferences section.

![24](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/24.png)

Enter the following [Additional Board Manager URL](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json) into the “Additional Board Manager URLs” field:

![25](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/25.png)

Press OK Button.
Open the Boards Manager. Go to Tools > Board > Boards Manager…

![26](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/26.png)

![27](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/27.png)

It should be installed after a few seconds.

![28](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/28.png)

Select Tools > Port > Com ( which port is used by ESP32 CAM connected).

![29](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/29.jpg)

On Tools Menu, select  ESP32 Arduino > AI Thinker ESP32-CAM.


![30](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/30.png)

### 3. Setting Up ESP32 CAM Hardware:

Board Description:

![31](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/31.jpg)

Connection Diagram with FTDI card for connection between ESP32 CAM and computer as shown in the figure.

![32](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/32.png)

To upload the code, follow the next steps:

Go to Tools > Board and select AI-Thinker ESP32-CAM.
Go to Tools > Port and select the COM port the ESP32 is connected to.
Then, click the upload button to upload the code.
After upload remove IO0 Gnd bridge and reset ESP32 CAM. Then, ESP32 CAM is ready to use.

![33](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/33.jpg)

The connection of the camera equipment containing the voltage regulator used to provide the voltage difference between the ESP32 CAM, the battery and the battery is as shown in the figure.

![34](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/34.jpg)


## C. Program Usage and Operation

Run Car Detection code via Python. As a result of the program, the tools are found as seen in the photo.

![35](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/35.png)

Run the License Plate Recognition code via Python. As a result of the program, the license plates of the vehicles are found as seen in the photo and written on the screen.

![36](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Licence-Plate-Recognition-System/blob/main/Wiki%20Images/User-manual_images/36.png)








