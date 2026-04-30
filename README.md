# Cybersecurity : CSN150
Project: ESP32-CAM Soft-AP Web Server

## Purpose
The goal of this project was to configure an ESP32-CAM (AI-Thinker model) to operate as a Soft Access Point (Soft-AP). This allows the camera to host its own localized Wi-Fi network, enabling direct peer-to-peer video streaming to a smartphone or laptop without requiring an external internet router.

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/

## Video

ESP32-CAM Setup and Streaming

##### Other Links: 

##### AI GPTs used

Gemini pro

## Steps I followed
Soft Access Point
Because the ESP32-CAM doesn’t connect further to a wired network (like your router), it is called soft-AP (soft Access Point).

This means that if you try to load libraries or use firmware from the internet, it will not work (like including JavaScript libraries). It also doesn’t work if you try to make HTTP requests to services on the internet (like sending an email with a photo, for example).

ESP32-CAM Video Web Server Access Point (AP)
In this tutorial, we’ll show you how to set the ESP32 as an access point. As an example, we’ll modify the CameraWebServer project that comes with the Arduino IDE. Then, you should be able to modify any of your projects to set the ESP32-CAM as an access point.

In your Arduino IDE, go to File > Examples > ESP32 > Camera > CameraWebServer.

Then, modify the code to act as an access point as we’ll explain.

Customize the SSID and Password
You need to define an SSID name and a password to access the ESP32-CAM access point. In this example we’re setting the ESP32 SSID name to ESP32-CAM Access Point. You can modify the name to whatever you want. The password is 123456789, but you can and should also modify it.

const char* ssid = "ESP32-CAM Access Point";
const char* password = "123456789";
Setting the ESP32-CAM as an Access Point
In the setup(), remove the following lines (set the ESP32 as a station):

WiFi.begin(ssid, password);
while (WiFi.status() != WL_CONNECTED) {
  delay(500);
  Serial.print(".");
}
Serial.println("");
Serial.println("WiFi connected");
And add the following to set the ESP32 as an access point using the softAP() method:

WiFi.softAP(ssid, password);
There are also other optional parameters you can pass to the softAP() method. Here’s all the parameters:

softAP(const char* ssid, const char* password, int channel, int ssid_hidden, int max_connection)
ssid (defined earlier): maximum of 63 characters;
password (defined earlier): minimum of 8 characters; set to NULL if you want the access point to be open
channel: Wi-Fi channel number (1-13)
ssid_hidden: (0 = broadcast SSID, 1 = hide SSID)
max_connection: maximum simultaneous connected clients (1-4)
This is what you need to include in your web server sketches to set the ESP32-CAM as an access point.

You can download the complete code here.

Connecting to the ESP32-CAM Access Point
After uploading the code, you can connect to the ESP32-CAM access point to access the web server. You don’t need to connect to a router.

In your smartphone open your Wi-Fi settings and tap the ESP32-CAM Access Point network:

Connect to ESP32-CAM Access Point Smartphone
Type the password you’ve defined earlier in the code.

Connect to ESP32-CAM Access Point Smartphone Insert Password
Open your web browser and type the IP address 192.168.4.1. The video streaming web server page should load:

Video Streaming Web Server ESP32-CAM Access Point
 
To connect to the access point on your computer, go to the Network and Internet Settings, select the “ESP32-Access-Point“ and insert the password.

Connect to ESP32-CAM Access Point Computer
And it’s done! Now, to access the ESP32-CAM web server page, you just need to type the IP address 192.168.4.1 in your browser.

## Problems and Solutions
Cause: The void loop() function was accidentally deleted during code modification.

Solution: Re-inserted an empty void loop() { delay(10000); } to satisfy the Arduino compiler requirements.

**Problem:**
Cause: The board was still running the previous "Station Mode" code or using cached Wi-Fi credentials from the router.

Solution: Performed a clean upload of the new code and used the physical RST button on the board to force the initialization of the WiFi.softAP() sequence.

### Example Problem
N/A
**Problem:** Arduino code will not load on ESP32 Cam.
**Solution:** Camera drivers were incorrect I needed to install the driver: [https://www.wch-ic.com/downloads/CH341SER_ZIP.html](https://github.com/martin-ger/esp32_nat_router).  I used file, "CH341SER.ZIP" and it worked.

## Final Report

The project successfully demonstrates the capability of the ESP32-CAM to function as a mobile surveillance node. By transitioning from Station to Soft-AP mode, the device's utility is expanded to field environments. The final implementation provides a stable Wi-Fi signal, a functioning web interface, and a low-latency QVGA/VGA video stream.
