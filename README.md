# Virtual Pet

An interactive ESP32 virtual pet that uses an ambient temperature sensor,
potentiometer, buttons, and two OLED displays. The pet reacts to room
temperature and user input, and the firmware also contains an MQTT/EMQX
integration that can be enabled after configuration.

## Hardware

ESP32 DevKit V1 (ESP32-WROOM-32)
- ATECC608A crypto co-processor
- BMP280 temperature and pressure sensor
- Two 128x64 SPI OLED displays
- Potentiometer
- Red, Yellow, Green LEDs
- Three 220 Ω resistor
- Two buttons
- USB-C to USB cable
- Wiring (as needed)

### Pin map

The pin assignments are defined in
[include/iot_pins.h](include/iot_pins.h).

| Component | ESP32 connection |
| --- | --- |
| ATECC608A SDA/SCL | GPIO 21 / GPIO 22 |
| ATECC608A address | `0x60` |
| BMP280 SDA/SCL | GPIO 21 / GPIO 22 |
| BMP280 address | `0x76` |
| OLED 1 CS | GPIO 5 |
| OLED 2 CS | GPIO 12 |
| OLED DC | GPIO 16 |
| OLED RST | GPIO 17 |
| OLED SPI bus | GPIO 18 SCK, 19 MISO, 23 MOSI |
| Potentiometer | GPIO 34 |
| Red / yellow / green LEDs | GPIO 2 / GPIO 4 / GPIO 15 |
| Confirm button | GPIO 32 |
| Cancel button | GPIO 33 |


### Wiring instructions

Power off the ESP32 while wiring. Use the 3V3 pin for the breadboard's logic
rail; do not connect 3.3 V devices to 5 V.

#### Left breadboard: LEDs, buttons, potentiometer, buzzer, and OLED

1. **Power rails:** Connect the ESP32 3V3 pin to the red (+) rail. Connect
   both ESP32 GND pins to the blue (–) rail.
2. **LEDs:** For each LED, connect its GPIO pin through a 220 Ω resistor to
   the LED's long leg (anode). Connect the short leg (flat side) to the GND
   rail. Use red on D2 (GPIO 2), yellow on D4 (GPIO 4), and green on D15
   (GPIO 15). Check the resistor value: a 220 kΩ resistor (red-red-black-
   orange-brown) looks similar, but the 220 Ω resistor has a black fourth
   band (red-red-black-black-brown). Measure it with a multimeter if unsure.
3. **Buttons:** Place each button across the breadboard's center channel.
   Connect one leg to D32 (button 1) or D33 (button 2), and the diagonally
   opposite leg to GND. No external resistor is needed; the firmware enables
   the internal pull-up.
4. **Potentiometer:** Connect the outer pins to 3V3 and GND (either order).
   Connect the middle pin (wiper) to D34.
  
   <img width="50%" height="50%" alt="ESP32 Breadboard-LEFT" src="pictures/ESP32 Breadboard-LEFT.png" />

#### Right breadboard: I²C sensor boards

1. Arrange the modules on the right breadboard in summer-kit order:
   ATECC608A, OLED1, OLED2, BMP280. The OLED is SPI; the three sensor boards
   use I²C.
2. Run two shared bus rows: SDA from D21 (GPIO 21), and SCL from D22
   (GPIO 22).
3. For each sensor board, connect VCC/3V3 to the red 3V3 rail, GND to the
   blue GND rail, SDA to the SDA row, and SCL to the SCL row. Check each
   board's labels carefully; pin order differs between boards.
4. Connect the SPI OLED's seven pins in the order printed on the board:
   GND → GND, VDD → 3V3, SCK → D18, SDA → D23, RES → TX2 (GPIO 17),
   DC → RX2 (GPIO 16), CS → D5 (GPIO 5). On this OLED, SDA is the SPI data
   (MOSI) line, not I²C SDA. Keep SCK and SDA on the SPI pins, not the shared
   I²C bus rows. If using the second OLED, share power and SPI signals, but
   connect its CS to D12 (GPIO 12).
5. Connect any optional/extra sensor signal pins according to the pin map
   above. For example, the MPU-6050 interrupt output can connect to D35
   (GPIO 35).
 <img width="50%" height="50%" alt="ESP32 Breadboard-RIGHT" src="pictures/ESP32 Breadboard-RIGHT.png" />

Run the kit's I²C check after wiring. It should find `0x60`, `0x68`, and
`0x76` (3 devices), or `0x68` and `0x76` (2 devices) if the ATECC608A is not
connected. A missing address usually means SDA/SCL are swapped or a ground
connection is loose.

## Features

- The first OLED shows room temperature and the pet's mood:
  `HAPPY`, `COLD`, `SLEEPING`, or `EXHAUSTED`.
- The second OLED shows the currently selected action:
  `PET` or `SLEEP`/`WAKE UP`.
- Turning the potentiometer changes the selected action at a 50% threshold.
- Button 1 on GPIO 32 confirms the displayed action.
- Button 2 on GPIO 33 cancels the current action.
- The pet is marked as hot when the room is at or above 86°F and cold when
  it is below 64.4°F.
- The board pin map reserves GPIO 2, GPIO 4, and GPIO 15 for red, yellow, and
  green status LEDs. The current firmware does not yet configure or drive
  these LEDs, so they do not currently indicate pet status.
- The firmware also contains TLS MQTT, serial credential provisioning,
  retained status/public-key messages, and ATECC608A signing support.

## Software requirements

- [Visual Studio Code](https://code.visualstudio.com/)
- [PlatformIO IDE for VS Code](https://platformio.org/platformio-ide)
- A USB-C data cable
- A Wi-Fi network and EMQX MQTT broker account if MQTT is enabled

PlatformIO installs the project libraries declared in
[platformio.ini](platformio.ini), including:

- Adafruit SSD1306
- Adafruit GFX
- Adafruit BMP280
- PubSubClient
- SparkFun ATECCX08a

## Build and upload

1. Open this repository in Visual Studio Code.
2. Install the PlatformIO IDE extension if it is not already installed.
3. Connect the ESP32 with the USB-C cable.
4. Use **PlatformIO: Build** to compile the firmware.
5. Use **PlatformIO: Upload** to flash the board.
6. Open **PlatformIO: Serial Monitor**. The configured baud rate is `115200`.

When the BMP280 is detected, the Serial Monitor should show:

```text
BMP280 OK at 0x76
starting pet
```

If the sensor or OLED displays are not detected, verify their I2C/SPI
connections and recheck the pins in `iot_pins.h`.

## Running the virtual pet

The active code in [src/main.cpp](src/main.cpp) samples the BMP280 every five
seconds and refreshes the OLED displays. The pet can be used as soon as the
sensor and displays initialize.

- Use the potentiometer to choose `PET` or `SLEEP`/`WAKE UP`.
- Press button 1 to confirm the displayed action.
- Press button 2 to cancel.
- The action confirmation remains visible briefly on the Pet-O-Meter OLED.

## EMQX MQTT setup

The repository contains an MQTT implementation for an EMQX Serverless broker,
including TLS certificate verification, secure credential storage, and
telemetry signing. It is not active in the current `loop()` and `setup()`
functions; the virtual-pet loop is enabled and the network-related calls are
commented out.

### Create a free EMQX Serverless broker

1. Go to [EMQX Serverless](https://www.emqx.com/en/cloud/serverless-mqtt),
   choose **Get Started**, and sign up. 
2. Create a deployment and select the free Serverless plan. Provisioning
   takes about a minute. Check EMQX for current free-tier limits; at the time
   of writing, the limits are 1 million session minutes and 1 GB of traffic
   per month. HiveMQ retired its free Serverless plan in November 2026. Existing
   HiveMQ Serverless clusters may be used until December 31, 2026.
3. Open the deployment's **Overview** page and copy its **Address**. It looks
   like `abc123de.ala.us-east-1.emqxsl.com`. MQTT over TLS uses port `8883`.
   Enter this host when prompted by the firmware, even though its prompt still
   refers to a HiveMQ cluster URL.
4. Open **Access Control → Authentication** and create a username and a long
   password. Store them in your team's password manager, not in the repository.
   If you add authorization rules, allow this user to publish and subscribe to
   `iot/#`.
5. Before trusting the broker CA, download it from the official EMQX source:
   [EMQX Serverless CA bundle](https://assets.emqx.com/data/emqxsl-ca.crt).
   EMQX Serverless uses DigiCert Global Root CA. Inspect the downloaded
   certificate's subject, issuer, and SHA-256 fingerprint with OpenSSL, and
   compare those details with EMQX's published certificate information. The
   firmware's configured root certificate is in
   [include/iot_ca_certs.h](include/iot_ca_certs.h); verify it against the
   official CA information before relying on it.

   ```bash
   curl -fsSLo emqxsl-ca.crt https://assets.emqx.com/data/emqxsl-ca.crt
   openssl x509 -in emqxsl-ca.crt -noout -subject -issuer -fingerprint -sha256
   ```

6. Optional connection test: install the free [MQTTX client](https://mqttx.app),
   connect to the broker address on port `8883` with SSL/TLS enabled and the
   new credentials, and subscribe to `iot/#`.

Do not add Wi-Fi or MQTT credentials directly to source files. The firmware
expects them to be entered through the Serial Monitor and stores them in the
ESP32 NVS flash.

### Provision credentials

After enabling the MQTT code, build and upload again. On first boot, enter
`PROVISION` at the prompt or let the firmware detect that credentials are
missing. Supply:

- Wi-Fi SSID
- Wi-Fi password
- EMQX broker hostname
- MQTT username
- MQTT password

Example of the provisioning flow:

```text
Wi-Fi SSID: TeamHotspot
Wi-Fi password (leave empty for an open network): ********
MQTT host (HiveMQ Cluster URL, e.g. abc123.s1.eu.hivemq.cloud): abc123de.ala.us-east-1.emqxsl.com
MQTT username: ...
MQTT password: ...
Saved to NVS:
```

Credentials and passwords are retained across reboots in the `iot-lab5`
NVS namespace. While the device is running, open the Serial Monitor and use:

| Command | Action |
| --- | --- |
| `HELP` | List available commands |
| `STATUS` | Show connection and signing status |
| `PUB` | Publish one telemetry reading |
| `PUBKEY` | Print the ATECC608A public key |
| `CA GOOD` | Reconnect using the configured root CA |
| `CA WRONG` | Test TLS verification failure using the wrong CA |
| `PROVISION` | Replace credentials, then reboot |
| `FORGET` | Erase credentials, then reboot |

### MQTT topics

Replace `T02` with the value of `TEAM_ID`:

| Topic | Payload |
| --- | --- |
| `iot/T02/telemetry` | Telemetry JSON with sequence number, temperature, pressure, potentiometer, RSSI, and uptime |
| `iot/T02/telemetry/sig` | Sequence number, ES256 algorithm, and r||s signature |
| `iot/T02/pubkey` | Retained P-256 public key for slot 0 |
| `iot/T02/status` | Retained `online` or Last Will `offline` status |

Telemetry is published every 10 seconds when the MQTT code is enabled.

## Node-RED dashboard

Choose either npm or Docker.

**npm (Node.js 18 or newer):**

```bash
npm install -g --unsafe-perm node-red
node-red
```

On macOS or Linux, global npm installation may require administrator
permissions.

**Docker:**

```bash
docker run -it -p 1880:1880 -v node_red_data:/data --name lab5-nodered nodered/node-red
```

Open [http://localhost:1880](http://localhost:1880). In Node-RED, go to
**Menu → Manage palette → Install**, search for
`@flowfuse/node-red-dashboard`, and install it. This is Dashboard 2.0.

### Import the flow and configure the broker

The starter dashboard flow is included at
[nodered/flows.json](nodered/flows.json). It subscribes to telemetry and
device status. The flow currently has TODO placeholders for telemetry
gauges/charts and offline alerts; complete those in the Node-RED editor if
needed.

1. Open `nodered/flows.json` in VS Code. Replace the flow's existing team ID
   (`T02`) with your team ID, if different, including MQTT topics and the
   dashboard group name. Save the file.
2. In Node-RED, choose **Menu → Import**, select the file (or paste its
   contents), and choose **Import**.
3. Double-click the telemetry MQTT-in node. Next to **Server**, click the
   pencil icon to edit the broker configuration. Set **Server** to the EMQX
   address, **Port** to `8883`, enable TLS, and enter the username and password
   under **Security**. The starter broker configuration is still named
   “HiveMQ Cloud”; that label can be left as is.
4. Apply the same broker configuration to any other MQTT-in node if it does
   not share the configuration.
5. Deploy. The MQTT-in nodes should show a green connected indicator. A red
   “disconnected” indicator means the broker settings or network connection
   need attention.
6. Open the dashboard at
   [http://localhost:1880/dashboard/virtualpet](http://localhost:1880/dashboard/virtualpet).

## Troubleshooting

- **BMP280 not found:** Verify SDA/SCL wiring and confirm the address is
  `0x76`. The BMP280 reports temperature and pressure only when detected.
- **OLED initialization failed:** Check SPI wiring, CS selection, RST,
  and shared SCK/MOSI connections. Each OLED needs a distinct CS pin.
- **Wi-Fi will not connect:** Check the stored SSID and password using
  `STATUS`, or run `FORGET` and re-provision.
- **MQTT TLS connection fails:** Verify the broker hostname, port `8883`,
  root CA, MQTT credentials, and broker permissions.
- **Button action does nothing:** Confirm each button connects from GPIO 32
  or GPIO 33 to GND. The firmware uses `INPUT_PULLUP`.
- **ATECC608A signing is unavailable:** The chip must already be configured
  and locked for slot 0. The firmware only reads and uses the key; it never
  locks or modifies the secure element.
