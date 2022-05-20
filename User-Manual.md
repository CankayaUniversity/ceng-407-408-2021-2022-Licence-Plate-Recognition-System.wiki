# USER MANUAL

## A. Python Prerequisites:

### 1. Tesseract 4.0.0 Binaries:

[Index of /Tesseract Files](https://digi.bib.uni-mannheim.de/tesseract/) in link for 64 bit:
[Download for 64 bit](https://digi.bib.uni-mannheim.de/tesseract/tesseract-ocr-w64-setup-v4.1.0.20190314.exe)

Download binary exe file for setup. Execute the file. Use default settings for setup.

...

Use default language for setup.

...

Press Next button.

...

Press I Agree button.

...

Press Next > button.

...

Use default selection, press Next > button.

...

Use default installation folder, and press Next > button.

...

Press Install Button.

...

Press Next> button “when Setup was completed successfully” message is shown.

...

Press Finish to close Setup.

...


### 2. Adding Path to Environment Variables:

For accessing simply to tesseract command, add path to environment variables.

To access System Properties, press Windows+R keys, to run.

...

Type "sysdm.cpl" and press OK button. Then, select Advanced Tab.

...

Press, "Envrironment Variables…" button. It is necessary to restart the computer to save the changes.

...

On "User Variables" segment, select "Path" and press "Edit".

Press New and type, Tesseract Path as “C:\Program Files\Tesseract-OCR” Press OK. Close all Windows.

### 3. Installing Python

To download binary files for Python IDE go [Download Python | Python.org](https://www.python.org/downloads/).

Select Download Button:

...

Run executable file. 

...

Use default settings, press Next.

...

You can use Install for all user selection if you want, or us for only one user. Press Install.

...

Wait for installation.

...

When the installation completed press Close button.

...

You can also use Microsoft Store, to install app. Run Microsoft store, type python in search bar. And select version to install.

### 4. Installing OPENCV Binaries:

Open [OpenCV Page]( https://opencv.org/releases/)

...

Select version and press Windows button. Download executable file. Run file and use default settings.

...

### 4.Installing Python Libraries:

Open terminal for Windows:  Press Windows+R button. Type cmd.
On terminal:

Type: <i> pip install pytesseract </i>.

...

Type: <i> pip install opencv-python </i>.

...

## B. ESP32 CAM Prerequisites:

### 1. Installing Arduino IDE:

Go [Arduino Product Website](https://www.arduino.cc/en/software),  and download for Windows. 

...

Select win7 and newer.

...

Select JUST DOWNLAD button.

Run downloaded executable file. Use default settings for setup. It can also be selected Windows App Download option to use Windows Store interface.

### 2. Setting Up Arduino IDE:

In Arduino IDE go to File > Preferences section.

...

Enter the following [Additional Board Manager URL](https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json) into the “Additional Board Manager URLs” field:

...

Press OK Button.
Open the Boards Manager. Go to Tools > Board > Boards Manager…

...

...

It should be installed after a few seconds.

...


Select Tools > Port > Com ( which port is used by ESP32 CAM connected).

...

On Tools Menu, select  ESP32 > AI Thinker ESP32-CAM.


...

3. Setting Up ESP32 CAM Hardware:

Board Description:

...

Connection Diagram with FTDI card for connection between ESP32 CAM and computer.

To upload the code, follow the next steps:

Go to Tools > Board and select AI-Thinker ESP32-CAM.
Go to Tools > Port and select the COM port the ESP32 is connected to.
Then, click the upload button to upload the code.
After upload remove IO0 Gnd bridge and reset ESP32 CAM. Then, ESP32 CAM is ready to use.

...


The connection of the camera equipment containing the voltage regulator used to provide the voltage difference between the ESP32 CAM, the battery and the battery is as shown in the figure.


...

## C. Program Usage and Operation

Run Car Detection code via Python. As a result of the program, the tools are found as seen in the photo.

...

Run the License Plate Recognition code via Python. As a result of the program, the license plates of the vehicles are found as seen in the photo and written on the screen.

...









