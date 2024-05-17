Here’s an overview of the main components and processes we are focused on:

### Hardware Components
* **Arduino board** with connected sensors for data acquisition.
* **TroykaMeteoSensor** for temperature and humidity measurements.
* **TroykaBarometer** for pressure measurements.
* **SoftwareSerial** for communication with the WiFi module (and GPS, but atm only IP location).
* **WiFi module** (ESP8266) for connecting to the internet and sending data to the server.

### Software Components
* **Arduino sketch** handles sensor data reading, data preparation for transmission, and communication with the WiFi module.
* **WiFi module firmware **to establish TCP connections and send HTTP requests.
* **Node.js server** running on **AWS EC2** to receive data via POST requests and send via GET requests.
* **Webhook** to communicate data to the front-end HTML.
* **MapBox API** integration for pinning locations on a map either from the IP address or GPS coordinates (GPS not currently functional).

### Processes
![SEAS - Implemented flowchart](https://github.com/ExtraDmitr/We-ether/assets/160846943/5937564d-844c-48fb-b109-cf136e1d7628)

* Initialization: Setting up sensors and establishing WiFi connection.
* Data Acquisition: Reading data from sensors at regular intervals.
* Data Transmission:
* * Crafting HTTP POST request with sensor data.
* * Sending data to the Node.js server via the WiFi module.
* Server Processing:
* * Receiving data and processing POST requests.
* * Using webhook to update the front-end.
* * MapBox API to update location data.
* Front-End Update: Displaying the data on a webpage with possible map integration.

### Decision Points
**Connection Checks**: Verifying if the WiFi connection exists before sending data.

### Dataflow diagram

![SEAS - Frame 9](https://github.com/ExtraDmitr/We-ether/assets/160846943/13a0e87e-edfb-4719-8da5-29f60d56ec6d)
