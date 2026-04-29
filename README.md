# Cybersecurity : CSN150
Project: ESP32 Camera

## Purpose
Set up the ESP32 camera, be abe to used the camera by connecting to your wi-fi router

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

https://lastminuteengineers.com/getting-started-with-esp32-cam/

##### Video 1: 

https://www.youtube.com/watch?v=4inE-n6kXSE

##### Other Links: 

##### AI GPTs used

Gemini pro

## Steps I followed
ESP32-CAM Hardware Overview
The ESP32-CAM is a small, low-cost development board that combines the powerful ESP32 chip with a 2-megapixel camera and a microSD card slot for saving pictures and videos. This makes it a self-contained module for vision projects and Internet of Things (IoT) applications. Let’s explore what makes this little device so capable.

The ESP32-S Processor
At the heart of the ESP32-CAM is the ESP32-S System-on-Chip (SoC) made by Ai-Thinker. A “system-on-chip” means it contains almost everything a small computer needs—the microprocessor, RAM, storage, and peripherals—all on a single chip.

ESP32 CAM ESP32S Module
The ESP32-S has a Tensilica Xtensa® LX6 microprocessor with two 32-bit cores that can run at an incredible speed of up to 240 MHz. This high speed allows the ESP32-CAM to handle demanding tasks such as video processing, facial recognition, and even basic artificial intelligence applications.

The Memory
Memory is paramount for complex tasks. The ESP32-S includes 520 kilobytes of built-in RAM. However, this amount of memory alone isn’t enough for RAM-intensive tasks like image or video processing. That’s why the ESP32-CAM includes an additional 4 megabytes of external PSRAM (Pseudo-Static RAM).

ESP32 CAM RAM Flash Memory PSRAM
Besides RAM, the chip also includes 4 megabytes of flash memory to store programs and data permanently.

The Camera
One of the most distinctive features of the ESP32-CAM is its built-in OV2640 camera. This is a 2-megapixel CMOS image sensor with built-in image signal processing and JPEG compression.

The OV2640 can capture images at resolutions up to 1600×1200 (UXGA) and supports several output formats, including JPEG, RGB565, and YUV422.

ESP32 CAM OV2640 Camera Sensor
The camera connects to the board through a 24-pin FPC socket, which means you can actually remove the OV2640 and replace it with a different compatible camera, like the OV3660 if you need higher resolution images. You can find a complete list of compatible cameras on GitHub.

The Storage
Beyond the built-in memory, the ESP32-CAM has a MicroSD card slot that accepts cards between 4 GB and 32 GB, formatted in FAT32. This gives you plenty of room for saving thousands of photos or hours of video footage.

ESP32 CAM microSD Card Slot
The Antenna
For wireless communication, the ESP32-CAM provides both an on-board PCB trace antenna and a u.FL connector for attaching an external antenna. The built-in antenna works well for most projects where the board is relatively close to your WiFi router, while an external antenna can greatly extend the range and improve signal stability—especially when your board is inside a box or case, or when you’re using it outdoors where the signal might be weaker.

There is an antenna-selection jumper (a small zero-ohm resistor) that lets you switch between the two antennas.

ESP32 CAM PCB Antenna uFL Connector Selection Jumper
If you want to use an external antenna, you can follow these instructions.

LEDs
The ESP32-CAM includes two LEDs:

ESP32 CAM LEDs and GPIO Pin Numbers
A white flash LED located near the camera lens is intended to be used as a camera flash, but it can also be used for general illumination. It is connected to GPIO 4 and user-programmable.

There is also a small red LED on the back of the board that’s perfect for showing status information, like whether the device is connected to WiFi or currently recording. It is connected to GPIO 33 and is also user-programmable.

Technical Specifications
To summarize, the ESP32-CAM has the following specifications.

Processors:
CPU: Xtensa dual-core 32-bit LX6 microprocessor, operating at 240 MHz and performing at up to 600 DMIPS
Ultra low power (ULP) co-processor
Memory:
520 KB SRAM
4MB External PSRAM
4MB internal flash memory
Wireless connectivity:
Wi-Fi: 802.11 b/g/n
Bluetooth: v4.2 BR/EDR and BLE (shares the radio with Wi-Fi)
Camera:
2 Megapixel OV2640 sensor
Array size UXGA 1622×1200
Output formats include YUV422, YUV420, RGB565, RGB555 and 8-bit compressed data
Image transfer rate of 15 to 60 fps
Built-in flash LED
Support many camera sensors
Supports microSD card
Security:
IEEE 802.11 standard security features all supported, including WFA, WPA/WPA2 and WAPI
Secure boot
Flash encryption
1024-bit OTP, up to 768-bit for customers
Cryptographic hardware acceleration: AES, SHA-2, RSA, elliptic curve cryptography (ECC), random number generator (RNG)
Power management:
Internal low-dropout regulator
Individual power domain for RTC
5μA deep sleep current
Wake up from GPIO interrupt, timer, ADC measurements, capacitive touch sensor interrupt
Schematic and Datasheets
For more information on ESP32-CAM, please refer to:

ESP32-CAM Datasheet
ESP32-CAM schematic diagram
OV2640 Camera Datasheet
ESP32-CAM Power Consumption
The ESP32-CAM can use quite a bit of power depending on what it’s doing. When it is on standby and not streaming video, it uses about 80 mA of current. While streaming video, it draws around 100 to 160 mA. If you turn on the flash LED while streaming, the power usage can rise to about 270 mA.

Here’s a quick summary:

Operation mode	Power Consumption
Stand by	80 mAh
In streaming	100~160 mAh
In streaming with flash	270 mAh
Because of this, having a stable power supply is very important. If the power source is too weak, the board might restart repeatedly or fail to initialize the camera properly.

ESP32-CAM Pinout
The ESP32-CAM has a total of 16 pins. To make things easier to understand, we’ll look at pins that serve similar purposes together.

ESP32 CAM Pinout
Power Pins The board has two pins for supplying power: one labeled 5V and another labeled 3V3. Technically, you can power the ESP32-CAM through either the 3V3 pin or the 5V pin. However, many users have experienced issues when using the 3V3 option, so it’s strongly recommended that you always power your ESP32-CAM through the 5V pin instead. There’s also a VCC pin that normally provides 3.3V from the onboard voltage regulator, but it can also be set to output 5V by adjusting the small zero-ohm link (a tiny jumper) near the VCC pin.

GND is the ground pin.

GPIO Pins The ESP32-S chip itself has 32 GPIO pins. However, because many of these pins are already being used internally by the camera and the PSRAM memory, only 10 GPIO pins are actually available for you to use on the ESP32-CAM board. These pins can be assigned a variety of peripheral duties, such as UART, SPI, ADC, and Touch.

UART Pins The ESP32-S chip has two UART interfaces—UART0 and UART2. Unfortunately, only the RX pin (GPIO 16) of UART2 is accessible on the board. This means UART0 (GPIO 1 and GPIO 3) is the only fully usable UART interface on the ESP32-CAM. Unlike many other development boards, the ESP32-CAM doesn’t have a built-in USB interface. Because of this, the UART0 pins are used for both flashing the firmware (uploading code to the board) and communicating with UART devices such as GPS modules, fingerprint sensors, or distance sensors.

MicroSD Card Pins are used to connect with the microSD card slot on the board. However, if your project doesn’t need to use a microSD card, you can treat these pins as regular input and output pins.

ADC Pins let you read analog signals from sensors. Please note that only the ADC2 pins are available on this board. And because these pins are shared with the Wi-Fi module, they cannot be used for analog input when Wi-Fi is turned on.

Touch Pins can detect when a capacitive load, such as a human finger, comes close to them. The ESP32-CAM has seven of these touch-sensitive pins. You can use these pins to create touch-sensitive buttons or controls for your projects without needing any physical switches.

SPI Pins The ESP32-CAM features one SPI interface (VSPI), which can operate in both master and slave modes.

PWM Pins The ESP32-CAM has 10 PWM channels, which means it can generate PWM signals on all of its GPIO pins. PWM, or Pulse Width Modulation, is a technique used to control things like motor speed or LED brightness by rapidly switching the signal on and off.

If you want to dive deeper into the details of each pin, you can check our ESP32-CAM pinout reference guide. This guide explains which GPIO pins are completely safe to use and which pins you should be careful with.

Uploading Code to the ESP32-CAM
Uploading code to the ESP32-CAM can be a bit tricky because, unlike most other development boards, it doesn’t have a built-in USB port. That means you can’t just plug it into your computer with a USB cable to upload your code.

To get around this, you’ll need an extra piece of hardware. You have two main options: you can use a USB-to-serial adapter (also called an FTDI adapter) or you can get an ESP32-CAM-MB programmer adapter board that makes the whole process much easier.

Using the FTDI Adapter
If you choose to use an FTDI adapter, here’s how you connect it to the ESP32-CAM module:

ESP32 CAM FTDI Adapter Connections
Many FTDI adapters come with a small jumper that lets you select between 3.3V and 5V output. Since we’re powering the ESP32-CAM with 5V, make sure the jumper is set to 5V before connecting anything.

Please note that the GPIO 0 pin is connected to Ground. This connection puts the ESP32-CAM into programming mode so it can receive your code. However, once you’ve finished uploading your program, you must disconnect this connection.

Remember! You’ll need to make this connection every single time you want to upload a new program to your board.

Using the ESP32-CAM-MB Adapter (Recommended)
Because wiring the FTDI adapter can be a little tedious, many users prefer using the ESP32-CAM-MB adapter, which makes uploading code much easier.

You just place your ESP32-CAM on top of the adapter, plug in a micro USB cable, and click the Upload button in the Arduino IDE. That’s all there is to it—no jumper wires, no manual connections to worry about.

esp32 cam mb adapter
Setting Up the Arduino IDE
Before you can program your ESP32-CAM, you need to prepare the Arduino IDE on your computer. This involves two main steps:

Installing the ESP32 Board
To work with the ESP32-CAM, or any ESP32-based board, in the Arduino IDE, you first need to install the ESP32 board package. This package adds all the necessary tools and libraries that let Arduino IDE understand how to program ESP32 devices.

If you haven’t done this before, follow this tutorial:

Tutorial of Programming ESP32 in Arduino IDE
Installing ESP32 Board in the Arduino IDE
The ESP32 microcontroller has quickly become one of the most popular boards among hobbyists, engineers, and people interested in the Internet of Things (IoT). It’s...
Selecting the Board and Port
Now, connect your ESP32-CAM to your computer using either an FTDI adapter or the ESP32-CAM-MB board with a USB cable.

In the Arduino IDE, click the dropdown menu at the top and choose “Select Other Board and Port“. If you’re using an older version of the IDE, go to Tools > Board instead.

arduino ide board and port dropdown menu
A list of boards will appear. From that list, select “AI-Thinker ESP32-CAM.”

selecting esp32cam board arduino ide boards manager
Next, choose the correct COM port for your ESP32-CAM. If you’re not sure which one it is, here’s a quick trick: Unplug your ESP32-CAM and see which port disappears from the list. Then plug it back in and select that port.

esp32 cam port selection
That’s it! Your Arduino IDE is now set up and ready to program your ESP32-CAM.

ESP32-CAM Example 1 : Blink
Now that you’ve completed all the setup steps, you’re ready to run your first program on the ESP32-CAM!

Let’s start with the simplest program possible: the classic Blink sketch! This program makes the onboard Camera Flash LED blink on and off.

int flashPin = 4;

void setup() {
  pinMode(flashPin, OUTPUT);
}

void loop() {
  digitalWrite(flashPin, HIGH);
  delay(1000);
  digitalWrite(flashPin, LOW);
  delay(1000);
}

Once you’ve uploaded the sketch to the ESP32-CAM, the onboard Camera Flash LED should start blinking!

If you’re using an FTDI adapter, first disconnect it from the computer, then disconnect GPIO 0 from GND. After that, plug the adapter back into the computer.

Congratulations! Your ESP32-CAM is now running its first program.

ESP32-CAM Example 2 : Live Video Streaming Server
Now, let’s take things to the next level by turning your ESP32-CAM into a live video streaming server. It’s a fantastic demonstration of just how capable the ESP32-CAM really is!

You can find this example by navigating to File > Examples > ESP32 > Camera > CameraWebServer.

esp32 cam camerawebserver example
Before uploading, you’ll need to make a few small modifications to the code.

First, locate the section in the code where you must enter your Wi-Fi credentials. Replace the placeholders with your network’s SSID (name) and password. This information tells your ESP32 which network to connect to.

esp32 cam camerawebserver changing wi fi credentials
Next, you need to specify which camera model you’re using. Click on the “board_config.h” tab in the Arduino IDE. Since we’re working with the AI-THINKER model of the ESP32-CAM, you need to find the line that says “CAMERA_MODEL_AI_THINKER” and uncomment it. Make sure all the other camera model options remain commented out.

esp32 cam camerawebserver changing camera model
Once you’ve made these changes, go ahead and upload the sketch to your ESP32-CAM.

Accessing the Video Streaming Server
After uploading the sketch, open the Serial Monitor and make sure the baud rate is set to 115200. Then press the Reset button on your ESP32-CAM. If everything is working correctly, the ESP32 will connect to your Wi-Fi network and print out a message that says “Camera Ready!” along with the IP address that your router assigned to your ESP32-CAM.

esp32 cam camerawebserver ip address
Now, open a web browser on your computer or phone and type in the IP address. Just make sure your device is connected to the same Wi-Fi network as the ESP32-CAM, or you won’t be able to reach it.

You should see a web page hosted by the ESP32-CAM. To start watching the live video feed from your camera, simply click the “Start Stream” button.

ESP32 CAM Live Video Streaming
On the left side of the web page, you’ll find various camera controls. You can adjust settings such as resolution, frame rate, brightness, contrast, and saturation to customize your video feed.

ESP32 CameraWebServer Controls
If you want to capture a single photo, just click the “Get Still” button. Keep in mind that when you do this, the image gets downloaded directly to your computer rather than being saved to the microSD card in the ESP32-CAM.

## Problems and Solutions
didn't have any error 

**Problem:**
N/A
### Example Problem
N/A
**Problem:** Arduino code will not load on ESP32 Cam.
**Solution:** Camera drivers were incorrect I needed to install the driver: [https://www.wch-ic.com/downloads/CH341SER_ZIP.html](https://github.com/martin-ger/esp32_nat_router).  I used file, "CH341SER.ZIP" and it worked.

## Final Report

The project successfully resulted in a functional Live Video Streaming Server. The interface allows for real-time adjustments of resolution, brightness, and contrast, as well as the ability to "Get Still" images directly through a web browser.
