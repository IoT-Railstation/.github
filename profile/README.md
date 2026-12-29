## 👋 Welcome to IoT-Railstation
IoT-Railstation is an open-source project that modernizes model railways using IoT technology. It connects trains, tracks, switches and signals through microcontrollers, MQTT and a central server.
The project is in early development. We are working toward our first release.

![CurrentVersion](https://img.shields.io/badge/Current_Version-Currently_in_Development-darkred)
![License](https://img.shields.io/badge/license-MIT-orange)

> [!TIP]
> Read through our wiki page at https://wiki.iot-railstation.de

> [!CAUTION]
> This project is still in development. Complete installation guides and tutorials will be available with the first release.

> [!CAUTION]
> This project may does not meet todays Security Standards!!! Please MAKE SURE to not Host it Publicly (why ever you wanted to do that) and ONLY use it in your Secure Network!!! We do not take any Responsibility for Security Issues!!!

### 🌐 Current Infrastructure idea:
| Status | Component | Status | Version |
|:------:|-----------|--------|---------|
| 🔴 | Web Interface | Development | `No release` |
| 🔴 | Server | Waiting | `No release` |
| 🔴 | Microcontroller Devices | Waiting | `No release` |

### Infrastructure
- **IoT-Railstation Web Interface** - A browser based interface for monitoring trains, controlling switches and signals, and creating and editing track layouts. Users can connect from a computer, tablet or smartphone.
- **IoT-Railstation Server** - Runs on a Raspberry Pi or another always on device. It manages railway logic, coordinates devices and hosts the web interface. The railway can continue operating when the user's laptop is off.
- **IoT-Railstation Microcontrollers** - Devices such as the ESP32 that communicate with the server over MQTT. They control motors, lights, switches and signals and report sensor data. They should bring connected equipment to a safe state if the server connection is lost.

### 🗺️ Our Roadmap
- [ ] Define the system architecture and MQTT message format
- [ ] Build the core server and web interface
- [ ] Connect the first microcontroller and exchange status updates and commands
- [ ] Add local fail-safe behavior on connection loss
- [ ] Display live train positions and status
- [ ] Build a track layout editor
- [ ] Add a live operating mode with track controls and details
- [ ] Aaaaaand many more things
- [ ] Publish installation guides and release IoT-Railstation v1.0.0

### 💻 Tech Stack:
- **JavaScript** - Server and web interface
- **Node.js** - Server runtime
- **HTML and CSS** - Browser interface
- **MQTT** - Communication between the server and microcontrollers
- **C++** - Microcontroller firmware
- **Raspberry Pi OS** - Operating system for the central server
