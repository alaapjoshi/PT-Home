<p align="center"><img src="docs/images/banner.png" alt="PT @Home, a wearable motion tracking prototype for at-home physical therapy"></p>

PT @Home helps people doing physical therapy at home visualize how their arm or leg bends on a live 3D avatar.

![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=flat&logo=javascript&logoColor=black) ![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=black) ![Arduino](https://img.shields.io/badge/Arduino-nRF52832-00878F?style=flat&logo=arduino&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

## Highlights

- **2 MPU6050 sensors** capture motion on either side of a joint and drive the avatar in arm or leg mode.
- **Up to 20 Hz** sampling streams motion from the Feather to the browser over Bluetooth Low Energy.
- **12,000 samples per recording buffer** can be exported as CSV with accelerometer readings, gyroscope readings, and estimated bend.
- **Live rep counting** uses separate count and reset thresholds so small movements near the count threshold are less likely to register twice.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="Screenshot of the PT @Home web app in its disconnected state, with the 3D avatar, toolbar buttons, and Live data panel showing 0.0 degrees and 0 reps" /><br /><sub>The web app before connecting: 3D avatar, toolbar, and live data panel</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Wiring diagram of two MPU6050 sensors sharing the Feather's power, ground, SDA, and SCL lines, with AD0 tied to GND on sensor A and 3V on sensor B" /><br /><sub>Wiring: two IMUs on one I²C bus, addresses 0x68 and 0x69 set by AD0</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Five-stage pipeline from two MPU6050 sensors through the Feather and Web Bluetooth to sensor fusion and the 3D avatar, with the 13-value BLE packet format below" /><br /><sub>Sensor-to-screen pipeline at 20 Hz and the BLE packet format</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Three cards: complementary filter formula, relative angle formula, and a rep counting plot with 65 degree count and 25 degree re-arm lines" /><br /><sub>The three steps that turn sensor data into an angle and a rep count</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    A[MPU6050 A<br/>0x68] -- I²C --> C[Feather nRF52832]
    B[MPU6050 B<br/>0x69] -- I²C --> C
    C -- BLE notify<br/>CSV at up to 20 Hz --> D[Browser<br/>Web Bluetooth]
    D --> E[Complementary filter<br/>per sensor]
    E --> F[Relative angle<br/>and rep counter]
    F --> G[3D avatar<br/>and CSV export]
```

The Feather sends a timestamp and six readings from each sensor in a CSV line. The browser uses a complementary filter to estimate each sensor's pitch, then compares the two pitches against a straight-position baseline. A rep counts above 65° and the counter re-arms below 25°.

## Run it

1. Wire two 3.3 V-compatible MPU6050 breakouts to an [Adafruit Feather nRF52832](https://www.adafruit.com/product/3406). Share 3V, GND, SDA, and SCL. Connect sensor A's AD0 to GND (`0x68`) and sensor B's AD0 to 3V (`0x69`).
2. Install the Adafruit nRF52 board package in the [Arduino IDE](https://www.arduino.cc/en/software) using the [Adafruit setup guide](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/arduino-bsp-setup). Open `firmware/firmware.ino`, select the Feather nRF52832 and its port, then upload. The serial monitor at 115200 baud reports whether both sensors are detected.
3. Get the [source on GitHub](https://github.com/alaapjoshi/rehab-tracker) and install [Node.js](https://nodejs.org) with npm using a version supported by Vite 6. From the repository root, run:

   ```sh
   cd web
   npm install
   npm run dev
   ```

4. Open http://127.0.0.1:5173 in Chrome or Edge with Web Bluetooth available. Click **Connect Feather** and select `Feather-Rehab`.
5. Mount the sensors with matching axes on adjacent body segments. Hold the limb straight and still, click **Calibrate straight position**, then choose **Arm** or **Leg**. Use **Start recording** and **Export CSV** to save a session.

## Stack

| Layer | Technology |
| --- | --- |
| Web | JavaScript, React 19, React Three Fiber, drei, Three.js, Vite 6 |
| Firmware | Arduino C++, Adafruit Bluefruit nRF52 |
| Hardware | Adafruit Feather nRF52832, MPU6050 |
| Connectivity | Bluetooth Low Energy, Web Bluetooth |

## Notes

- This prototype uses a single-axis bend estimate and demo rep thresholds. Both are experimental and lack clinical validation.
- Recordings stay in browser memory until exported. Reloading the page clears them.

## Author

**Alaap Joshi** · [GitHub](https://github.com/alaapjoshi) · [LinkedIn](https://linkedin.com/in/alaapjoshi)

## License

[MIT](LICENSE)
