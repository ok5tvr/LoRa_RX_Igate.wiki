Requirements

Hardware: ESP32 board (e.g., Heltec WiFi LoRa 32) with a LoRa module and OLED display.
Connections: LoRa antenna (433 MHz), Wi-Fi connection (in iGate mode), or USB for initial setup.
Software: Arduino IDE with installed libraries (LoRa, ESPAsyncWebServer, AsyncElegantOTA, Adafruit_GFX, Adafruit_SSD1306, APRS-Decoder, WiFi, SPIFFS, NTPClient).

1. Program Installation

Download the Code: Obtain the LoRa_RX_iGate_Digi.ino code from the previous response or from GitHub (e.g., https://github.com/ok5tvr/LoRa_RX_Igate).
Install Libraries:

In Arduino IDE, go to Sketch > Include Library > Manage Libraries and install:

LoRa
ESPAsyncWebServer
AsyncElegantOTA
Adafruit_GFX
Adafruit_SSD1306
APRS-Decoder
WiFi
SPIFFS
NTPClient




Upload the Code:

Connect the ESP32 via USB.
In Arduino IDE, select the correct board (e.g., Heltec WiFi LoRa 32) and port.
Upload the code using Upload.



2. Initial Configuration

Edit Configuration:

Modify the config.txt file in SPIFFS (created automatically on first boot) or edit the code directly in the variables section:

ssid: Wi-Fi network name (e.g., Vlas_dolni_vlkys).
password: Wi-Fi network password.
call: Your callsign (e.g., OK5TVR-17).
lon and lat: GPS coordinates in APRS format (e.g., 4947.18N, 01317.10E).
sym: APRS symbol (e.g., L for LoRa iGate).
tool: Comment (e.g., RX_Igate_LoRA by OK5TVR).
Alt: Altitude in meters (e.g., 324.0).
aprs_filter: APRS-IS filter (e.g., 10m).
servername: APRS server (e.g., czech.aprs2.net).
aprs_port: Server port (e.g., 14580).
password_aprs: APRS password for your callsign.
pouzitPevnouIP: Use static IP (true/false).
local_IP, gateway, subnet, primaryDNS, secondaryDNS: Network settings for static IP.
digi_mode: 0 for iGate, 1 for Digi.
digi_AP: 0 for AP mode off, 1 for on.
ap_password: AP mode password (e.g., mojeheslo123).




Save config.txt:

If editing config.txt, upload it to SPIFFS using the Arduino IDE tool ESP32 Sketch Data Upload.



3. Starting the Device

Power On the Device:

After uploading the code, the OLED display shows the callsign, program version, and status (e.g., iGate, DIGI, or AP).
In AP mode, a Wi-Fi network named [callsign]_AP (e.g., OK5TVR-17_AP) is created.


Connect to Wi-Fi:

AP Mode: Connect to the [callsign]_AP network using the password in ap_password (default: mojeheslo123). Open a browser and go to http://192.168.4.1.
iGate Mode: The device connects to the Wi-Fi network specified in ssid and receives an IP address (shown on the OLED). Go to http://[assigned IP address] (e.g., http://192.168.1.189).


Access the Web Interface:

The main page (/) displays received APRS packets, distance, azimuth, RSSI, S/N, and telemetry.
The /nastaveni page allows editing of configuration (SSID, password, callsign, etc.). Saving changes restarts the device with the new settings.
The /update page (via AsyncElegantOTA) allows firmware updates.



4. Usage

iGate Mode (digi_mode = 0, digi_AP = 0):

Receives LoRa packets and forwards them to the APRS-IS server.
Sends periodic beacons and telemetry to APRS-IS.
Displays received packets on the web and OLED.


Digi Mode (digi_mode = 1, digi_AP = 0):

Receives and relays LoRa packets with path adjustments (e.g., WIDE1-1, WIDE2-2).
Sends beacons and telemetry via LoRa.
Web interface is unavailable (Wi-Fi is off).


AP Mode (digi_AP = 1):

Creates a Wi-Fi access point for configuration.
Receives and displays LoRa packets on the web.
Does not forward packets to APRS-IS or perform digipeating.



5. Web Configuration

Go to /nastaveni (e.g., http://192.168.4.1/nastaveni in AP mode).
Fill out the form with desired values (SSID, password, callsign, etc.).
Click “Save and Restart.” The device restarts with the new configuration.
Note: Ensure correct formats (e.g., GPS coordinates as 4947.18N, IP addresses as 192.168.1.189).

6. Maintenance

Firmware Updates: Go to /update and upload a new .bin file.
Status Monitoring: Check the OLED display or web interface for packet details, CPU temperature, and connection status.
Reset: The device automatically restarts every 2 hours for stability.
Debugging: Monitor the serial output (9600 baud) for diagnostics.
Backup Configuration: Back up config.txt before updating.

Tips

APRS Password: Obtain your callsign’s APRS password from the APRS community.
Antenna: Use a high-quality antenna for better LoRa range.
Debugging: Check the serial monitor for troubleshooting.
Configuration Backup: Save config.txt before making changes.