# Use M3X to test M350 as a Modbus RTU slave

M3X initiates the requests. M350 responds as slave station `1`. This read-only example uses the Z-axis work coordinate and compares it with the value on the M350 panel. No NC program is needed.

## 1. Connect and configure the equipment

Use an idle bench controller with the actuators isolated. Connect the M3X to the compatible M350 serial port 2 with the supplied DB9 cable, using the hardware wiring diagram as a reference. Stop any previous session with **Stop test**.

On M350, set **#279** to `2` (Slave), **#267** to `4` (115200), **#296** to `0` (no parity), and **#297** to `0` (one stop bit). Save and restart. Wait for **READY** and keep the **Monitor** page available for comparison.

## 2. Open the M3X RTU test window

Connect to M3X Wi-Fi. On the [M3X home page](http://192.168.4.1/), select **RTU** in the top toolbar. You can also open the [test window](http://192.168.4.1/rtu) directly.

![M3X home page with the RTU entry highlighted](images/slave-m3x-home-rtu-entry.png)

Select **M350 slave / M3X master**, **Station** `1`, **Baud** `115200`, **Parity** **None**, and **Stop bits** `1`. Select **Start test**. The **Read M350** controls become available when the session starts.

![M3X serial session configured for master mode](images/slave-serial-session.png)

If you see **Another RTU test is active**, stop the session in the original tab. If you cannot find it, close any other RTU test tabs and allow about seven seconds for the session to expire before retrying.

## 3. Read the work Z coordinate

Under **Read M350**, enter the following settings and select **Send read**.

| Field | Value |
|---|---|
| Preset | Manual |
| Name | `Work Z` |
| Function | **03 Holding** |
| Zero-based address | `7084` |
| Quantity | `2` |
| Period ms (0 once) | `0` |
| Timeout ms | `500` |
| Format | **Float32 low word first** |

The result appears below **Send read**. Two 16-bit words form one 32-bit coordinate. A browser value such as `3.5439999103546143` rounds to **3.544 mm**, matching the panel’s display precision.

![Single read of work Z from address 7084](images/slave-work-z-single-read.png)

## 4. Compare the result with the M350 panel

On the M350 **Monitor** page, find row **Z**. The English panel labels work coordinates **Abs(mm)** and machine coordinates **Mach(mm)**.

![Live M350 V2 panel with work Z and machine Z highlighted](images/slave-v2-z-monitor.png)

| Coordinate | Zero-based address | Example reading | Panel column |
|---|---:|---:|---|
| Work Z | `7084` | 3.544 mm | Abs(mm) |
| Machine Z | `7264` | 11.544 mm | Mach(mm) |

To read machine Z instead, set the name to `Machine Z`, change the address to `7264`, and leave the other read settings unchanged. Compare each read with the corresponding panel column at the same time. For other read points, see the [address table appendices](../M350-Modbus-RTU-Operation-Guide.en.md#address-overview).

## 5. Read periodically and save the log

Set **Period ms (0 once)** to `250` and select **Send read**. The value refreshes as replies arrive and the **OK** count increases. Select **Cancel cycle** to stop periodic reads. The last value remains visible.

![Work Z configured for periodic reads every 250 milliseconds](images/slave-work-z-periodic-read.png)

In the log, **TX** is the request from M3X and **RX** is the reply from M350. Use **Save log** if you need the evidence, then select **Stop test** to release the serial port.

![Actual RTU request and response log for Z coordinate reads](images/slave-work-z-log.png)

## 6. See the same reads in the M3X normal interface

After stopping the RTU test, return to **Normal control**. The dashboard shows **WORK (7080)** and **MACH (7260)** as coordinate groups. The first register pair is X, the next pair is Y, and the third is Z. This is why the individual Z addresses are `7084` and `7264`.

![M3X normal dashboard showing work and machine coordinates](images/slave-m3x-main-coordinate-example.png)

Open **CNC Parameters** from the dashboard using the clipboard icon. For system parameters, the zero-based holding register address is `6500 + 2 × parameter number`. The parameter page showed **Pr0 Motor starting speed = 45.72**. A separate RTU read of address `6500`, quantity `2`, with the same float format returned approximately `45.72`.

![M3X CNC Parameters page with Pr0 and the current value highlighted](images/slave-m3x-parameter-example.png)

## Ready-made M3X

If you prefer a ready-made M3X, it is available through the following stores.

- [FOINNC official store — M3X](https://foinnccnc.com/products/m3x-wireless-cnc-bridge-m350)
- [FOINNC store on AliExpress](https://www.aliexpress.com/store/1105844923)
