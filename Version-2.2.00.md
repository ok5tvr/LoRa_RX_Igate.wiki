
This release introduces dynamic LoRa parameter configuration and adds authentication for the web interface and OTA updates, enhancing both functionality and security.
Changes
1. Dynamic LoRa Parameter Configuration (Issue #1)

Feature: Added support for configuring LoRa parameters (Spreading Factor, Bandwidth, Coding Rate) via the web interface.
Implementation:

Extended nastaveni_html with dropdown menus for:

Spreading Factor: Options 6–12.
Bandwidth: Options 7800, 10400, 15600, 20800, 31250, 41700, 62500, 125000, 250000, 500000 Hz.
Coding Rate: Options 5–8.


Updated procesor to handle new placeholders (e.g., %SPREADING_FACTOR_6%, %BANDWIDTH_125000%, %CODING_RATE_5%).
Modified loadConfiguration to read new parameters from config.txt (indices 22–24).
Enhanced server.on("/nastaveni", HTTP_POST, ...) to save LoRa parameters to config.txt.
Updated setupLoRa to apply dynamic LoRa settings using LoRa.setSpreadingFactor, LoRa.setSignalBandwidth, and LoRa.setCodingRate4.


Impact: Users can now configure LoRa parameters through the web interface, improving flexibility and eliminating manual code changes.

2. Web Interface and OTA Authentication (Issue #10)

Feature: Added HTTP Basic Authentication for /nastaveni and /update endpoints to secure access to settings and OTA updates.
Implementation:

Added web_username and web_password fields to nastaveni_html for configuring credentials via the web interface.
Extended config.txt to store web_username and web_password (indices 0–1, shifting other parameters).
Updated procesor to handle %WEB_USERNAME% and %WEB_PASSWORD% placeholders.
Modified loadConfiguration to read web_username and web_password from config.txt.
Enhanced server.on("/nastaveni", HTTP_GET, ...) and server.on("/nastaveni", HTTP_POST, ...) to require authentication using request->authenticate.
Configured AsyncElegantOTA.begin with web_username and web_password for secure OTA access at /update.
Added validation in POST handler to ensure web_password is at least 4 characters long (defaults to "admin" if invalid).


Impact: Access to configuration and OTA updates is now protected by user-defined credentials, enhancing security.