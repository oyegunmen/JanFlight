# JanFlight FC

This page showcases the bare PCB design of JanFlight flight controller.

The objective while designing this flight controller was design which is easily hackable and cost-effective. Every design decision is made while keeping in mind these factors.

![Image](../static/janflight-fc/janflight_FC_v1.0_Front_View_REV_v1.0.png)
![Image](../static/janflight-fc/janflight_FC_v1.0_Rear_View_REV_v1.0.png)

## Specifications

This is 10DOF flight controller with upto 16 MB of external QSPI flash and 520 KB of on-chip SRAM.

- **MCU**: RP2350B
- **IMU**: LSM6DSO / LSM6DSRTR / LSM6DS3TR-C (Based on stock availability)
- **Magnetometer**: MMC5603NJ
- **Barometer**: BMP580
- 12 Motor/Servo PWM Pins
- SD Card Logging
- External Battery voltage sensing
- 4 Layer PCB, 52x52 mm size with 45x45 mm mounting hole pattern of M3 size

## Schematic Diagram

This is an interactive schematic diagram of my flight controller.

<kicanvas-embed src="/content/janflight_FC_v1.0.kicad_sch" controls="full"> </kicanvas-embed>

<a href="/static/janflight-fc/janflight_FC_v1.0_Schematic_REV_v1.0.pdf" target="_blank">
    JanFlight FC v1.0
</a>

### Sources

- [Hardware design with RP2350](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf)
- [RP2350B Minimal KiCAD](https://kicanvas.org/?github=https%3A%2F%2Fgithub.com%2Farturo182%2Frp2350_minimal_kicad%2Ftree%2Fmain%2FRP-006442-DD-2-RP2350B%2520Minimal%2520Board%2520Kicad%2520archive)
- [LSM6DSO](https://www.st.com/resource/en/datasheet/lsm6dso.pdf)
- [MMC5603NJ](https://www.memsic.com/Public/Uploads/uploadfile/files/20220119/MMC5603NJDatasheetRev.B.pdf)
- [BMP580](https://www.lcsc.com/datasheet/lcsc_datasheet_2410121909_Bosch-Sensortec-BMP580_C22391138.pdf)

*Last Updated: 30th Dec 2026*