# Flying Wing

In this example we will build Flying Wing.

Make sure you've completed the [Initial Setup](content/initial-setup.md) Guide before proceeding with the steps below.

1. Get the required hardware
2. Build the Model
3. Make Connections
4. Configuration
5. Calibrate
6. Compile & Upload
7. FLY!

## 1. Get the required hardware

<table>
  <thead>
    <tr>
      <th>Part</th>
      <th>Specs</th>
      <th>Qty</th>
      <th>Price*<br>(₹)</th>
      <th>Link<br>(India)</th>
      <th>Price*<br>($)</th>
      <th>Link<br>(Global)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Flight Controller</td>
      <td>Build guide for <a href="/content/rp2350-getting-started.md">RP2350</a>/<a href="/content/esp32-getting-started.md">ESP32</a>/<a href="/content/stm32-getting-started.md">STM32</a></td>
      <td>1</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <td>Radio</td>
      <td>FlySky FS-i6 2.4G TX with FS-iA6B RX</td>
      <td>1</td>
      <td>5459</td>
      <td><a href="https://www.flyrobo.in/flysky-fs-i6-2.4g-6ch-afhds-transmitter-with-fs-ia6b-receiver-for-rc-fpv-drone?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>59.85</td>
      <td><a href="https://s.click.aliexpress.com/e/_c3IpqH2N" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>Battery with Charger</td>
      <td>3S Lipo 2200mAh</td>
      <td>1</td>
      <td>1899</td>
      <td><a href="https://www.flyrobo.in/11.1v-2200mah-lipo-battery-with-imax-b3-lipo-balance-charger?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>17.06</td>
      <td><a href="https://s.click.aliexpress.com/e/_c4FYRYaD" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td rowspan="2">Model</td>
      <td>DIY, FoamSheet Based</td>
      <td>1</td>
      <td colspan="4" style="text-align: center;"><a href="https://cad.onshape.com/documents/6b56aadf887436c048346b2d/w/d44ad2932b0b175c841d14da/e/000b222914130b29b5194399?renderMode=0&uiState=6b2de4fa230852c6dc88f288" target="_blank">View Drawing</a></td>
    </tr>
    <tr>
      <td>3D printed Motor Mount, PLA</td>
      <td>1</td>
      <td colspan="4" style="text-align: center;"><a href="https://cad.onshape.com/documents/6b56aadf887436c048346b2d/w/d44ad2932b0b175c841d14da/e/000b222914130b29b5194399?renderMode=0&uiState=6b2de4fa230852c6dc88f288" target="_blank">View Model</a></td>
    </tr>
    <tr>
      <td>Power Module</td>
      <td>XT60 Connector</td>
      <td>1</td>
      <td>570</td>
      <td><a href="https://www.flyrobo.in/apm_pixhawk_power_module_with_xt60?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>5.92</td>
      <td><a href="https://s.click.aliexpress.com/e/_c3ZEQCTb" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>UBEC</td>
      <td>5V, 5A</td>
      <td>1</td>
      <td>378</td>
      <td><a href="https://www.flyrobo.in/readytosky-5v-5a-ubec?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <td>ESC</td>
      <td>60A BLHELI_S 4IN1 3-6S ESC</td>
      <td>1</td>
      <td>4,448</td>
      <td><a href="https://www.flyrobo.in/60a-blheli_s-4in1-3-6s-brushless-esc?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>38.98</td>
      <td><a href="https://s.click.aliexpress.com/e/_c3m2vKq1" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td rowspan="6">BLDC Motors</td>
      <td>Emax ECOII-2807-1300KV</td>
      <td>1</td>
      <td>1890</td>
      <td><a href="https://quartzcomponents.com/products/emax-ecoii-2807-1300kv-brushless-high-speed-dc-motor-for-drone?sca_ref=12138096.It1xJN1aww" target="_blank">Buy</a></td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <td>T-MOTOR VELOX V2 V2207.5 1950KV</td>
      <td>1</td>
      <td>1980</td>
      <td><a href="https://quartzcomponents.com/products/t-motor-velox-v2-v2207-5-1950kv-fpv-motor?pr_prod_strat=similar&pr_rec_id=00374a338&pr_rec_pid=8704253690090&pr_ref_pid=8704253886698&pr_seq=uniform&sca_ref=12138096.It1xJN1aww" target="_blank">Buy</a></td>
      <td>-</td>
      <td>-</td>
    </tr>
    <tr>
      <td>1 x T-Motor V2207 3.0 1750KV</td>
      <td>1</td>
      <td>-</td>
      <td>-</td>
      <td>104.31</td>
      <td><a href="https://s.click.aliexpress.com/e/_c4SfJuIp" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>1 x Emax ECO II Series 2207 2400KV</td>
      <td>1</td>
      <td>-</td>
      <td>-</td>
      <td>80.29</td>
      <td><a href="https://s.click.aliexpress.com/e/_c4SfJuIp" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td rowspan="2">RS2205 2300kV (Buy 2 x CW and 2 x CCW)</td>
      <td>2</td>
      <td>729</td>
      <td><a href="https://www.flyrobo.in/2205-2300kv-brushless-motor-for-drone-cwclockwise-direction?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td  rowspan="2">32.66</td>
      <td rowspan="2"><a href="https://s.click.aliexpress.com/e/_c3SYtzRn" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>1</td>
      <td>729</td>
      <td><a href="https://www.flyrobo.in/2205-2300kv-brushless-motor-for-drone-cwclockwise-direction?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>Servo Motor</td>
      <td>MG90S Metal Gear 180 degrees</td>
      <td>2</td>
      <td>249</td>
      <td><a href="https://www.flyrobo.in/mg90s_metal_gear_micro_servo_for_rc_model?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>1.09</td>
      <td><a href="https://s.click.aliexpress.com/e/_c32NWLPx" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>Propellers</td>
      <td>5045/5146/5030 (I recommend one from Gemfan)</td>
      <td>1</td>
      <td>150</td>
      <td><a href="https://www.flyrobo.in/5045-5x4.5-3-blade-propeller-cw-plusccw-blue?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>2</td>
      <td><a href="https://s.click.aliexpress.com/e/_c4cHZ2fx" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>Battery Strap</td>
      <td>20/30 cm</td>
      <td>1</td>
      <td>63</td>
      <td><a href="https://www.flyrobo.in/readytosky-30cm-nylon-strap-belt-for-rc-lipo-battery?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>0.39</td>
      <td><a href="https://s.click.aliexpress.com/e/_c4BgY7kZ" target="_blank">Buy</a></td>
    </tr>
    <tr>
      <td>Black Silicon Wire</td>
      <td>1 Meter, 20 AWG</td>
      <td>1</td>
      <td>26</td>
      <td><a href="https://www.flyrobo.in/20awg-high-flexible-black-silicone-wire-1-meter?tracking=RlWmZUVohGHCRsAhWTrZyDfyKC3myArPWKC9tC7cAxOjEeW8PFqjN5SbOiOkNscf" target="_blank">Buy</a></td>
      <td>1.09</td>
      <td><a href="https://s.click.aliexpress.com/e/_c3EOY7Oz" target="_blank">Buy</a></td>
    </tr>
  </tbody>
</table>

**prices as of 24th Dec 2026*

## 2. Build the Model

![Image](../static/flying-wing/flying-wing-1.png)

<a href="/static/flying-wing/janflight-flying-wing.pdf" target="_blank">
    JanFlight Flying Wing
</a>

Foam based structure is cheapest and fastest way to build the model.

Single 3 mm thick depron foam sheet of size 900*900 mm is more than sufficient to build the airframe. Avoid using EPS foam sheets, as they are not suitable for building RC models.

- Download the PDF and print it on A1-size paper. Alternatively, use an online PDF-splitting tool to divide the plans into A4-sized pages. Print them and carefully join the pages together.
- Place the paper templates over the Depron sheet and secure them using pins. Cut out all the individual parts.
- Join the cut-out foam pieces using suitable foam-compatible glue.
- Apply fiber tape wherever necessary, particularly along the wings and other load-bearing sections, to improve structural strength and rigidity.

Take your time with alignment and assembly, as a straight and symmetrical airframe will make a significant difference to the aircraft's flight performance.

![Image](../static/flying-wing/flying-wing.jpg)
![Image](../static/flying-wing/flying-wing-cutting.jpg)
![Image](../static/flying-wing/flying-wing-parts.jpg)

## 3. Make Connections

Make connections as per the following diagram.

The guide uses RP2350 as an example but it works similarly for ESP32 and STM32 Boards.

![Image](../static/flying-wing/flying-wing.png)

Refer to following diagram for the orientation of the flying Wing.

![Image](../static/flying-wing/flying-wing-orientation.png)

For connecting ESC signal wires to flight controller refer to tables ([Pico](content/rp2350-hardware-setup?id=wiring) / [ESP32](content/esp32-hardware-setup?id=wiring) / [STM32](http://localhost:3000/#/content/stm32-hardware-setup?id=wiring)) of your target board. You may need to purchase appropriate connector for making connection between ESC and flight controller.

## 4. Configuration
Download [RP2350](https://github.com/oyegunmen/JanFlight/blob/main/src/RP2350/JanFlight_v1.0.0/JanFlight_v1.0.0.ino) / [ESP32](https://github.com/oyegunmen/JanFlight/blob/main/src/ESP32/JanFlight_v1.0.0/JanFlight_v1.0.0.ino) / [STM32](https://github.com/oyegunmen/JanFlight/blob/main/src/STM32/JanFlight_v1.0.0/JanFlight_v1.0.0.ino) based firmware from GitHub.

Default example code is avilable for [RP2350](https://github.com/oyegunmen/JanFlight/blob/main/examples/RP2350/flying-wing/flying-wing.ino), for other boards you may need to make appropriate changes in code.

(a) **Update the Pin Declaration (Optional):** If you are using the default wiring, no changes are needed. If you are using custom pins, refer to your board’s pinout diagram, navigate to `Section 4` of the code, and update the pin declarations accordingly.

<!-- tabs:start -->

#### **RP2040 / RP2350**

![Image](../static/rp2350-pinout.webp)
![Image](../static/rp2040-pinout.webp)

#### **ESP32 / ESP32-S3**

![Image](../static/esp32-pinout.webp)
![Image](../static/esp32-s3-pinout.webp)

#### **STM32**

![Image](../static/stm32-pinout-inner.jpg)
![Image](../static/stm32-pinout-outer.jpg)

<!-- tabs:end -->

b) **Adjust the Control Mixer (Optional):** Locate the `controlMixer()` function and modify the `+ / -` signs to reflect your custom motor placement.

## 5. Calibrate

- Keep your Flight-Controller/IMU flat on a level surface.
- In `setup()`, uncomment the `calculate_IMU_error()` function.
- Connect your board via USB Data Cable, select your COM port, and click Upload.

> To enter bootloader mode on an RP2040 or RP2350, hold the BOOTSEL button while plugging it into your computer, then release it once the drive appears. For an ESP32, just plug the cable, the board automatically handles this when you flash your code.

Open the Serial Monitor, copy the printed offset values into the error variables in `section 3` of your code, and comment out `calculate_IMU_error()`.

!> Ensure the initial IMU offset errors in Section 3 are set to zero to allow for accurate calibration.

## 6. Compile & Upload
Connect your board via USB and Upload the code with calibrated IMU offset data.

!> You may need to tune the PID parameters in `Section 3` of the code to achieve optimal flight stability. If the drone feels sluggish or unresponsive, adjust these values to suit your specific build.

## 7. FLY!
Disconnect from your computer, double-check your failsafe and throttle cut switches with propellers off, verify the orientation, mount propellers, and head out for a test flight.

*Last Updated: 30th Dec 2026*