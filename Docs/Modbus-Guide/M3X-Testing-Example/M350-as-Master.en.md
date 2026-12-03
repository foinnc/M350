# Use M3X to test M350 as a Modbus RTU master

M350 runs the NC program and initiates the requests. M3X acts as a simulated slave at station `1`. The example reads holding register `98`, prompts you for a new value, writes it to the same register, and reads it back.

## 1. Connect and configure the equipment

Use an idle bench controller with the actuators isolated. Connect the M3X to the compatible M350 serial port 2 with the supplied DB9 cable. Confirm the connector and cable against the hardware wiring diagram.

On the M350 parameter screen, set the following values, save, and restart.

| Setting | Value |
|---|---|
| #279 Modbus RTU mode | `1` (Master) |
| #267 Serial port 2 baud rate | `4` (115200) |
| #296 Parity | `0` (None) |
| #297 Stop bits | `0` (one stop bit) |

The serial format is **115200 8N1**. If you want the English panel shown below, set #240 to `0` before restarting.

## 2. Start the M3X simulator

Connect to M3X Wi-Fi and open the [M3X home page](http://192.168.4.1/). Select **RTU** in the top toolbar to open the [Modbus RTU Test window](http://192.168.4.1/rtu).

![M3X home page with the RTU entry highlighted](images/master-m3x-home-rtu-entry.png)

Choose **M350 master / M3X simulator**. Set **Station** to `1`, **Baud** to `115200`, **Parity** to **None**, and **Stop bits** to `1`. Select **Start test** and keep the page open.

![M3X serial session configured for simulator mode](images/master-m3x-serial-settings.png)

Under **Simulate downstream registers**, select **Holding**, set **Address** to `98`, **Value** to `1000`, **Change after N requests** to `0`, and **Response** to **Normal**. Press **Enter** after editing the value. Verify that **Current value** shows `1000`.

## 3. Run the program and enter a new value

### Original NC program

Copy [macro_m3x98test.nc](macro_m3x98test.nc) to the M350 local disk. Keep the lowercase `macro_` prefix. It enables macro parsing for this program.

```text
#200=0
#201=0
MGETDATA[200,1,98,2,3,300]
IF #300>0 GOTO90
#1510=#200+256*#201
#1505=0 (%.0sM3X R98=%.0f/Enter new value next)
#250=-1
#2070=250 (New R98 value 0-65535)
IF #1505==0 GOTO90
IF #250<0 GOTO90
IF #250>65535 GOTO90
MDATA2BYTE[210,250,2]
MBYTE2DATA[251,210,2]
IF #251!=#250 GOTO90
MSETDATA[210,1,98,2,16,301]
#220=0
#221=0
MGETDATA[220,1,98,2,3,302]
#1510=#220+256*#221
#1511=#301
#1512=#302
#1505=0 (%.0sR98=%.0f/Write=%.0f Read=%.0f/Check M3X log)
N90
M30
```

| Line | What it does |
|---:|---|
| 1 | Clears the low byte of the first read buffer. |
| 2 | Clears the high byte of the first read buffer. |
| 3 | Sends function `03H` to station `1` to read one register at `98`. Stores the two bytes in #200 and #201, and the result code in #300. |
| 4 | Ends the program if the first read fails. |
| 5 | Combines the received low and high bytes into the original value. |
| 6 | Displays the original value and prompts for the next step. The slash starts a new line in the message. |
| 7 | Sets an invalid default so an empty entry cannot be written. |
| 8 | Opens the numeric entry box and stores confirmed input in #250. |
| 9 | Ends the program without writing if the operator cancels. |
| 10 | Rejects a negative value or the default left by an empty entry. |
| 11 | Rejects values above the unsigned 16-bit register limit. |
| 12 | Converts the input into low and high bytes in #210 and #211. |
| 13 | Recombines the two outgoing bytes so the program can validate the conversion. |
| 14 | Ends the program if the converted value differs from the input. This catches fractions that would otherwise be truncated. |
| 15 | Sends function `10H` to write the two bytes to the same register `98`. Stores the write result in #301. |
| 16 | Clears the low byte of the readback buffer. |
| 17 | Clears the high byte of the readback buffer. |
| 18 | Sends function `03H` to read register `98` again. Stores the bytes in #220 and #221, and the result code in #302. |
| 19 | Combines the readback bytes for display. Check the read code before using this value. |
| 20 | Supplies the write result code to the dialog. |
| 21 | Supplies the readback result code to the dialog. |
| 22 | Displays the readback value and both result codes, and prompts the operator to check the M3X log. |
| 23 | Defines the common exit label. |
| 24 | Ends the program. |

### Operate the M350 panel

1. Open the file page on the M350, select `macro_m3x98test.nc` from the local disk, and start the program. The first dialog shows `R98=1000`. Press **Enter**.

   ![M350 dialog showing the original value 1000](images/master-v2-read-dialog.png)

2. Enter an integer from `0` through `65535`. In this example, enter `2345` and press **Enter**. Press **Esc** in the input box to cancel without writing.

   ![M350 native numeric input showing 2345](images/master-v2-input-dialog.png)

3. Check that the final dialog shows `R98=2345`, `Write=0`, and `Read=0`. Press **Enter** to finish.

   ![M350 result dialog showing 2345 and both result codes equal to zero](images/master-v2-result-dialog.png)

## 4. Confirm the change on M3X

On the M3X test page, **Current value** for the **Holding** table at address `98` should show `2345`. The log shows the first read (`03H`), the write (`10H`), and the final readback (`03H`). Select **Save log** if you need a record, then select **Stop test**.

![M3X live register value 2345 with the RTU read, write and readback frames](images/master-m3x-readback.png)

If no valid frames appear, check wiring, station `1`, and `115200 8N1` on both devices. If M350 reports a missing jump target, select the file with the original lowercase `macro_` prefix.

## Ready-made M3X

If you prefer a ready-made M3X, it is available through the following stores.

- [FOINNC official store — M3X](https://foinnccnc.com/products/m3x-wireless-cnc-bridge-m350)
- [FOINNC store on AliExpress](https://www.aliexpress.com/store/1105844923)
