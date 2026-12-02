# M350 Modbus RTU Operation Guide

- **Models** M350 V1 and V2
- **Supported software versions** 2026-11-05-02 and 2026-11-14-21
- **Guide version** V1.0

Both software versions use the same Modbus RTU settings, master NC instructions, and slave addresses covered in this guide. Parameter names follow 2026-11-14-21. Some English labels on 2026-11-05-02 differ. Check the connector and serial settings on the actual machine.

> **Usage notice**
>
> This guide is a reference for configuring and operating M350 Modbus RTU. Example programs and test data are for learning, research, and controlled bench testing only. Do not use them directly on production equipment.

## Quick start

1. [Choose the communication mode](#mode).
2. [Connect the serial port, configure it, and restart](#serial).
3. With M350 as master, [read holding registers](#master-first) and check that the result variable is 0.
4. With M350 as slave, [read system status from a PLC or host](#slave-first) and check that an idle controller reports 0.

Address lookup [address ranges](#address-overview) · [system parameters](#system-parameters) · [CAM teach parameters](#cam-parameters) · [public macro variables](#public-macros)

<a id="mode"></a>

## 1. Choose the communication mode

| Device issuing the requests | M350 mode | Parameter #279 |
|---|---|---|
| An M350 NC program accesses an external device | Master (Poll) | 1 |
| A PLC, HMI, or host accesses the M350 | Slave | 2 |
| Modbus is unused | Off (NO) | 0 |

Use one master per serial bus and assign a different station ID to each slave. The M350 slave station ID is **1**.

<a id="serial"></a>

## 2. Connect and configure the serial port

Stop the machine before connecting equipment. Use the wiring diagrams for both devices to identify the connector, interface, and terminals. V1 and V2 connectors must be checked against their respective hardware diagrams.

- **RS-232** uses a point-to-point connection. Check the required cable and pin assignments at both ends.
- **RS-485** allows several slaves on the same bus. Check differential polarity and configure termination according to the equipment instructions.
- Use a suitable RS-232/RS-485 converter when the interfaces differ. Use the older DB9 wiring example only with the matching hardware.

Configure both ends identically, save the M350 parameters, and restart the controller. Begin commissioning with a read-only request.

| Parameter | Setting |
|---|---|
| #279 Modbus RTU | 0 Off, 1 Master (Poll), 2 Slave |
| #267 Serial port 2 baud rate | 2400, 4800, 9600, 19200, or 115200 |
| #296 Serial port 2 parity | 0 None, 1 Odd, 2 Even |
| #297 Serial port 2 stop bits | 0 for one stop bit, 1 for two stop bits |
| Data bits | 8 |

## 3. M350 as master

Set #279 to 1. Obtain the slave ID, function code, zero-based address, and data format from the external device's register map. The NC program issues each request when it runs the corresponding instruction. A PC slave simulator can be used to supply the example values below.

<a id="master-first"></a>

### First read-only request: 03H Read holding registers

Set slave 1 holding registers at zero-based addresses 107–109 to 1000, 2000, and 3000.

```text
MGETDATA[200,1,107,6,3,300]
M30
```

When `#300=0`, `#200–#205` contain 232, 3, 208, 7, 184, and 11. Three registers require six bytes. Each register is stored low byte first in the NC variables.

<a id="master-examples"></a>

### Other master NC examples

Run each program separately. Use confirmed test points for write examples and verify the result variable before using the data or continuing.

#### 01H Read coils

Preset 19 coils at zero-based address 19 with packed bytes `01 03 04`. Reserve `#200–#218`.

```text
MGETDATA[200,1,19,19,1,300]
M30
```

When `#300=0`, the three valid bytes in `#200–#202` are 1, 3, and 4. Use only the low three bits of the final byte.

#### 02H Read discrete inputs

Preset 20 inputs at address 196 with packed bytes `03 05 09`. Reserve `#200–#219`.

```text
MGETDATA[200,1,196,20,2,300]
M30
```

When `#300=0`, the three valid bytes in `#200–#202` are 3, 5, and 9. Use only the low four bits of the final byte.

#### 04H Read input registers

Set input register 8 to 300.

```text
MGETDATA[200,1,8,2,4,300]
M30
```

When `#300=0`, `#200=44` and `#201=1`. The value is `44 + 256 × 1 = 300`.

#### 0FH Write multiple coils

Use writable test coils 6–17. The first two variables contain the packed data. The remaining reserved variables are zero.

```text
#200 = 3
#201 = 4
#202 = 0
#203 = 0
#204 = 0
#205 = 0
#206 = 0
#207 = 0
#208 = 0
#209 = 0
#210 = 0
#211 = 0
MSETDATA[200,1,6,12,15,300]
M30
```

After `#300=0`, issue `MGETDATA[220,1,6,12,1,301]`. If `#301=0`, `#220` and `#221` should be 3 and 4. This writes all 12 coils. Addresses 6, 7, and 16 are set to 1, and the others to 0.

#### 10H Write multiple holding registers

Use writable test holding registers 5 and 6.

```text
#200 = 7
#201 = 8
#202 = 9
#203 = 10
MSETDATA[200,1,5,4,16,300]
M30
```

After `#300=0`, issue `MGETDATA[220,1,5,4,3,301]`. If `#301=0`, `#220–#223` should be 7, 8, 9, and 10. The register values are `0807` and `0A09` in hexadecimal.

#### B2D Convert bytes to a value

```text
#200 = 195
#201 = 245
#202 = 72
#203 = 65
MBYTE2DATA[50,200,0]
M30
```

Four low-to-high bytes produce a float32 of approximately 12.56 in `#50`. For received data, convert only after the read succeeds.

#### D2B Convert a value to bytes

```text
#50 = 12.56
MDATA2BYTE[200,50,0]
M30
```

`#200–#203` should contain 195, 245, 72, and 65. Confirm the target device's register order before sending a 32-bit value.

### Macro function reference

Enter a variable number without the hash sign to identify a storage location. For example, enter `200` to select `#200`. Entering `#200` supplies the value stored in that variable. Keep data, conversion outputs, and result variables separate and within `#50–#499`.

```text
MGETDATA[ReceiveStart,SlaveID,StartAddress,Length,Function,Result]
MSETDATA[SendStart,SlaveID,StartAddress,Length,Function,Result]
MBYTE2DATA[DestinationValue,SourceBytes,Type]
MDATA2BYTE[DestinationBytes,SourceValue,Type]
```

| Argument | Meaning |
|---|---|
| ReceiveStart / SendStart | First variable in the receive or transmit buffer. Each data variable holds one byte, from 0 to 255. |
| SlaveID | Station ID of the external slave. |
| StartAddress | Zero-based address on the wire. A PLC label of 40001 typically means holding register address 0. |
| Length | Register operations take an even byte count from 2 to 50. Bit operations take 1 to 50 points. Reserve as many consecutive variables as the length parameter. Only the packed bytes are meaningful for bit data. |
| Function | Read values in decimal are 1 for coils, 2 for discrete inputs, 3 for holding registers, and 4 for input registers. Write values are 15 for multiple coils and 16 for multiple holding registers. |
| Result | Number of the variable receiving the communication result. 0 means success. A failed read may leave previous values in the buffer. |

In packed bit data, the lowest bit of the first byte is the first point. Each 16-bit register uses two NC variables, low byte first.

| Type | Conversion format | Bytes |
|---|---|---|
| 0 | 32-bit floating point | 4 |
| 1 | Signed 16-bit integer | 2 |
| 2 | Unsigned 16-bit integer | 2 |
| 3 | Signed 32-bit integer | 4 |
| 4 | Unsigned 32-bit integer | 4 |

The conversion functions operate on M350 variables and have no communication-result argument. For example, `MBYTE2DATA[50,200,2]` converts bytes 232 and 3 in `#200` and `#201` to 1000 in `#50`. `MDATA2BYTE[200,50,2]` performs the reverse operation.

For reads, run MGETDATA, check its result, then convert. For writes, convert first, run MSETDATA, check its result, and read back the value where appropriate.

### Communication results

| Hex | Decimal | Meaning or check |
|---|---|---|
| 00 | 0 | Success |
| 01 | 1 | Function or reply does not match the request |
| 02 | 2 | Invalid address |
| 03 | 3 | Invalid data or unexpected response length |
| 04 | 4 | Operation failed |
| 05 / 06 | 5 / 6 | Acknowledged or device busy |
| 08 | 8 | Data integrity error |
| 0A / 0B | 10 / 11 | Gateway path or target response error |
| E0 | 224 | Frame error |
| E1 | 225 | Operation undefined, check the mode and settings |
| FF | 255 | Timeout, check slave power, wiring, station ID, and serial settings |

Use the result variable to decide whether the next operation can proceed. For detailed slave exceptions, inspect the reply with a serial diagnostic tool or the slave's diagnostics.

## 4. M350 as slave

<a id="slave-first"></a>

### First read-only request: Read system status

Set `#279=2`, save, and restart. Keep the controller idle while performing the first check.

| PLC or host field | Value |
|---|---|
| Slave ID | 1 |
| Function | 03 Read Holding Registers |
| Start address | 10002 zero-based, or 50003 in 40001 notation |
| Quantity | 2 registers |
| Decode as | IEEE 754 float32, low 16-bit word first (CDAB) |
| Expected result | 0 when idle |

### Common monitoring addresses

Treat these points as read-only. Read two registers per value. Each register is transmitted high byte first, with the low 16-bit word of the float preceding the high word. The value 1.0 is represented by registers `0000`, `3F80`.

| Zero-based start | 40001 notation | Value |
|---|---|---|
| 6902 / 6904 / 6906 | 46903 / 46905 / 46907 | Total, current, and planned part counts |
| 7080 / 7082 / 7084 / 7086 / 7088 | 47081 / 47083 / 47085 / 47087 / 47089 | Work coordinates for X, Y, Z, fourth and fifth axes |
| 7260 / 7262 / 7264 / 7266 / 7268 | 47261 / 47263 / 47265 / 47267 / 47269 | Machine coordinates for the same axes |
| 8100 | 48101 | Current tool number |
| 10000 | 50001 | Actual feed, integer portion |
| 10002 | 50003 | System status, 0 idle, 1 running, 2 abort or reset related |
| 16062 | 56063 | Current G-code line number |
| 16072 | 56073 | File byte offset of the current G-code line |

### Read or write assigned variables

Read with function 03. For project-authorized writes, use function 16 (10H) to write both registers of each float, starting on an even address. Read back the value after writing. Keep each request in one address area and avoid reserved points. For parameter persistence and activation, follow the relevant M350 configuration procedure.

| PLC or host task | Function | Zero-based start | Quantity | Result |
|---|---|---|---|---|
| Read feed and status together | 03 | 10000 | 4 | Two floats, feed first |
| Read XYZ work coordinates | 03 | 7080 | 6 | Three floats in X, Y, Z order |
| Verify a project-assigned public macro variable | 10H then 03 | Assigned even address in 15000–16998 | 2 | For a test value of 1.0, write and read back `0000`, `3F80` |

M350 slave mode does not expose physical I/O through a usable coil map. For live I/O, use the configured hardware interface.

### External control addresses

Use slave 1 and function 16 (10H). Send each operation by itself from the specified start address.

| Zero-based start | 40001 notation | Operation | Format |
|---|---|---|---|
| 3000 | 43001 | Submit and run an MDI program | ASCII text packed into 16-bit registers |
| 6908 | 46909 | Send a panel key event | One float32 in two registers |

#### 3000 Submit an MDI program

1. Read system status at 10002. Submit the MDI program only when the controller is idle and the operation is authorized. A busy controller rejects the request.
2. Send the complete ASCII program in one write. Separate lines with a newline. Pack the first character in the low byte and the second in the high byte of each register. End the text with a NUL byte and pad to a whole register if needed. The maximum is 123 registers, including padding. A new submission replaces the preceding MDI text.
3. Check on the M350 that the program ran and completed without an alarm. A normal Modbus response alone does not confirm execution.

For an idle bench test, the text `M30` plus NUL is `4D 33 30 00` in ASCII. Write registers `334D` and `0030` at address 3000.

#### 6908 Send a panel key event

Confirm the active page and the intended key action. Calculate `press count × 65536 + key code`, using 1 for a single press and 0 for release. Write it as a float32, low word first, and use a separate write for release. Check the result on the panel.

For an idle bench test of ESC (key code 27), write 65563 for press as `0D80`, `4780`. Write 27 for release as `0000`, `41D8`. Register values are hexadecimal.

## 5. Troubleshooting

| Symptom | Check |
|---|---|
| No reply | Confirm master and slave modes, station ID, wiring, serial format, and restart after saving. |
| Invalid address or the next value appears | Check zero-based versus 40001 notation, quantity, and address-area boundaries. |
| Value is unreadable | For the M350 slave, decode float32 with the low word first. For an external slave, use its specified format. |
| Write appears to have no effect | Check that writing is allowed, use function 16 for a complete float value, and read the same address back. |
| Coils do not show live M350 inputs | Use the configured physical I/O interface for live signals. |

<a id="address-overview"></a>

## Appendix A. Slave address ranges

For numeric values, start on an even address and read two registers per value. The MDI text format is described under External control addresses.

| Zero-based range | 40001 notation | Resource |
|---|---|---|
| 3000 start | 43001 start | MDI submission |
| 6500–8499 | 46501–48500 | System parameters Pr0–Pr999 |
| 6908–6909 | 46909–46910 | Panel key event, use a separate request starting at 6908 |
| 8500–9499 | 48501–49500 | CAM teach parameters Pr1000–Pr1499 |
| 10000–10003 | 50001–50004 | Actual feed and system status |
| 10004–10999 | 50005–51000 | Reserved, do not use for data exchange |
| 15000–16999 | 55001–57000 | Public macro variables #1500–#2499 |

Add 40001 to a zero-based holding register address to obtain its traditional number. The start address of a system or CAM parameter is `6500 + 2 × parameter index`. For a public macro variable, subtract 1500 from its NC macro number to get the index, then calculate `15000 + 2 × index`.

<a id="system-parameters"></a>

## Appendix B. System and CAM parameter address index

The first table covers Pr0–Pr999. NC macro numbers identify these parameters in an NC program. Confirm model-dependent entries on the machine. Treat unconfirmed entries as reserved and exclude them from batch requests. Use the control panel to configure file selections, machine settings, and communications. Treat coordinates and counts as monitoring data.

| Parameter | NC macro | Name, purpose, or unit | Zero-based start | 40001 notation |
|---|---|---|---|---|
| Pr0 | #500 | Motor starting speed [mm/min] | 6500 | 46501 |
| Pr1 | #501 | X-axis pulses per mm [pulse/mm] | 6502 | 46503 |
| Pr2 | #502 | Y-axis pulses per mm [pulse/mm] | 6504 | 46505 |
| Pr3 | #503 | Z-axis pulses per mm [pulse/mm] | 6506 | 46507 |
| Pr4 | #504 | A-axis pulse equivalent | 6508 | 46509 |
| Pr5 | #505 | B-axis pulse equivalent | 6510 | 46511 |
| Pr6 | #506 | 4th-axis pulses per unit | 6512 | 46513 |
| Pr7 | #507 | 4th-axis unit | 6514 | 46515 |
| Pr8 | #508 | 5th-axis pulses per unit | 6516 | 46517 |
| Pr9 | #509 | 5th-axis unit | 6518 | 46519 |
| Pr10 | #510 | A/B-axis absolute encoder setting (model dependent) | 6520 | 46521 |
| Pr11 | #511 | Delay between direction and pulse [ns] | 6522 | 46523 |
| Pr12 | #512 | X-axis direction port electric level | 6524 | 46525 |
| Pr13 | #513 | Y-axis direction port electric level | 6526 | 46527 |
| Pr14 | #514 | Z-axis direction port electric level | 6528 | 46529 |
| Pr15 | #515 | 4th-axis direction port electric level | 6530 | 46531 |
| Pr16 | #516 | 5th-axis direction port electric level | 6532 | 46533 |
| Pr17 | #517 | X-axis pulse port electric level | 6534 | 46535 |
| Pr18 | #518 | Y-axis pulse port electric level | 6536 | 46537 |
| Pr19 | #519 | Z-axis pulse port electric level | 6538 | 46539 |
| Pr20 | #520 | 4th-axis pulse port electric level | 6540 | 46541 |
| Pr21 | #521 | 5th-axis pulse port electric level | 6542 | 46543 |
| Pr22 | #522 | Enable axis mapping function | 6544 | 46545 |
| Pr23 | #523 | Primary axis selection | 6546 | 46547 |
| Pr24 | #524 | Mapping axis selection | 6548 | 46549 |
| Pr25 | #525 | Reserved. Do not read or write without confirmation. | 6550 | 46551 |
| Pr26 | #526 | Reserved. Do not read or write without confirmation. | 6552 | 46553 |
| Pr27 | #527 | Reserved. Do not read or write without confirmation. | 6554 | 46555 |
| Pr28 | #528 | Reserved. Do not read or write without confirmation. | 6556 | 46557 |
| Pr29 | #529 | Reserved. Do not read or write without confirmation. | 6558 | 46559 |
| Pr30 | #530 | Machine type | 6560 | 46561 |
| Pr31 | #531 | RTCP Resolution [unit] | 6562 | 46563 |
| Pr32 | #532 | Pulse width | 6564 | 46565 |
| Pr33 | #533 | Reserved. Do not read or write without confirmation. | 6566 | 46567 |
| Pr34 | #534 | Reserved. Do not read or write without confirmation. | 6568 | 46569 |
| Pr35 | #535 | X-axis max. speed in manual mode [mm/min] | 6570 | 46571 |
| Pr36 | #536 | Y-axis max. speed in manual mode [mm/min] | 6572 | 46573 |
| Pr37 | #537 | Z-axis max. speed in manual mode [mm/min] | 6574 | 46575 |
| Pr38 | #538 | 4th-axis max. speed in manual mode [deg/min] | 6576 | 46577 |
| Pr39 | #539 | 5th-axis max. speed in manual mode [deg/min] | 6578 | 46579 |
| Pr40 | #540 | X-axis manual control HIGH speed [mm/min] | 6580 | 46581 |
| Pr41 | #541 | Y-axis manual control HIGH speed [mm/min] | 6582 | 46583 |
| Pr42 | #542 | Z-axis manual control HIGH speed [mm/min] | 6584 | 46585 |
| Pr43 | #543 | 4th-axis manual control HIGH speed [deg/min] | 6586 | 46587 |
| Pr44 | #544 | 5th-axis manual control HIGH speed [deg/min] | 6588 | 46589 |
| Pr45 | #545 | X-axis manual control LOW speed [mm/min] | 6590 | 46591 |
| Pr46 | #546 | Y-axis manual control LOW speed [mm/min] | 6592 | 46593 |
| Pr47 | #547 | Z-axis manual control LOW speed [mm/min] | 6594 | 46595 |
| Pr48 | #548 | 4th-axis manual control LOW speed [deg/min] | 6596 | 46597 |
| Pr49 | #549 | 5th-axis manual control LOW speed [deg/min] | 6598 | 46599 |
| Pr50 | #550 | X-axis start acceleration in manual mode [mm/s2] | 6600 | 46601 |
| Pr51 | #551 | Y-axis start acceleration in manual mode [mm/s2] | 6602 | 46603 |
| Pr52 | #552 | Z-axis start acceleration in manual mode [mm/s2] | 6604 | 46605 |
| Pr53 | #553 | 4th-axis start acceleration in manual mode [deg/s2] | 6606 | 46607 |
| Pr54 | #554 | 5th-axis start acceleration in manual mode [deg/s2] | 6608 | 46609 |
| Pr55 | #555 | X-axis stop acceleration in manual mode [mm/s2] | 6610 | 46611 |
| Pr56 | #556 | Y-axis stop acceleration in manual mode [mm/s2] | 6612 | 46613 |
| Pr57 | #557 | Z-axis stop acceleration in manual mode [mm/s2] | 6614 | 46615 |
| Pr58 | #558 | 4th-axis stop acceleration in manual mode [deg/s2] | 6616 | 46617 |
| Pr59 | #559 | 5th-axis stop acceleration in manual mode [deg/s2] | 6618 | 46619 |
| Pr60 | #560 | Speed selection | 6620 | 46621 |
| Pr61 | #561 | Default operating speed [mm/min] | 6622 | 46623 |
| Pr62 | #562 | G01 ACC [mm/s2] | 6624 | 46625 |
| Pr63 | #563 | G00 speed [mm/min] | 6626 | 46627 |
| Pr64 | #564 | Maximum speed [mm/min] | 6628 | 46629 |
| Pr65 | #565 | Z-axis lifting protection speed [mm/min] | 6630 | 46631 |
| Pr66 | #566 | Z-axis dropping protection speed [mm/min] | 6632 | 46633 |
| Pr67 | #567 | X-axis protection speed [mm/min] | 6634 | 46635 |
| Pr68 | #568 | Y-axis protection speed [mm/min] | 6636 | 46637 |
| Pr69 | #569 | Z-axis safe height [mm] | 6638 | 46639 |
| Pr70 | #570 | Z lift distance. when paused [mm] | 6640 | 46641 |
| Pr71 | #571 | G0 segment motion planning | 6642 | 46643 |
| Pr72 | #572 | G0 command motion characteristics | 6644 | 46645 |
| Pr73 | #573 | Arc-interpolation algorithm | 6646 | 46647 |
| Pr74 | #574 | Soft-arc algorithm linear error [mm] | 6648 | 46649 |
| Pr75 | #575 | Circular centrifugal acceleration [mm/s2] | 6650 | 46651 |
| Pr76 | #576 | Macro scan switch | 6652 | 46653 |
| Pr77 | #577 | Macro program file main program No. | 6654 | 46655 |
| Pr78 | #578 | Current coordinate | 6656 | 46657 |
| Pr79 | #579 | Spindle interface type | 6658 | 46659 |
| Pr80 | #580 | Spindle mapping axis | 6660 | 46661 |
| Pr81 | #581 | Spindle start delay [S] | 6662 | 46663 |
| Pr82 | #582 | Maximum spindle speed [rpm] | 6664 | 46665 |
| Pr83 | #583 | Ignore the S command | 6666 | 46667 |
| Pr84 | #584 | Stop spindle when program is paused? | 6668 | 46669 |
| Pr85 | #585 | Default spindle speed [rpm] | 6670 | 46671 |
| Pr86 | #586 | Spindle PWM electric level | 6672 | 46673 |
| Pr87 | #587 | PWM rising rate from 0V to 10V | 6674 | 46675 |
| Pr88 | #588 | Multi-speed section counts | 6676 | 46677 |
| Pr89 | #589 | Spindle stop delay [S] | 6678 | 46679 |
| Pr90 | #590 | Action selection before starting | 6680 | 46681 |
| Pr91 | #591 | Z-axis movement mode during pause | 6682 | 46683 |
| Pr92 | #592 | Duration of M8/M9 commands [S] | 6684 | 46685 |
| Pr93 | #593 | Pause and Resume Mode | 6686 | 46687 |
| Pr94 | #594 | Duration of M10/M11 commands [S] | 6688 | 46689 |
| Pr95 | #595 | IO input filter time width [ms] | 6690 | 46691 |
| Pr96 | #596 | Reset IO Configuration bit01-16 | 6692 | 46693 |
| Pr97 | #597 | Reset IO Configuration bit17-21 | 6694 | 46695 |
| Pr98 | #598 | Alarm output status configuration bit 01-16 | 6696 | 46697 |
| Pr99 | #599 | Alarm output status configuration bit 17-21 | 6698 | 46699 |
| Pr100 | #600 | Home mode | 6700 | 46701 |
| Pr101 | #601 | Servo absolute laps at the X-axis Home [r] | 6702 | 46703 |
| Pr102 | #602 | Servo absolute laps at the Y-axis Home [r] | 6704 | 46705 |
| Pr103 | #603 | Servo absolute laps at the Z-axis Home [r] | 6706 | 46707 |
| Pr104 | #604 | Servo absolute laps at the 4th-axis Home [r] | 6708 | 46709 |
| Pr105 | #605 | Servo absolute laps at the 5th-axis Home [r] | 6710 | 46711 |
| Pr106 | #606 | Homing cycle count | 6712 | 46713 |
| Pr107 | #607 | X-axis homing speed [mm/min] | 6714 | 46715 |
| Pr108 | #608 | Y-axis homing speed [mm/min] | 6716 | 46717 |
| Pr109 | #609 | Z-axis homing speed [mm/min] | 6718 | 46719 |
| Pr110 | #610 | 4th-axis homing speed [deg/min] | 6720 | 46721 |
| Pr111 | #611 | 5th-axis homing speed [deg/min] | 6722 | 46723 |
| Pr112 | #612 | X-axis homing direction | 6724 | 46725 |
| Pr113 | #613 | Y-axis homing direction | 6726 | 46727 |
| Pr114 | #614 | Z-axis homing direction | 6728 | 46729 |
| Pr115 | #615 | 4th-axis homing direction | 6730 | 46731 |
| Pr116 | #616 | 5th-axis homing direction | 6732 | 46733 |
| Pr117 | #617 | Maximum error of home  switch [mm] | 6734 | 46735 |
| Pr118 | #618 | Second precision positioning speed [mm/min] | 6736 | 46737 |
| Pr119 | #619 | Reserved. Do not read or write without confirmation. | 6738 | 46739 |
| Pr120 | #620 | Reserved. Do not read or write without confirmation. | 6740 | 46741 |
| Pr121 | #621 | Reserved. Do not read or write without confirmation. | 6742 | 46743 |
| Pr122 | #622 | Mach position after X go home [mm] | 6744 | 46745 |
| Pr123 | #623 | Mach position after Y go home [mm] | 6746 | 46747 |
| Pr124 | #624 | Mach position after Z go home [mm] | 6748 | 46749 |
| Pr125 | #625 | Mach position after 4th go home [deg] | 6750 | 46751 |
| Pr126 | #626 | Mach position after 5th go home [deg] | 6752 | 46753 |
| Pr127 | #627 | Home after booting | 6754 | 46755 |
| Pr128 | #628 | Is the Floating tool set valid? | 6756 | 46757 |
| Pr129 | #629 | Floating tool set thickness [mm] | 6758 | 46759 |
| Pr130 | #630 | Is the fixed tool set valid? | 6760 | 46761 |
| Pr131 | #631 | Probing cycle count | 6762 | 46763 |
| Pr132 | #632 | Initial speed of Probing [mm/min] | 6764 | 46765 |
| Pr133 | #633 | Probe Tool block thickness [mm] | 6766 | 46767 |
| Pr134 | #634 | Tool setting start position | 6768 | 46769 |
| Pr135 | #635 | Fixed probe X mach pos [mm] | 6770 | 46771 |
| Pr136 | #636 | Fixed probe Y mach pos [mm] | 6772 | 46773 |
| Pr137 | #637 | Fixed probe Z mach pos [mm] | 6774 | 46775 |
| Pr138 | #638 | Fixed probe 4th mach pos [deg] | 6776 | 46777 |
| Pr139 | #639 | Fixed probe 5th mach pos [deg] | 6778 | 46779 |
| Pr140 | #640 | Retraction distance after the end of probe [mm] | 6780 | 46781 |
| Pr141 | #641 | Z safety height before tool setting(mach) [mm] | 6782 | 46783 |
| Pr142 | #642 | Reserved. Do not read or write without confirmation. | 6784 | 46785 |
| Pr143 | #643 | Reserved. Do not read or write without confirmation. | 6786 | 46787 |
| Pr144 | #644 | Reserved. Do not read or write without confirmation. | 6788 | 46789 |
| Pr145 | #645 | Reserved. Do not read or write without confirmation. | 6790 | 46791 |
| Pr146 | #646 | Reserved. Do not read or write without confirmation. | 6792 | 46793 |
| Pr147 | #647 | Reserved. Do not read or write without confirmation. | 6794 | 46795 |
| Pr148 | #648 | Reserved. Do not read or write without confirmation. | 6796 | 46797 |
| Pr149 | #649 | Files soring method | 6798 | 46799 |
| Pr150 | #650 | Stop mode when X-axis hard limit trigger | 6800 | 46801 |
| Pr151 | #651 | Stop mode when Y-axis hard limit trigger | 6802 | 46803 |
| Pr152 | #652 | Stop mode when Z-axis hard limit trigger | 6804 | 46805 |
| Pr153 | #653 | Stop mode when 4th-axis hard limit trigger | 6806 | 46807 |
| Pr154 | #654 | Stop mode when 5th-axis hard limit trigger | 6808 | 46809 |
| Pr155 | #655 | Enable software limits | 6810 | 46811 |
| Pr156 | #656 | Stop mode when X-axis software limit trigger | 6812 | 46813 |
| Pr157 | #657 | Stop mode when Y-axis software limit trigger | 6814 | 46815 |
| Pr158 | #658 | Stop mode when Z-axis software limit trigger | 6816 | 46817 |
| Pr159 | #659 | Stop mode when 4th-axis software limit trigger | 6818 | 46819 |
| Pr160 | #660 | Stop mode when 5th-axis software limit trigger | 6820 | 46821 |
| Pr161 | #661 | Negative X-axis software limit [mm] | 6822 | 46823 |
| Pr162 | #662 | Negative Y-axis software limit [mm] | 6824 | 46825 |
| Pr163 | #663 | Negative Z-axis software limit [mm] | 6826 | 46827 |
| Pr164 | #664 | Negative 4th-axis software limit [deg] | 6828 | 46829 |
| Pr165 | #665 | Negative 5th-axis software limit [deg] | 6830 | 46831 |
| Pr166 | #666 | Positive X-axis soft limit [mm] | 6832 | 46833 |
| Pr167 | #667 | Positive Y-axis soft limit [mm] | 6834 | 46835 |
| Pr168 | #668 | Positive Z-axis soft limit [mm] | 6836 | 46837 |
| Pr169 | #669 | Positive 4th-axis soft limit [deg] | 6838 | 46839 |
| Pr170 | #670 | Positive 5th-axis soft limit [deg] | 6840 | 46841 |
| Pr171 | #671 | Enable MPG control | 6842 | 46843 |
| Pr172 | #672 | MPG precision | 6844 | 46845 |
| Pr173 | #673 | Enable ESTOP signal on MPG | 6846 | 46847 |
| Pr174 | #674 | Electric level of ESTOP on MPG | 6848 | 46849 |
| Pr175 | #675 | MPG Dir | 6850 | 46851 |
| Pr176 | #676 | Handwheel X1 speed [mm/min] | 6852 | 46853 |
| Pr177 | #677 | Handwheel X10 speed [mm/min] | 6854 | 46855 |
| Pr178 | #678 | Handwheel X100 speed [mm/min] | 6856 | 46857 |
| Pr179 | #679 | Handwheel stop adjustment increment value | 6858 | 46859 |
| Pr180 | #680 | Handwheel change adjustment increment value | 6860 | 46861 |
| Pr181 | #681 | X-axis hand wheel manual Acc [mm/s2] | 6862 | 46863 |
| Pr182 | #682 | Y-axis hand wheel manual Acc [mm/s2] | 6864 | 46865 |
| Pr183 | #683 | Z-axis hand wheel manual Acc [mm/s2] | 6866 | 46867 |
| Pr184 | #684 | 4th-axis hand wheel manual Acc [deg/s2] | 6868 | 46869 |
| Pr185 | #685 | 5th-axis hand wheel manual Acc [deg/s2] | 6870 | 46871 |
| Pr186 | #686 | Reserved. Do not read or write without confirmation. | 6872 | 46873 |
| Pr187 | #687 | Reserved. Do not read or write without confirmation. | 6874 | 46875 |
| Pr188 | #688 | Reserved. Do not read or write without confirmation. | 6876 | 46877 |
| Pr189 | #689 | Reserved. Do not read or write without confirmation. | 6878 | 46879 |
| Pr190 | #690 | Enable X-axis backlash | 6880 | 46881 |
| Pr191 | #691 | Enable Y-axis backlash | 6882 | 46883 |
| Pr192 | #692 | Enable Z-axis backlash | 6884 | 46885 |
| Pr193 | #693 | Enable 4th-axis backlash | 6886 | 46887 |
| Pr194 | #694 | Enable 5th-axis backlash | 6888 | 46889 |
| Pr195 | #695 | X-axis backlash distance [mm] | 6890 | 46891 |
| Pr196 | #696 | Y-axis backlash distance [mm] | 6892 | 46893 |
| Pr197 | #697 | Z-axis backlash distance [mm] | 6894 | 46895 |
| Pr198 | #698 | 4th-axis backlash distance [deg] | 6896 | 46897 |
| Pr199 | #699 | 5th-axis backlash distance [deg] | 6898 | 46899 |
| Pr200 | #700 | Backlash speed [mm/min] | 6900 | 46901 |
| Pr201 | #701 | Total part count (monitor) | 6902 | 46903 |
| Pr202 | #702 | Current part count (monitor) | 6904 | 46905 |
| Pr203 | #703 | Planned part count | 6906 | 46907 |
| Pr204 | #704 | External panel key event (see External control addresses) | 6908 | 46909 |
| Pr205 | #705 | Reserved. Do not read or write without confirmation. | 6910 | 46911 |
| Pr206 | #706 | Reserved. Do not read or write without confirmation. | 6912 | 46913 |
| Pr207 | #707 | Reserved. Do not read or write without confirmation. | 6914 | 46915 |
| Pr208 | #708 | Reserved. Do not read or write without confirmation. | 6916 | 46917 |
| Pr209 | #709 | Reserved. Do not read or write without confirmation. | 6918 | 46919 |
| Pr210 | #710 | K1 key Function [OUT] | 6920 | 46921 |
| Pr211 | #711 | K2 key Function [OUT] | 6922 | 46923 |
| Pr212 | #712 | K3 key Function [OUT] | 6924 | 46925 |
| Pr213 | #713 | K4 key Function [OUT] | 6926 | 46927 |
| Pr214 | #714 | K5 key Function [OUT] | 6928 | 46929 |
| Pr215 | #715 | K6 key Function [OUT] | 6930 | 46931 |
| Pr216 | #716 | K7 key Function [OUT] | 6932 | 46933 |
| Pr217 | #717 | K8 key Function [OUT] | 6934 | 46935 |
| Pr218 | #718 | K9 key Function [OUT] | 6936 | 46937 |
| Pr219 | #719 | K10 key Function [OUT] | 6938 | 46939 |
| Pr220 | #720 | Go to home before processing? | 6940 | 46941 |
| Pr221 | #721 | Ref speed of arc with radius 5mm [mm/min] | 6942 | 46943 |
| Pr222 | #722 | 4th-axis protection speed [mm/min] | 6944 | 46945 |
| Pr223 | #723 | 5th-axis protection speed [mm/min] | 6946 | 46947 |
| Pr224 | #724 | G73/G83 drilling retraction [mm] | 6948 | 46949 |
| Pr225 | #725 | Feed rate change range [ms] | 6950 | 46951 |
| Pr226 | #726 | Magnification decrease in pause [ms] | 6952 | 46953 |
| Pr227 | #727 | Processing magnification change interval [us] | 6954 | 46955 |
| Pr228 | #728 | Magnification change when resetting alarm [ms] | 6956 | 46957 |
| Pr229 | #729 | Reset alarm rate change interval [us] | 6958 | 46959 |
| Pr230 | #730 | Execute action after Finished | 6960 | 46961 |
| Pr231 | #731 | K11 key Function [OUT] | 6962 | 46963 |
| Pr232 | #732 | K12 key Function [OUT] | 6964 | 46965 |
| Pr233 | #733 | K13 key Function [OUT] | 6966 | 46967 |
| Pr234 | #734 | K14 key Function [OUT] | 6968 | 46969 |
| Pr235 | #735 | X-axis Mach zero offset [mm] | 6970 | 46971 |
| Pr236 | #736 | Y-axis Mach zero offset [mm] | 6972 | 46973 |
| Pr237 | #737 | Z-axis Mach zero offset [mm] | 6974 | 46975 |
| Pr238 | #738 | 4th-axis Mach zero offset [mm] | 6976 | 46977 |
| Pr239 | #739 | 5th-axis Mach zero offset [mm] | 6978 | 46979 |
| Pr240 | #740 | Language | 6980 | 46981 |
| Pr241 | #741 | Enable buzzer feedback | 6982 | 46983 |
| Pr242 | #742 | Main screen layout | 6984 | 46985 |
| Pr243 | #743 | Trajectory key function (model dependent) | 6986 | 46987 |
| Pr244 | #744 | Enable realtime toolpath | 6988 | 46989 |
| Pr245 | #745 | Toolpath mode | 6990 | 46991 |
| Pr246 | #746 | Max. polyline segments | 6992 | 46993 |
| Pr247 | #747 | Interpolation period [S] | 6994 | 46995 |
| Pr248 | #748 | LOGO display time [S] | 6996 | 46997 |
| Pr249 | #749 | J parameter gradient | 6998 | 46999 |
| Pr250 | #750 | Maximum machining contour error [mm] | 7000 | 47001 |
| Pr251 | #751 | K15 key Function [OUT] | 7002 | 47003 |
| Pr252 | #752 | K16 key Function [OUT] | 7004 | 47005 |
| Pr253 | #753 | Is FRO valid for G0? | 7006 | 47007 |
| Pr254 | #754 | Toolpath width | 7008 | 47009 |
| Pr255 | #755 | Toolpath height | 7010 | 47011 |
| Pr256 | #756 | Toolpath thickness | 7012 | 47013 |
| Pr257 | #757 | Toolpath board thickness | 7014 | 47015 |
| Pr258 | #758 | Toolpath board origin X | 7016 | 47017 |
| Pr259 | #759 | Toolpath board origin Y | 7018 | 47019 |
| Pr260 | #760 | Toolpath board origin Z | 7020 | 47021 |
| Pr261 | #761 | X-axis rotation angle in 3D toolpath mode [deg] | 7022 | 47023 |
| Pr262 | #762 | Y-axis rotation angle in 3D toolpath mode [deg] | 7024 | 47025 |
| Pr263 | #763 | Z-axis rotation angle in 3D toolpath mode [deg] | 7026 | 47027 |
| Pr264 | #764 | Alarm output enable configuration bit 01-16 | 7028 | 47029 |
| Pr265 | #765 | Alarm output enable configuration bit 17-21 | 7030 | 47031 |
| Pr266 | #766 | Serial 1 baud rate | 7032 | 47033 |
| Pr267 | #767 | Serial 2 baud rate | 7034 | 47035 |
| Pr268 | #768 | External keyboard type | 7036 | 47037 |
| Pr269 | #769 | Debug printing enable | 7038 | 47039 |
| Pr270 | #770 | User permission key | 7040 | 47041 |
| Pr271 | #771 | Maximum  contour [mm] | 7042 | 47043 |
| Pr272 | #772 | extern key 1 Function | 7044 | 47045 |
| Pr273 | #773 | extern key 2 Function | 7046 | 47047 |
| Pr274 | #774 | extern key 3 Function | 7048 | 47049 |
| Pr275 | #775 | extern key 4 Function | 7050 | 47051 |
| Pr276 | #776 | extern key 5 Function | 7052 | 47053 |
| Pr277 | #777 | extern key 6 Function | 7054 | 47055 |
| Pr278 | #778 | USB keyboard type | 7056 | 47057 |
| Pr279 | #779 | Modbus RTU | 7058 | 47059 |
| Pr280 | #780 | Line corner acceleration [mm/s2] | 7060 | 47061 |
| Pr281 | #781 | J parameter of S-type acceleration curve [mm/s3] | 7062 | 47063 |
| Pr282 | #782 | G00 ACC [mm/s2] | 7064 | 47065 |
| Pr283 | #783 | Barcode scanning processing | 7066 | 47067 |
| Pr284 | #784 | Network boot mode | 7068 | 47069 |
| Pr285 | #785 | X-axis max. ACC G00 [mm/s2] | 7070 | 47071 |
| Pr286 | #786 | Y-axis max. ACC G00 [mm/s2] | 7072 | 47073 |
| Pr287 | #787 | Z-axis max. ACC G00 [mm/s2] | 7074 | 47075 |
| Pr288 | #788 | 4th-axis max. ACC G00 [deg/s2] | 7076 | 47077 |
| Pr289 | #789 | 5th-axis max. ACC G00 [deg/s2] | 7078 | 47079 |
| Pr290 | #790 | X current work coordinate (monitor) | 7080 | 47081 |
| Pr291 | #791 | Y current work coordinate (monitor) | 7082 | 47083 |
| Pr292 | #792 | Z current work coordinate (monitor) | 7084 | 47085 |
| Pr293 | #793 | Fourth axis current work coordinate (monitor) | 7086 | 47087 |
| Pr294 | #794 | Fifth axis current work coordinate (monitor) | 7088 | 47089 |
| Pr295 | #795 | Feed rate maximum value [%] | 7090 | 47091 |
| Pr296 | #796 | Serial 2 Parity method | 7092 | 47093 |
| Pr297 | #797 | Serial 2 Stop bits | 7094 | 47095 |
| Pr298 | #798 | Low-voltage alarm count threshold (applicable firmware, factory setting 100) | 7096 | 47097 |
| Pr299 | #799 | Length units | 7098 | 47099 |
| Pr300 | #800 | G92 X origin offset | 7100 | 47101 |
| Pr301 | #801 | G92 Y origin offset | 7102 | 47103 |
| Pr302 | #802 | G92 Z origin offset | 7104 | 47105 |
| Pr303 | #803 | G92 Fourth axis origin offset | 7106 | 47107 |
| Pr304 | #804 | G92 Fifth axis origin offset | 7108 | 47109 |
| Pr305 | #805 | G54 X origin offset | 7110 | 47111 |
| Pr306 | #806 | G54 Y origin offset | 7112 | 47113 |
| Pr307 | #807 | G54 Z origin offset | 7114 | 47115 |
| Pr308 | #808 | G54 Fourth axis origin offset | 7116 | 47117 |
| Pr309 | #809 | G54 Fifth axis origin offset | 7118 | 47119 |
| Pr310 | #810 | G55 X origin offset | 7120 | 47121 |
| Pr311 | #811 | G55 Y origin offset | 7122 | 47123 |
| Pr312 | #812 | G55 Z origin offset | 7124 | 47125 |
| Pr313 | #813 | G55 Fourth axis origin offset | 7126 | 47127 |
| Pr314 | #814 | G55 Fifth axis origin offset | 7128 | 47129 |
| Pr315 | #815 | G56 X origin offset | 7130 | 47131 |
| Pr316 | #816 | G56 Y origin offset | 7132 | 47133 |
| Pr317 | #817 | G56 Z origin offset | 7134 | 47135 |
| Pr318 | #818 | G56 Fourth axis origin offset | 7136 | 47137 |
| Pr319 | #819 | G56 Fifth axis origin offset | 7138 | 47139 |
| Pr320 | #820 | G57 X origin offset | 7140 | 47141 |
| Pr321 | #821 | G57 Y origin offset | 7142 | 47143 |
| Pr322 | #822 | G57 Z origin offset | 7144 | 47145 |
| Pr323 | #823 | G57 Fourth axis origin offset | 7146 | 47147 |
| Pr324 | #824 | G57 Fifth axis origin offset | 7148 | 47149 |
| Pr325 | #825 | G58 X origin offset | 7150 | 47151 |
| Pr326 | #826 | G58 Y origin offset | 7152 | 47153 |
| Pr327 | #827 | G58 Z origin offset | 7154 | 47155 |
| Pr328 | #828 | G58 Fourth axis origin offset | 7156 | 47157 |
| Pr329 | #829 | G58 Fifth axis origin offset | 7158 | 47159 |
| Pr330 | #830 | G59 X origin offset | 7160 | 47161 |
| Pr331 | #831 | G59 Y origin offset | 7162 | 47163 |
| Pr332 | #832 | G59 Z origin offset | 7164 | 47165 |
| Pr333 | #833 | G59 Fourth axis origin offset | 7166 | 47167 |
| Pr334 | #834 | G59 Fifth axis origin offset | 7168 | 47169 |
| Pr335 | #835 | G52 X origin offset | 7170 | 47171 |
| Pr336 | #836 | G52 Y origin offset | 7172 | 47173 |
| Pr337 | #837 | G52 Z origin offset | 7174 | 47175 |
| Pr338 | #838 | G52 Fourth axis origin offset | 7176 | 47177 |
| Pr339 | #839 | G52 Fifth axis origin offset | 7178 | 47179 |
| Pr340 | #840 | X tool offset | 7180 | 47181 |
| Pr341 | #841 | Y tool offset | 7182 | 47183 |
| Pr342 | #842 | Z tool offset | 7184 | 47185 |
| Pr343 | #843 | Fourth axis tool offset | 7186 | 47187 |
| Pr344 | #844 | Fifth axis tool offset | 7188 | 47189 |
| Pr345 | #845 | X external encoder value (model dependent) | 7190 | 47191 |
| Pr346 | #846 | Y external encoder value (model dependent) | 7192 | 47193 |
| Pr347 | #847 | Z external encoder value (model dependent) | 7194 | 47195 |
| Pr348 | #848 | Fourth axis external encoder value (model dependent) | 7196 | 47197 |
| Pr349 | #849 | Fifth axis external encoder value (model dependent) | 7198 | 47199 |
| Pr350 | #850 | G54 X work coordinate (monitor) | 7200 | 47201 |
| Pr351 | #851 | G54 Y work coordinate (monitor) | 7202 | 47203 |
| Pr352 | #852 | G54 Z work coordinate (monitor) | 7204 | 47205 |
| Pr353 | #853 | G54 Fourth axis work coordinate (monitor) | 7206 | 47207 |
| Pr354 | #854 | G54 Fifth axis work coordinate (monitor) | 7208 | 47209 |
| Pr355 | #855 | G55 X work coordinate (monitor) | 7210 | 47211 |
| Pr356 | #856 | G55 Y work coordinate (monitor) | 7212 | 47213 |
| Pr357 | #857 | G55 Z work coordinate (monitor) | 7214 | 47215 |
| Pr358 | #858 | G55 Fourth axis work coordinate (monitor) | 7216 | 47217 |
| Pr359 | #859 | G55 Fifth axis work coordinate (monitor) | 7218 | 47219 |
| Pr360 | #860 | G56 X work coordinate (monitor) | 7220 | 47221 |
| Pr361 | #861 | G56 Y work coordinate (monitor) | 7222 | 47223 |
| Pr362 | #862 | G56 Z work coordinate (monitor) | 7224 | 47225 |
| Pr363 | #863 | G56 Fourth axis work coordinate (monitor) | 7226 | 47227 |
| Pr364 | #864 | G56 Fifth axis work coordinate (monitor) | 7228 | 47229 |
| Pr365 | #865 | G57 X work coordinate (monitor) | 7230 | 47231 |
| Pr366 | #866 | G57 Y work coordinate (monitor) | 7232 | 47233 |
| Pr367 | #867 | G57 Z work coordinate (monitor) | 7234 | 47235 |
| Pr368 | #868 | G57 Fourth axis work coordinate (monitor) | 7236 | 47237 |
| Pr369 | #869 | G57 Fifth axis work coordinate (monitor) | 7238 | 47239 |
| Pr370 | #870 | G58 X work coordinate (monitor) | 7240 | 47241 |
| Pr371 | #871 | G58 Y work coordinate (monitor) | 7242 | 47243 |
| Pr372 | #872 | G58 Z work coordinate (monitor) | 7244 | 47245 |
| Pr373 | #873 | G58 Fourth axis work coordinate (monitor) | 7246 | 47247 |
| Pr374 | #874 | G58 Fifth axis work coordinate (monitor) | 7248 | 47249 |
| Pr375 | #875 | G59 X work coordinate (monitor) | 7250 | 47251 |
| Pr376 | #876 | G59 Y work coordinate (monitor) | 7252 | 47253 |
| Pr377 | #877 | G59 Z work coordinate (monitor) | 7254 | 47255 |
| Pr378 | #878 | G59 Fourth axis work coordinate (monitor) | 7256 | 47257 |
| Pr379 | #879 | G59 Fifth axis work coordinate (monitor) | 7258 | 47259 |
| Pr380 | #880 | X machine coordinate (monitor) | 7260 | 47261 |
| Pr381 | #881 | Y machine coordinate (monitor) | 7262 | 47263 |
| Pr382 | #882 | Z machine coordinate (monitor) | 7264 | 47265 |
| Pr383 | #883 | Fourth axis machine coordinate (monitor) | 7266 | 47267 |
| Pr384 | #884 | Fifth axis machine coordinate (monitor) | 7268 | 47269 |
| Pr385 | #885 | G92 X work coordinate (monitor) | 7270 | 47271 |
| Pr386 | #886 | G92 Y work coordinate (monitor) | 7272 | 47273 |
| Pr387 | #887 | G92 Z work coordinate (monitor) | 7274 | 47275 |
| Pr388 | #888 | G92 Fourth axis work coordinate (monitor) | 7276 | 47277 |
| Pr389 | #889 | G92 Fifth axis work coordinate (monitor) | 7278 | 47279 |
| Pr390 | #890 | T1 tool diameter [mm] | 7280 | 47281 |
| Pr391 | #891 | T2 tool diameter [mm] | 7282 | 47283 |
| Pr392 | #892 | T3 tool diameter [mm] | 7284 | 47285 |
| Pr393 | #893 | T4 tool diameter [mm] | 7286 | 47287 |
| Pr394 | #894 | T1 machining feed [mm/min] | 7288 | 47289 |
| Pr395 | #895 | T2 machining feed [mm/min] | 7290 | 47291 |
| Pr396 | #896 | T3 machining feed [mm/min] | 7292 | 47293 |
| Pr397 | #897 | T4 machining feed [mm/min] | 7294 | 47295 |
| Pr398 | #898 | T1 spindle speed [rpm] | 7296 | 47297 |
| Pr399 | #899 | T2 spindle speed [rpm] | 7298 | 47299 |
| Pr400 | #900 | H01 tool length offset [mm] | 7300 | 47301 |
| Pr401 | #901 | H02 tool length offset [mm] | 7302 | 47303 |
| Pr402 | #902 | H03 tool length offset [mm] | 7304 | 47305 |
| Pr403 | #903 | H04 tool length offset [mm] | 7306 | 47307 |
| Pr404 | #904 | H05 tool length offset [mm] | 7308 | 47309 |
| Pr405 | #905 | H06 tool length offset [mm] | 7310 | 47311 |
| Pr406 | #906 | H07 tool length offset [mm] | 7312 | 47313 |
| Pr407 | #907 | H08 tool length offset [mm] | 7314 | 47315 |
| Pr408 | #908 | H09 tool length offset [mm] | 7316 | 47317 |
| Pr409 | #909 | H10 tool length offset [mm] | 7318 | 47319 |
| Pr410 | #910 | H11 tool length offset [mm] | 7320 | 47321 |
| Pr411 | #911 | H12 tool length offset [mm] | 7322 | 47323 |
| Pr412 | #912 | H13 tool length offset [mm] | 7324 | 47325 |
| Pr413 | #913 | H14 tool length offset [mm] | 7326 | 47327 |
| Pr414 | #914 | H15 tool length offset [mm] | 7328 | 47329 |
| Pr415 | #915 | H16 tool length offset [mm] | 7330 | 47331 |
| Pr416 | #916 | Reserved. Do not read or write without confirmation. | 7332 | 47333 |
| Pr417 | #917 | Reserved. Do not read or write without confirmation. | 7334 | 47335 |
| Pr418 | #918 | Reserved. Do not read or write without confirmation. | 7336 | 47337 |
| Pr419 | #919 | Reserved. Do not read or write without confirmation. | 7338 | 47339 |
| Pr420 | #920 | D01 tool Radius offset [mm] | 7340 | 47341 |
| Pr421 | #921 | D02 tool Radius offset [mm] | 7342 | 47343 |
| Pr422 | #922 | D04 tool Radius offset [mm] | 7344 | 47345 |
| Pr423 | #923 | D04 tool Radius offset [mm] | 7346 | 47347 |
| Pr424 | #924 | D05 tool Radius offset [mm] | 7348 | 47349 |
| Pr425 | #925 | D06 tool Radius offset [mm] | 7350 | 47351 |
| Pr426 | #926 | D07 tool Radius offset [mm] | 7352 | 47353 |
| Pr427 | #927 | D08 tool Radius offset [mm] | 7354 | 47355 |
| Pr428 | #928 | D09 tool Radius offset [mm] | 7356 | 47357 |
| Pr429 | #929 | D10 tool Radius offset [mm] | 7358 | 47359 |
| Pr430 | #930 | D11 tool Radius offset [mm] | 7360 | 47361 |
| Pr431 | #931 | D12 tool Radius offset [mm] | 7362 | 47363 |
| Pr432 | #932 | D13 tool Radius offset [mm] | 7364 | 47365 |
| Pr433 | #933 | D14 tool Radius offset [mm] | 7366 | 47367 |
| Pr434 | #934 | D15 tool Radius offset [mm] | 7368 | 47369 |
| Pr435 | #935 | D16 tool Radius offset [mm] | 7370 | 47371 |
| Pr436 | #936 | T3 spindle speed [rpm] | 7372 | 47373 |
| Pr437 | #937 | T4 spindle speed [rpm] | 7374 | 47375 |
| Pr438 | #938 | Tool approach height [mm] | 7376 | 47377 |
| Pr439 | #939 | Tool approach speed [mm/min] | 7378 | 47379 |
| Pr440 | #940 | X-axis name | 7380 | 47381 |
| Pr441 | #941 | Y-axis name | 7382 | 47383 |
| Pr442 | #942 | Z-axis name | 7384 | 47385 |
| Pr443 | #943 | 4th-axis name | 7386 | 47387 |
| Pr444 | #944 | 5th-axis name | 7388 | 47389 |
| Pr445 | #945 | Sixth-axis name (model dependent) | 7390 | 47391 |
| Pr446 | #946 | Axis 1 axis type (model dependent) | 7392 | 47393 |
| Pr447 | #947 | Axis 2 axis type (model dependent) | 7394 | 47395 |
| Pr448 | #948 | Axis 3 axis type (model dependent) | 7396 | 47397 |
| Pr449 | #949 | 4th-axis Type | 7398 | 47399 |
| Pr450 | #950 | 5th-axis Type | 7400 | 47401 |
| Pr451 | #951 | Axis 6 axis type (model dependent) | 7402 | 47403 |
| Pr452 | #952 | Axis 1 X offset (model dependent) | 7404 | 47405 |
| Pr453 | #953 | Axis 2 X offset (model dependent) | 7406 | 47407 |
| Pr454 | #954 | Axis 3 X offset (model dependent) | 7408 | 47409 |
| Pr455 | #955 | 4th-axis Offset X [mm] | 7410 | 47411 |
| Pr456 | #956 | 5th-axis Offset X [mm] | 7412 | 47413 |
| Pr457 | #957 | Axis 6 X offset (model dependent) | 7414 | 47415 |
| Pr458 | #958 | Axis 1 Y offset (model dependent) | 7416 | 47417 |
| Pr459 | #959 | Axis 2 Y offset (model dependent) | 7418 | 47419 |
| Pr460 | #960 | Axis 3 Y offset (model dependent) | 7420 | 47421 |
| Pr461 | #961 | 4th-axis Offset Y [mm] | 7422 | 47423 |
| Pr462 | #962 | 5th-axis Offset Y [mm] | 7424 | 47425 |
| Pr463 | #963 | Axis 6 Y offset (model dependent) | 7426 | 47427 |
| Pr464 | #964 | Axis 1 Z offset (model dependent) | 7428 | 47429 |
| Pr465 | #965 | Axis 2 Z offset (model dependent) | 7430 | 47431 |
| Pr466 | #966 | Axis 3 Z offset (model dependent) | 7432 | 47433 |
| Pr467 | #967 | 4th-axis Offset Z [mm] | 7434 | 47435 |
| Pr468 | #968 | 5th-axis Offset Z [mm] | 7436 | 47437 |
| Pr469 | #969 | Axis 6 Z offset (model dependent) | 7438 | 47439 |
| Pr470 | #970 | Axis 1 direction vector U (model dependent) | 7440 | 47441 |
| Pr471 | #971 | Axis 2 direction vector U (model dependent) | 7442 | 47443 |
| Pr472 | #972 | Axis 3 direction vector U (model dependent) | 7444 | 47445 |
| Pr473 | #973 | 4th-axis Vector U | 7446 | 47447 |
| Pr474 | #974 | 5th-axis Vector U | 7448 | 47449 |
| Pr475 | #975 | Axis 6 direction vector U (model dependent) | 7450 | 47451 |
| Pr476 | #976 | Axis 1 direction vector V (model dependent) | 7452 | 47453 |
| Pr477 | #977 | Axis 2 direction vector V (model dependent) | 7454 | 47455 |
| Pr478 | #978 | Axis 3 direction vector V (model dependent) | 7456 | 47457 |
| Pr479 | #979 | 4th-axis Vector V | 7458 | 47459 |
| Pr480 | #980 | 5th-axis Vector V | 7460 | 47461 |
| Pr481 | #981 | Axis 6 direction vector V (model dependent) | 7462 | 47463 |
| Pr482 | #982 | Axis 1 direction vector W (model dependent) | 7464 | 47465 |
| Pr483 | #983 | Axis 2 direction vector W (model dependent) | 7466 | 47467 |
| Pr484 | #984 | Axis 3 direction vector W (model dependent) | 7468 | 47469 |
| Pr485 | #985 | 4th-axis Vector W | 7470 | 47471 |
| Pr486 | #986 | 5th-axis Vector W | 7472 | 47473 |
| Pr487 | #987 | Axis 6 direction vector W (model dependent) | 7474 | 47475 |
| Pr488 | #988 | Programming axis of physical axis 1 | 7476 | 47477 |
| Pr489 | #989 | Programming axis of physical axis 2 | 7478 | 47479 |
| Pr490 | #990 | Programming axis of physical axis 3 | 7480 | 47481 |
| Pr491 | #991 | Programming axis of physical axis 4 | 7482 | 47483 |
| Pr492 | #992 | Programming axis of physical axis 5 | 7484 | 47485 |
| Pr493 | #993 | Reserved. Do not read or write without confirmation. | 7486 | 47487 |
| Pr494 | #994 | Reserved. Do not read or write without confirmation. | 7488 | 47489 |
| Pr495 | #995 | Reserved. Do not read or write without confirmation. | 7490 | 47491 |
| Pr496 | #996 | Reserved. Do not read or write without confirmation. | 7492 | 47493 |
| Pr497 | #997 | Reserved. Do not read or write without confirmation. | 7494 | 47495 |
| Pr498 | #998 | Reserved. Do not read or write without confirmation. | 7496 | 47497 |
| Pr499 | #999 | Reserved. Do not read or write without confirmation. | 7498 | 47499 |
| Pr500 | #1000 | X-axis servo alarm signal | 7500 | 47501 |
| Pr501 | #1001 | X servo alarm input enable | 7502 | 47503 |
| Pr502 | #1002 | X servo alarm input active level | 7504 | 47505 |
| Pr503 | #1003 | Y-axis servo alarm signal | 7506 | 47507 |
| Pr504 | #1004 | Y servo alarm input enable | 7508 | 47509 |
| Pr505 | #1005 | Y servo alarm input active level | 7510 | 47511 |
| Pr506 | #1006 | Z-axis servo alarm signal | 7512 | 47513 |
| Pr507 | #1007 | Z servo alarm input enable | 7514 | 47515 |
| Pr508 | #1008 | Z servo alarm input active level | 7516 | 47517 |
| Pr509 | #1009 | 4th-axis servo alarm signal | 7518 | 47519 |
| Pr510 | #1010 | Fourth axis servo alarm input enable | 7520 | 47521 |
| Pr511 | #1011 | Fourth axis servo alarm input active level | 7522 | 47523 |
| Pr512 | #1012 | 5th-axis servo alarm signal | 7524 | 47525 |
| Pr513 | #1013 | Fifth axis servo alarm input enable | 7526 | 47527 |
| Pr514 | #1014 | Fifth axis servo alarm input active level | 7528 | 47529 |
| Pr515 | #1015 | negative X-axis hard limit signal | 7530 | 47531 |
| Pr516 | #1016 | X negative hardware limit input enable | 7532 | 47533 |
| Pr517 | #1017 | X negative hardware limit input active level | 7534 | 47535 |
| Pr518 | #1018 | negative Y-axis hard limit signal | 7536 | 47537 |
| Pr519 | #1019 | Y negative hardware limit input enable | 7538 | 47539 |
| Pr520 | #1020 | Y negative hardware limit input active level | 7540 | 47541 |
| Pr521 | #1021 | negative Z-axis hard limit signal | 7542 | 47543 |
| Pr522 | #1022 | Z negative hardware limit input enable | 7544 | 47545 |
| Pr523 | #1023 | Z negative hardware limit input active level | 7546 | 47547 |
| Pr524 | #1024 | negative 4th-axis hard limit signal | 7548 | 47549 |
| Pr525 | #1025 | Fourth axis negative hardware limit input enable | 7550 | 47551 |
| Pr526 | #1026 | Fourth axis negative hardware limit input active level | 7552 | 47553 |
| Pr527 | #1027 | negative 5th-axis hard limit signal | 7554 | 47555 |
| Pr528 | #1028 | Fifth axis negative hardware limit input enable | 7556 | 47557 |
| Pr529 | #1029 | Fifth axis negative hardware limit input active level | 7558 | 47559 |
| Pr530 | #1030 | positive X-axis hard limit signal | 7560 | 47561 |
| Pr531 | #1031 | X positive hardware limit input enable | 7562 | 47563 |
| Pr532 | #1032 | X positive hardware limit input active level | 7564 | 47565 |
| Pr533 | #1033 | positive Y-axis hard limit signal | 7566 | 47567 |
| Pr534 | #1034 | Y positive hardware limit input enable | 7568 | 47569 |
| Pr535 | #1035 | Y positive hardware limit input active level | 7570 | 47571 |
| Pr536 | #1036 | positive Z-axis hard limit signal | 7572 | 47573 |
| Pr537 | #1037 | Z positive hardware limit input enable | 7574 | 47575 |
| Pr538 | #1038 | Z positive hardware limit input active level | 7576 | 47577 |
| Pr539 | #1039 | positive 4th-axis hard limit signal | 7578 | 47579 |
| Pr540 | #1040 | Fourth axis positive hardware limit input enable | 7580 | 47581 |
| Pr541 | #1041 | Fourth axis positive hardware limit input active level | 7582 | 47583 |
| Pr542 | #1042 | positive 5th-axis hard limit signal | 7584 | 47585 |
| Pr543 | #1043 | Fifth axis positive hardware limit input enable | 7586 | 47587 |
| Pr544 | #1044 | Fifth axis positive hardware limit input active level | 7588 | 47589 |
| Pr545 | #1045 | X-axis zero signal | 7590 | 47591 |
| Pr546 | #1046 | X home input enable | 7592 | 47593 |
| Pr547 | #1047 | X home input active level | 7594 | 47595 |
| Pr548 | #1048 | Y-axis zero signal | 7596 | 47597 |
| Pr549 | #1049 | Y home input enable | 7598 | 47599 |
| Pr550 | #1050 | Y home input active level | 7600 | 47601 |
| Pr551 | #1051 | Z-axis zero signal | 7602 | 47603 |
| Pr552 | #1052 | Z home input enable | 7604 | 47605 |
| Pr553 | #1053 | Z home input active level | 7606 | 47607 |
| Pr554 | #1054 | 4th-axis zero signal | 7608 | 47609 |
| Pr555 | #1055 | Fourth axis home input enable | 7610 | 47611 |
| Pr556 | #1056 | Fourth axis home input active level | 7612 | 47613 |
| Pr557 | #1057 | 5th-axis zero signal | 7614 | 47615 |
| Pr558 | #1058 | Fifth axis home input enable | 7616 | 47617 |
| Pr559 | #1059 | Fifth axis home input active level | 7618 | 47619 |
| Pr560 | #1060 | X encoder Z-channel input point | 7620 | 47621 |
| Pr561 | #1061 | X encoder Z-channel input enable | 7622 | 47623 |
| Pr562 | #1062 | X encoder Z-channel active level | 7624 | 47625 |
| Pr563 | #1063 | Y encoder Z-channel input point | 7626 | 47627 |
| Pr564 | #1064 | Y encoder Z-channel input enable | 7628 | 47629 |
| Pr565 | #1065 | Y encoder Z-channel active level | 7630 | 47631 |
| Pr566 | #1066 | Z encoder Z-channel input point | 7632 | 47633 |
| Pr567 | #1067 | Z encoder Z-channel input enable | 7634 | 47635 |
| Pr568 | #1068 | Z encoder Z-channel active level | 7636 | 47637 |
| Pr569 | #1069 | Fourth axis encoder Z-channel input point | 7638 | 47639 |
| Pr570 | #1070 | Fourth axis encoder Z-channel input enable | 7640 | 47641 |
| Pr571 | #1071 | Fourth axis encoder Z-channel active level | 7642 | 47643 |
| Pr572 | #1072 | Fifth axis encoder Z-channel input point | 7644 | 47645 |
| Pr573 | #1073 | Fifth axis encoder Z-channel input enable | 7646 | 47647 |
| Pr574 | #1074 | Fifth axis encoder Z-channel active level | 7648 | 47649 |
| Pr575 | #1075 | Fixed Probe signal | 7650 | 47651 |
| Pr576 | #1076 | tool setter input enable | 7652 | 47653 |
| Pr577 | #1077 | tool setter input active level | 7654 | 47655 |
| Pr578 | #1078 | Floating Probe signal | 7656 | 47657 |
| Pr579 | #1079 | edge probe input enable | 7658 | 47659 |
| Pr580 | #1080 | edge probe input active level | 7660 | 47661 |
| Pr581 | #1081 | extern key 1 | 7662 | 47663 |
| Pr582 | #1082 | auxiliary key 1 input enable | 7664 | 47665 |
| Pr583 | #1083 | auxiliary key 1 input active level | 7666 | 47667 |
| Pr584 | #1084 | extern key 2 | 7668 | 47669 |
| Pr585 | #1085 | auxiliary key 2 input enable | 7670 | 47671 |
| Pr586 | #1086 | auxiliary key 2 input active level | 7672 | 47673 |
| Pr587 | #1087 | extern key 3 | 7674 | 47675 |
| Pr588 | #1088 | auxiliary key 3 input enable | 7676 | 47677 |
| Pr589 | #1089 | auxiliary key 3 input active level | 7678 | 47679 |
| Pr590 | #1090 | extern key 4 | 7680 | 47681 |
| Pr591 | #1091 | auxiliary key 4 input enable | 7682 | 47683 |
| Pr592 | #1092 | auxiliary key 4 input active level | 7684 | 47685 |
| Pr593 | #1093 | extern key 5 | 7686 | 47687 |
| Pr594 | #1094 | auxiliary key 5 input enable | 7688 | 47689 |
| Pr595 | #1095 | auxiliary key 5 input active level | 7690 | 47691 |
| Pr596 | #1096 | extern key 6 | 7692 | 47693 |
| Pr597 | #1097 | auxiliary key 6 input enable | 7694 | 47695 |
| Pr598 | #1098 | auxiliary key 6 input active level | 7696 | 47697 |
| Pr599 | #1099 | extern START | 7698 | 47699 |
| Pr600 | #1100 | auxiliary key 7 input enable | 7700 | 47701 |
| Pr601 | #1101 | auxiliary key 7 input active level | 7702 | 47703 |
| Pr602 | #1102 | extern PAUSE | 7704 | 47705 |
| Pr603 | #1103 | auxiliary key 8 input enable | 7706 | 47707 |
| Pr604 | #1104 | auxiliary key 8 input active level | 7708 | 47709 |
| Pr605 | #1105 | extern Estop | 7710 | 47711 |
| Pr606 | #1106 | external reset input enable | 7712 | 47713 |
| Pr607 | #1107 | external reset input active level | 7714 | 47715 |
| Pr608 | #1108 | X-axis high-speed position latch input | 7716 | 47717 |
| Pr609 | #1109 | position latch input enable | 7718 | 47719 |
| Pr610 | #1110 | position latch input active level | 7720 | 47721 |
| Pr611 | #1111 | Reserved. Do not read or write without confirmation. | 7722 | 47723 |
| Pr612 | #1112 | Reserved. Do not read or write without confirmation. | 7724 | 47725 |
| Pr613 | #1113 | Reserved. Do not read or write without confirmation. | 7726 | 47727 |
| Pr614 | #1114 | Reserved. Do not read or write without confirmation. | 7728 | 47729 |
| Pr615 | #1115 | Reserved. Do not read or write without confirmation. | 7730 | 47731 |
| Pr616 | #1116 | Reserved. Do not read or write without confirmation. | 7732 | 47733 |
| Pr617 | #1117 | Reserved. Do not read or write without confirmation. | 7734 | 47735 |
| Pr618 | #1118 | Reserved. Do not read or write without confirmation. | 7736 | 47737 |
| Pr619 | #1119 | Reserved. Do not read or write without confirmation. | 7738 | 47739 |
| Pr620 | #1120 | Spindle stop signal(M300) | 7740 | 47741 |
| Pr621 | #1121 | tool magazine auxiliary input 1 enable | 7742 | 47743 |
| Pr622 | #1122 | tool magazine auxiliary input 1 active level | 7744 | 47745 |
| Pr623 | #1123 | Tool release input signal(M301) | 7746 | 47747 |
| Pr624 | #1124 | tool magazine auxiliary input 2 enable | 7748 | 47749 |
| Pr625 | #1125 | tool magazine auxiliary input 2 active level | 7750 | 47751 |
| Pr626 | #1126 | Tool lock input signal(M302) | 7752 | 47753 |
| Pr627 | #1127 | tool magazine auxiliary input 3 enable | 7754 | 47755 |
| Pr628 | #1128 | tool magazine auxiliary input 3 active level | 7756 | 47757 |
| Pr629 | #1129 | Tool open input signal(M303) | 7758 | 47759 |
| Pr630 | #1130 | tool magazine auxiliary input 4 enable | 7760 | 47761 |
| Pr631 | #1131 | tool magazine auxiliary input 4 active level | 7762 | 47763 |
| Pr632 | #1132 | Dust cover open/close input signal(M305/M306) | 7764 | 47765 |
| Pr633 | #1133 | tool magazine auxiliary input 5 enable | 7766 | 47767 |
| Pr634 | #1134 | tool magazine auxiliary input 5 active level | 7768 | 47769 |
| Pr635 | #1135 | Nverter alarm input signal | 7770 | 47771 |
| Pr636 | #1136 | inverter alarm input enable | 7772 | 47773 |
| Pr637 | #1137 | inverter alarm input active level | 7774 | 47775 |
| Pr638 | #1138 | Custom alarm input signal 1 | 7776 | 47777 |
| Pr639 | #1139 | user alarm 1 input enable | 7778 | 47779 |
| Pr640 | #1140 | user alarm 1 input active level | 7780 | 47781 |
| Pr641 | #1141 | Custom alarm input signal 2 | 7782 | 47783 |
| Pr642 | #1142 | Reserved. Do not read or write without confirmation. | 7784 | 47785 |
| Pr643 | #1143 | Reserved. Do not read or write without confirmation. | 7786 | 47787 |
| Pr644 | #1144 | Custom alarm input signal 3 | 7788 | 47789 |
| Pr645 | #1145 | Reserved. Do not read or write without confirmation. | 7790 | 47791 |
| Pr646 | #1146 | Reserved. Do not read or write without confirmation. | 7792 | 47793 |
| Pr647 | #1147 | Custom alarm input signal 4 | 7794 | 47795 |
| Pr648 | #1148 | Reserved. Do not read or write without confirmation. | 7796 | 47797 |
| Pr649 | #1149 | Reserved. Do not read or write without confirmation. | 7798 | 47799 |
| Pr650 | #1150 | Custom alarm input signal 5 | 7800 | 47801 |
| Pr651 | #1151 | Reserved. Do not read or write without confirmation. | 7802 | 47803 |
| Pr652 | #1152 | Reserved. Do not read or write without confirmation. | 7804 | 47805 |
| Pr653 | #1153 | Reserved. Do not read or write without confirmation. | 7806 | 47807 |
| Pr654 | #1154 | Reserved. Do not read or write without confirmation. | 7808 | 47809 |
| Pr655 | #1155 | Reserved. Do not read or write without confirmation. | 7810 | 47811 |
| Pr656 | #1156 | Reserved. Do not read or write without confirmation. | 7812 | 47813 |
| Pr657 | #1157 | Reserved. Do not read or write without confirmation. | 7814 | 47815 |
| Pr658 | #1158 | Reserved. Do not read or write without confirmation. | 7816 | 47817 |
| Pr659 | #1159 | Reserved. Do not read or write without confirmation. | 7818 | 47819 |
| Pr660 | #1160 | Reserved. Do not read or write without confirmation. | 7820 | 47821 |
| Pr661 | #1161 | Reserved. Do not read or write without confirmation. | 7822 | 47823 |
| Pr662 | #1162 | Reserved. Do not read or write without confirmation. | 7824 | 47825 |
| Pr663 | #1163 | Reserved. Do not read or write without confirmation. | 7826 | 47827 |
| Pr664 | #1164 | Reserved. Do not read or write without confirmation. | 7828 | 47829 |
| Pr665 | #1165 | Reserved. Do not read or write without confirmation. | 7830 | 47831 |
| Pr666 | #1166 | Reserved. Do not read or write without confirmation. | 7832 | 47833 |
| Pr667 | #1167 | Reserved. Do not read or write without confirmation. | 7834 | 47835 |
| Pr668 | #1168 | Reserved. Do not read or write without confirmation. | 7836 | 47837 |
| Pr669 | #1169 | Reserved. Do not read or write without confirmation. | 7838 | 47839 |
| Pr670 | #1170 | Reserved. Do not read or write without confirmation. | 7840 | 47841 |
| Pr671 | #1171 | Reserved. Do not read or write without confirmation. | 7842 | 47843 |
| Pr672 | #1172 | Reserved. Do not read or write without confirmation. | 7844 | 47845 |
| Pr673 | #1173 | Reserved. Do not read or write without confirmation. | 7846 | 47847 |
| Pr674 | #1174 | Reserved. Do not read or write without confirmation. | 7848 | 47849 |
| Pr675 | #1175 | Reserved. Do not read or write without confirmation. | 7850 | 47851 |
| Pr676 | #1176 | Reserved. Do not read or write without confirmation. | 7852 | 47853 |
| Pr677 | #1177 | Reserved. Do not read or write without confirmation. | 7854 | 47855 |
| Pr678 | #1178 | Reserved. Do not read or write without confirmation. | 7856 | 47857 |
| Pr679 | #1179 | Reserved. Do not read or write without confirmation. | 7858 | 47859 |
| Pr680 | #1180 | Reserved. Do not read or write without confirmation. | 7860 | 47861 |
| Pr681 | #1181 | Reserved. Do not read or write without confirmation. | 7862 | 47863 |
| Pr682 | #1182 | Reserved. Do not read or write without confirmation. | 7864 | 47865 |
| Pr683 | #1183 | Reserved. Do not read or write without confirmation. | 7866 | 47867 |
| Pr684 | #1184 | Reserved. Do not read or write without confirmation. | 7868 | 47869 |
| Pr685 | #1185 | Reserved. Do not read or write without confirmation. | 7870 | 47871 |
| Pr686 | #1186 | Reserved. Do not read or write without confirmation. | 7872 | 47873 |
| Pr687 | #1187 | Reserved. Do not read or write without confirmation. | 7874 | 47875 |
| Pr688 | #1188 | Reserved. Do not read or write without confirmation. | 7876 | 47877 |
| Pr689 | #1189 | Reserved. Do not read or write without confirmation. | 7878 | 47879 |
| Pr690 | #1190 | Reserved. Do not read or write without confirmation. | 7880 | 47881 |
| Pr691 | #1191 | Reserved. Do not read or write without confirmation. | 7882 | 47883 |
| Pr692 | #1192 | Reserved. Do not read or write without confirmation. | 7884 | 47885 |
| Pr693 | #1193 | Reserved. Do not read or write without confirmation. | 7886 | 47887 |
| Pr694 | #1194 | Servo in-position detection input (M307) | 7888 | 47889 |
| Pr695 | #1195 | Reserved. Do not read or write without confirmation. | 7890 | 47891 |
| Pr696 | #1196 | Reserved. Do not read or write without confirmation. | 7892 | 47893 |
| Pr697 | #1197 | Tool close input signal(M304) | 7894 | 47895 |
| Pr698 | #1198 | Reserved. Do not read or write without confirmation. | 7896 | 47897 |
| Pr699 | #1199 | Reserved. Do not read or write without confirmation. | 7898 | 47899 |
| Pr700 | #1200 | X servo reset output point | 7900 | 47901 |
| Pr701 | #1201 | X servo reset output enable | 7902 | 47903 |
| Pr702 | #1202 | X servo reset output active level | 7904 | 47905 |
| Pr703 | #1203 | Y servo reset output point | 7906 | 47907 |
| Pr704 | #1204 | Y servo reset output enable | 7908 | 47909 |
| Pr705 | #1205 | Y servo reset output active level | 7910 | 47911 |
| Pr706 | #1206 | Z servo reset output point | 7912 | 47913 |
| Pr707 | #1207 | Z servo reset output enable | 7914 | 47915 |
| Pr708 | #1208 | Z servo reset output active level | 7916 | 47917 |
| Pr709 | #1209 | Fourth axis servo reset output point | 7918 | 47919 |
| Pr710 | #1210 | Fourth axis servo reset output enable | 7920 | 47921 |
| Pr711 | #1211 | Fourth axis servo reset output active level | 7922 | 47923 |
| Pr712 | #1212 | Fifth axis servo reset output point | 7924 | 47925 |
| Pr713 | #1213 | Fifth axis servo reset output enable | 7926 | 47927 |
| Pr714 | #1214 | Fifth axis servo reset output active level | 7928 | 47929 |
| Pr715 | #1215 | Spindle forward rotation control signal | 7930 | 47931 |
| Pr716 | #1216 | M3 spindle forward signal enable | 7932 | 47933 |
| Pr717 | #1217 | M3 spindle forward signal active level | 7934 | 47935 |
| Pr718 | #1218 | Spindle reverse rotation control signal | 7936 | 47937 |
| Pr719 | #1219 | M4 spindle reverse signal enable | 7938 | 47939 |
| Pr720 | #1220 | M4 spindle reverse signal active level | 7940 | 47941 |
| Pr721 | #1221 | Spindle section speed 1 | 7942 | 47943 |
| Pr722 | #1222 | spindle selection 1 signal enable | 7944 | 47945 |
| Pr723 | #1223 | spindle selection 1 signal active level | 7946 | 47947 |
| Pr724 | #1224 | Spindle section speed 2 | 7948 | 47949 |
| Pr725 | #1225 | spindle selection 2 signal enable | 7950 | 47951 |
| Pr726 | #1226 | spindle selection 2 signal active level | 7952 | 47953 |
| Pr727 | #1227 | Spindle section speed 3 | 7954 | 47955 |
| Pr728 | #1228 | spindle selection 3 signal enable | 7956 | 47957 |
| Pr729 | #1229 | spindle selection 3 signal active level | 7958 | 47959 |
| Pr730 | #1230 | M8/M9 control signal | 7960 | 47961 |
| Pr731 | #1231 | M8/M9 coolant signal enable | 7962 | 47963 |
| Pr732 | #1232 | M8/M9 coolant signal active level | 7964 | 47965 |
| Pr733 | #1233 | M10/M11 control signal | 7966 | 47967 |
| Pr734 | #1234 | M10/M11 output signal enable | 7968 | 47969 |
| Pr735 | #1235 | M10/M11 output signal active level | 7970 | 47971 |
| Pr736 | #1236 | System alarm signal | 7972 | 47973 |
| Pr737 | #1237 | system alarm signal enable | 7974 | 47975 |
| Pr738 | #1238 | system alarm signal active level | 7976 | 47977 |
| Pr739 | #1239 | System running signal | 7978 | 47979 |
| Pr740 | #1240 | system run signal enable | 7980 | 47981 |
| Pr741 | #1241 | system run signal active level | 7982 | 47983 |
| Pr742 | #1242 | System brake signal | 7984 | 47985 |
| Pr743 | #1243 | brake signal enable | 7986 | 47987 |
| Pr744 | #1244 | brake signal active level | 7988 | 47989 |
| Pr745 | #1245 | System ready signal | 7990 | 47991 |
| Pr746 | #1246 | system ready signal enable | 7992 | 47993 |
| Pr747 | #1247 | system ready signal active level | 7994 | 47995 |
| Pr748 | #1248 | Reserved. Do not read or write without confirmation. | 7996 | 47997 |
| Pr749 | #1249 | Reserved. Do not read or write without confirmation. | 7998 | 47999 |
| Pr750 | #1250 | Tool release/lock signal (M154/M155) | 8000 | 48001 |
| Pr751 | #1251 | tool magazine auxiliary output 1 enable | 8002 | 48003 |
| Pr752 | #1252 | tool magazine auxiliary output 1 active level | 8004 | 48005 |
| Pr753 | #1253 | Tool launch/retract signal(M152/M153) | 8006 | 48007 |
| Pr754 | #1254 | tool magazine auxiliary output 2 enable | 8008 | 48009 |
| Pr755 | #1255 | tool magazine auxiliary output 2 active level | 8010 | 48011 |
| Pr756 | #1256 | Front positioning on/off signal(M156/M157) | 8012 | 48013 |
| Pr757 | #1257 | tool magazine auxiliary output 3 enable | 8014 | 48015 |
| Pr758 | #1258 | tool magazine auxiliary output 3 active level | 8016 | 48017 |
| Pr759 | #1259 | Vacuum pump on/off output signal(M158/M159) | 8018 | 48019 |
| Pr760 | #1260 | tool magazine auxiliary output 4 enable | 8020 | 48021 |
| Pr761 | #1261 | tool magazine auxiliary output 4 active level | 8022 | 48023 |
| Pr762 | #1262 | Dust cover open/close output signal (M150/M151) | 8024 | 48025 |
| Pr763 | #1263 | tool magazine auxiliary output 5 enable | 8026 | 48027 |
| Pr764 | #1264 | tool magazine auxiliary output 5 active level | 8028 | 48029 |
| Pr765 | #1265 | Push cylinder open/close signal(M160/M161) | 8030 | 48031 |
| Pr766 | #1266 | Reserved. Do not read or write without confirmation. | 8032 | 48033 |
| Pr767 | #1267 | Reserved. Do not read or write without confirmation. | 8034 | 48035 |
| Pr768 | #1268 | Vacuum cleaner on/off signal (M162/M163) | 8036 | 48037 |
| Pr769 | #1269 | Reserved. Do not read or write without confirmation. | 8038 | 48039 |
| Pr770 | #1270 | Reserved. Do not read or write without confirmation. | 8040 | 48041 |
| Pr771 | #1271 | Left positioning on/off signal(M164/M165) | 8042 | 48043 |
| Pr772 | #1272 | Reserved. Do not read or write without confirmation. | 8044 | 48045 |
| Pr773 | #1273 | Reserved. Do not read or write without confirmation. | 8046 | 48047 |
| Pr774 | #1274 | Vacuum valve open/close signal(M166/M167) | 8048 | 48049 |
| Pr775 | #1275 | Reserved. Do not read or write without confirmation. | 8050 | 48051 |
| Pr776 | #1276 | Reserved. Do not read or write without confirmation. | 8052 | 48053 |
| Pr777 | #1277 | Multi-process 1 open/close signal(M168/M169) | 8054 | 48055 |
| Pr778 | #1278 | Reserved. Do not read or write without confirmation. | 8056 | 48057 |
| Pr779 | #1279 | Reserved. Do not read or write without confirmation. | 8058 | 48059 |
| Pr780 | #1280 | Multi-process 2 open/close signal(M170/M171) | 8060 | 48061 |
| Pr781 | #1281 | Reserved. Do not read or write without confirmation. | 8062 | 48063 |
| Pr782 | #1282 | Reserved. Do not read or write without confirmation. | 8064 | 48065 |
| Pr783 | #1283 | Multi-process 3 open/close signal(M172/M173) | 8066 | 48067 |
| Pr784 | #1284 | Reserved. Do not read or write without confirmation. | 8068 | 48069 |
| Pr785 | #1285 | Reserved. Do not read or write without confirmation. | 8070 | 48071 |
| Pr786 | #1286 | Multi-process 4 open/close signal(M174/M175) | 8072 | 48073 |
| Pr787 | #1287 | Reserved. Do not read or write without confirmation. | 8074 | 48075 |
| Pr788 | #1288 | Reserved. Do not read or write without confirmation. | 8076 | 48077 |
| Pr789 | #1289 | Cooling 1 on/off signal(M176/M177) | 8078 | 48079 |
| Pr790 | #1290 | Reserved. Do not read or write without confirmation. | 8080 | 48081 |
| Pr791 | #1291 | Reserved. Do not read or write without confirmation. | 8082 | 48083 |
| Pr792 | #1292 | Cooling 2 on/off signal(M178/M179) | 8084 | 48085 |
| Pr793 | #1293 | Reserved. Do not read or write without confirmation. | 8086 | 48087 |
| Pr794 | #1294 | Reserved. Do not read or write without confirmation. | 8088 | 48089 |
| Pr795 | #1295 | Servo or analog spindle mode selection (M180/M181) | 8090 | 48091 |
| Pr796 | #1296 | Reserved. Do not read or write without confirmation. | 8092 | 48093 |
| Pr797 | #1297 | Reserved. Do not read or write without confirmation. | 8094 | 48095 |
| Pr798 | #1298 | Reserved. Do not read or write without confirmation. | 8096 | 48097 |
| Pr799 | #1299 | Reserved. Do not read or write without confirmation. | 8098 | 48099 |
| Pr800 | #1300 | Current tool No. | 8100 | 48101 |
| Pr801 | #1301 | Total number of tools | 8102 | 48103 |
| Pr802 | #1302 | Tool magazine type | 8104 | 48105 |
| Pr803 | #1303 | The virtual Tool function turned on? | 8106 | 48107 |
| Pr804 | #1304 | Is the tool change prompt valid? | 8108 | 48109 |
| Pr805 | #1305 | Automatic tool setting after tool change? | 8110 | 48111 |
| Pr806 | #1306 | The highest pos when chang Tool [mm] | 8112 | 48113 |
| Pr807 | #1307 | The low pos when chang Tool [mm] | 8114 | 48115 |
| Pr808 | #1308 | X-axis tool change front Mach position [mm] | 8116 | 48117 |
| Pr809 | #1309 | Y-axis tool change front Mach position [mm] | 8118 | 48119 |
| Pr810 | #1310 | Z-axis tool change front Mach position [mm] | 8120 | 48121 |
| Pr811 | #1311 | Spindle move speed when changing the tool [mm/min] | 8122 | 48123 |
| Pr812 | #1312 | Z-axis lifting speed when changing the tool [mm/min] | 8124 | 48125 |
| Pr813 | #1313 | Move the magazine speed horizontally [mm/min] | 8126 | 48127 |
| Pr814 | #1314 | Spindle lock output delay [ms] | 8128 | 48129 |
| Pr815 | #1315 | Go to the  position before the tool change | 8130 | 48131 |
| Pr816 | #1316 | X mach pos when manually changing the tool [mm] | 8132 | 48133 |
| Pr817 | #1317 | Y mach pos when manually changing the tool [mm] | 8134 | 48135 |
| Pr818 | #1318 | Z mach pos when manually changing the tool [mm] | 8136 | 48137 |
| Pr819 | #1319 | Z axis downward movement speed [mm/min] | 8138 | 48139 |
| Pr820 | #1320 | Pushing start X mach pos [mm] | 8140 | 48141 |
| Pr821 | #1321 | Pushing start Y mach pos [mm] | 8142 | 48143 |
| Pr822 | #1322 | Push delay [ms] | 8144 | 48145 |
| Pr823 | #1323 | Pushing end X mach pos [mm] | 8146 | 48147 |
| Pr824 | #1324 | Pushing end Y mach pos [mm] | 8148 | 48149 |
| Pr825 | #1325 | Pushing completed X mach pos [mm] | 8150 | 48151 |
| Pr826 | #1326 | Pushing completed Y mach pos [mm] | 8152 | 48153 |
| Pr827 | #1327 | Push speed [mm/min] | 8154 | 48155 |
| Pr828 | #1328 | Fourth-axis machine position before tool change [deg] | 8156 | 48157 |
| Pr829 | #1329 | Fifth-axis machine position before tool change [deg] | 8158 | 48159 |
| Pr830 | #1330 | T01 X mach pos [mm] | 8160 | 48161 |
| Pr831 | #1331 | T02 X mach pos [mm] | 8162 | 48163 |
| Pr832 | #1332 | T03 X mach pos [mm] | 8164 | 48165 |
| Pr833 | #1333 | T04 X mach pos [mm] | 8166 | 48167 |
| Pr834 | #1334 | T05 X mach pos [mm] | 8168 | 48169 |
| Pr835 | #1335 | T06 X mach pos [mm] | 8170 | 48171 |
| Pr836 | #1336 | T07 X mach pos [mm] | 8172 | 48173 |
| Pr837 | #1337 | T08 X mach pos [mm] | 8174 | 48175 |
| Pr838 | #1338 | T09 X mach pos [mm] | 8176 | 48177 |
| Pr839 | #1339 | T10 X mach pos [mm] | 8178 | 48179 |
| Pr840 | #1340 | T11 X mach pos [mm] | 8180 | 48181 |
| Pr841 | #1341 | T12 X mach pos [mm] | 8182 | 48183 |
| Pr842 | #1342 | T13 X mach pos [mm] | 8184 | 48185 |
| Pr843 | #1343 | T14 X mach pos [mm] | 8186 | 48187 |
| Pr844 | #1344 | T15 X mach pos [mm] | 8188 | 48189 |
| Pr845 | #1345 | T16 X mach pos [mm] | 8190 | 48191 |
| Pr846 | #1346 | Reserved. Do not read or write without confirmation. | 8192 | 48193 |
| Pr847 | #1347 | Reserved. Do not read or write without confirmation. | 8194 | 48195 |
| Pr848 | #1348 | Reserved. Do not read or write without confirmation. | 8196 | 48197 |
| Pr849 | #1349 | Reserved. Do not read or write without confirmation. | 8198 | 48199 |
| Pr850 | #1350 | T01 Y mach pos [mm] | 8200 | 48201 |
| Pr851 | #1351 | T02 Y mach pos [mm] | 8202 | 48203 |
| Pr852 | #1352 | T03 Y mach pos [mm] | 8204 | 48205 |
| Pr853 | #1353 | T04 Y mach pos [mm] | 8206 | 48207 |
| Pr854 | #1354 | T05 Y mach pos [mm] | 8208 | 48209 |
| Pr855 | #1355 | T06 Y mach pos [mm] | 8210 | 48211 |
| Pr856 | #1356 | T07 Y mach pos [mm] | 8212 | 48213 |
| Pr857 | #1357 | T08 Y mach pos [mm] | 8214 | 48215 |
| Pr858 | #1358 | T09 Y mach pos [mm] | 8216 | 48217 |
| Pr859 | #1359 | T10 Y mach pos [mm] | 8218 | 48219 |
| Pr860 | #1360 | T11 Y mach pos [mm] | 8220 | 48221 |
| Pr861 | #1361 | T12 Y mach pos [mm] | 8222 | 48223 |
| Pr862 | #1362 | T13 Y mach pos [mm] | 8224 | 48225 |
| Pr863 | #1363 | T14 Y mach pos [mm] | 8226 | 48227 |
| Pr864 | #1364 | T15 Y mach pos [mm] | 8228 | 48229 |
| Pr865 | #1365 | T16 Y mach pos [mm] | 8230 | 48231 |
| Pr866 | #1366 | Reserved. Do not read or write without confirmation. | 8232 | 48233 |
| Pr867 | #1367 | Reserved. Do not read or write without confirmation. | 8234 | 48235 |
| Pr868 | #1368 | Reserved. Do not read or write without confirmation. | 8236 | 48237 |
| Pr869 | #1369 | Reserved. Do not read or write without confirmation. | 8238 | 48239 |
| Pr870 | #1370 | T01 Z mach pos [mm] | 8240 | 48241 |
| Pr871 | #1371 | T02 Z mach pos [mm] | 8242 | 48243 |
| Pr872 | #1372 | T03 Z mach pos [mm] | 8244 | 48245 |
| Pr873 | #1373 | T04 Z mach pos [mm] | 8246 | 48247 |
| Pr874 | #1374 | T05 Z mach pos [mm] | 8248 | 48249 |
| Pr875 | #1375 | T06 Z mach pos [mm] | 8250 | 48251 |
| Pr876 | #1376 | T07 Z mach pos [mm] | 8252 | 48253 |
| Pr877 | #1377 | T08 Z mach pos [mm] | 8254 | 48255 |
| Pr878 | #1378 | T09 Z mach pos [mm] | 8256 | 48257 |
| Pr879 | #1379 | T10 Z mach pos [mm] | 8258 | 48259 |
| Pr880 | #1380 | T11 Z mach pos [mm] | 8260 | 48261 |
| Pr881 | #1381 | T12 Z mach pos [mm] | 8262 | 48263 |
| Pr882 | #1382 | T13 Z mach pos [mm] | 8264 | 48265 |
| Pr883 | #1383 | T14 Z mach pos [mm] | 8266 | 48267 |
| Pr884 | #1384 | T15 Z mach pos [mm] | 8268 | 48269 |
| Pr885 | #1385 | T16 Z mach pos [mm] | 8270 | 48271 |
| Pr886 | #1386 | Reserved. Do not read or write without confirmation. | 8272 | 48273 |
| Pr887 | #1387 | Reserved. Do not read or write without confirmation. | 8274 | 48275 |
| Pr888 | #1388 | Reserved. Do not read or write without confirmation. | 8276 | 48277 |
| Pr889 | #1389 | Reserved. Do not read or write without confirmation. | 8278 | 48279 |
| Pr890 | #1390 | T01 X offset [mm] | 8280 | 48281 |
| Pr891 | #1391 | T02 X offset [mm] | 8282 | 48283 |
| Pr892 | #1392 | T03 X offset [mm] | 8284 | 48285 |
| Pr893 | #1393 | T04 X offset [mm] | 8286 | 48287 |
| Pr894 | #1394 | T05 X offset [mm] | 8288 | 48289 |
| Pr895 | #1395 | T06 X offset [mm] | 8290 | 48291 |
| Pr896 | #1396 | T07 X offset [mm] | 8292 | 48293 |
| Pr897 | #1397 | T08 X offset [mm] | 8294 | 48295 |
| Pr898 | #1398 | T09 X offset [mm] | 8296 | 48297 |
| Pr899 | #1399 | T10 X offset [mm] | 8298 | 48299 |
| Pr900 | #1400 | T11 X offset [mm] | 8300 | 48301 |
| Pr901 | #1401 | T12 X offset [mm] | 8302 | 48303 |
| Pr902 | #1402 | T13 X offset [mm] | 8304 | 48305 |
| Pr903 | #1403 | T14 X offset [mm] | 8306 | 48307 |
| Pr904 | #1404 | T15 X offset [mm] | 8308 | 48309 |
| Pr905 | #1405 | T16 X offset [mm] | 8310 | 48311 |
| Pr906 | #1406 | Reserved. Do not read or write without confirmation. | 8312 | 48313 |
| Pr907 | #1407 | Reserved. Do not read or write without confirmation. | 8314 | 48315 |
| Pr908 | #1408 | Reserved. Do not read or write without confirmation. | 8316 | 48317 |
| Pr909 | #1409 | Reserved. Do not read or write without confirmation. | 8318 | 48319 |
| Pr910 | #1410 | T01 Y offset [mm] | 8320 | 48321 |
| Pr911 | #1411 | T02 Y offset [mm] | 8322 | 48323 |
| Pr912 | #1412 | T03 Y offset [mm] | 8324 | 48325 |
| Pr913 | #1413 | T04 Y offset [mm] | 8326 | 48327 |
| Pr914 | #1414 | T05 Y offset [mm] | 8328 | 48329 |
| Pr915 | #1415 | T06 Y offset [mm] | 8330 | 48331 |
| Pr916 | #1416 | T07 Y offset [mm] | 8332 | 48333 |
| Pr917 | #1417 | T08 Y offset [mm] | 8334 | 48335 |
| Pr918 | #1418 | T09 Y offset [mm] | 8336 | 48337 |
| Pr919 | #1419 | T10 Y offset [mm] | 8338 | 48339 |
| Pr920 | #1420 | T11 Y offset [mm] | 8340 | 48341 |
| Pr921 | #1421 | T12 Y offset [mm] | 8342 | 48343 |
| Pr922 | #1422 | T13 Y offset [mm] | 8344 | 48345 |
| Pr923 | #1423 | T14 Y offset [mm] | 8346 | 48347 |
| Pr924 | #1424 | T15 Y offset [mm] | 8348 | 48349 |
| Pr925 | #1425 | T16 Y offset [mm] | 8350 | 48351 |
| Pr926 | #1426 | Reserved. Do not read or write without confirmation. | 8352 | 48353 |
| Pr927 | #1427 | Reserved. Do not read or write without confirmation. | 8354 | 48355 |
| Pr928 | #1428 | Reserved. Do not read or write without confirmation. | 8356 | 48357 |
| Pr929 | #1429 | Reserved. Do not read or write without confirmation. | 8358 | 48359 |
| Pr930 | #1430 | T01 Z offset [mm] | 8360 | 48361 |
| Pr931 | #1431 | T02 Z offset [mm] | 8362 | 48363 |
| Pr932 | #1432 | T03 Z offset [mm] | 8364 | 48365 |
| Pr933 | #1433 | T04 Z offset [mm] | 8366 | 48367 |
| Pr934 | #1434 | T05 Z offset [mm] | 8368 | 48369 |
| Pr935 | #1435 | T06 Z offset [mm] | 8370 | 48371 |
| Pr936 | #1436 | T07 Z offset [mm] | 8372 | 48373 |
| Pr937 | #1437 | T08 Z offset [mm] | 8374 | 48375 |
| Pr938 | #1438 | T09 Z offset [mm] | 8376 | 48377 |
| Pr939 | #1439 | T10 Z offset [mm] | 8378 | 48379 |
| Pr940 | #1440 | T11 Z offset [mm] | 8380 | 48381 |
| Pr941 | #1441 | T12 Z offset [mm] | 8382 | 48383 |
| Pr942 | #1442 | T13 Z offset [mm] | 8384 | 48385 |
| Pr943 | #1443 | T14 Z offset [mm] | 8386 | 48387 |
| Pr944 | #1444 | T15 Z offset [mm] | 8388 | 48389 |
| Pr945 | #1445 | T16 Z offset [mm] | 8390 | 48391 |
| Pr946 | #1446 | Reserved. Do not read or write without confirmation. | 8392 | 48393 |
| Pr947 | #1447 | Reserved. Do not read or write without confirmation. | 8394 | 48395 |
| Pr948 | #1448 | Reserved. Do not read or write without confirmation. | 8396 | 48397 |
| Pr949 | #1449 | Reserved. Do not read or write without confirmation. | 8398 | 48399 |
| Pr950 | #1450 | T1 process file | 8400 | 48401 |
| Pr951 | #1451 | T2 process file | 8402 | 48403 |
| Pr952 | #1452 | T3 process file | 8404 | 48405 |
| Pr953 | #1453 | T4 process file | 8406 | 48407 |
| Pr954 | #1454 | Safety height Z [mm] | 8408 | 48409 |
| Pr955 | #1455 | Starting point Y [mm] | 8410 | 48411 |
| Pr956 | #1456 | Starting point Z [mm] | 8412 | 48413 |
| Pr957 | #1457 | X position 1 [mm] | 8414 | 48415 |
| Pr958 | #1458 | X position 2 [mm] | 8416 | 48417 |
| Pr959 | #1459 | X position 3 [mm] | 8418 | 48419 |
| Pr960 | #1460 | X position 4 [mm] | 8420 | 48421 |
| Pr961 | #1461 | X position 5 [mm] | 8422 | 48423 |
| Pr962 | #1462 | X position 6 [mm] | 8424 | 48425 |
| Pr963 | #1463 | Reserved. Do not read or write without confirmation. | 8426 | 48427 |
| Pr964 | #1464 | Reserved. Do not read or write without confirmation. | 8428 | 48429 |
| Pr965 | #1465 | Tool processing order | 8430 | 48431 |
| Pr966 | #1466 | Pause between tool changes | 8432 | 48433 |
| Pr967 | #1467 | T1 spindle speed [rpm] | 8434 | 48435 |
| Pr968 | #1468 | T2 spindle speed [rpm] | 8436 | 48437 |
| Pr969 | #1469 | T3 spindle speed [rpm] | 8438 | 48439 |
| Pr970 | #1470 | T4 spindle speed [rpm] | 8440 | 48441 |
| Pr971 | #1471 | NC file index No. [camxx.nc] | 8442 | 48443 |
| Pr972 | #1472 | Custom G-code number [Gxx] | 8444 | 48445 |
| Pr973 | #1473 | Virtual tool Z offset 01 [mm] | 8446 | 48447 |
| Pr974 | #1474 | Virtual tool Z offset 02 [mm] | 8448 | 48449 |
| Pr975 | #1475 | Virtual tool Z offset 03 [mm] | 8450 | 48451 |
| Pr976 | #1476 | Virtual tool Z offset 04 [mm] | 8452 | 48453 |
| Pr977 | #1477 | Virtual tool Z offset 05 [mm] | 8454 | 48455 |
| Pr978 | #1478 | Virtual tool Z offset 06 [mm] | 8456 | 48457 |
| Pr979 | #1479 | Virtual tool Z offset 07 [mm] | 8458 | 48459 |
| Pr980 | #1480 | Virtual tool Z offset 08 [mm] | 8460 | 48461 |
| Pr981 | #1481 | Virtual tool Z offset 09 [mm] | 8462 | 48463 |
| Pr982 | #1482 | Virtual tool Z offset 10 [mm] | 8464 | 48465 |
| Pr983 | #1483 | Virtual tool Z offset 11 [mm] | 8466 | 48467 |
| Pr984 | #1484 | Virtual tool Z offset 12 [mm] | 8468 | 48469 |
| Pr985 | #1485 | Virtual tool Z offset 13 [mm] | 8470 | 48471 |
| Pr986 | #1486 | Virtual tool Z offset 14 [mm] | 8472 | 48473 |
| Pr987 | #1487 | Virtual tool Z offset 15 [mm] | 8474 | 48475 |
| Pr988 | #1488 | Virtual tool Z offset 16 [mm] | 8476 | 48477 |
| Pr989 | #1489 | Virtual tool Z offset 17 [mm] | 8478 | 48479 |
| Pr990 | #1490 | Virtual tool Z offset 18 [mm] | 8480 | 48481 |
| Pr991 | #1491 | Virtual tool Z offset 19 [mm] | 8482 | 48483 |
| Pr992 | #1492 | Virtual tool Z offset 20 [mm] | 8484 | 48485 |
| Pr993 | #1493 | Z safety height [mm] | 8486 | 48487 |
| Pr994 | #1494 | Default tool number | 8488 | 48489 |
| Pr995 | #1495 | Reserved. Do not read or write without confirmation. | 8490 | 48491 |
| Pr996 | #1496 | Reserved. Do not read or write without confirmation. | 8492 | 48493 |
| Pr997 | #1497 | Reserved. Do not read or write without confirmation. | 8494 | 48495 |
| Pr998 | #1498 | Reserved. Do not read or write without confirmation. | 8496 | 48497 |
| Pr999 | #1499 | coordinate offset method | 8498 | 48499 |

<a id="cam-parameters"></a>

### CAM teach parameter address index

Pr1000–Pr1499 are CAM teach parameters. Each value is a float32 in two registers, low word first. Pr1100–Pr1499 can be defined by the CAM template. Confirm the definitions for Pr1000–Pr1099 on the actual machine. CAM1 labels apply only to that example template. A Modbus write changes the active value. Use the CAM parameter procedure to save it.

| Parameter | NC macro | Purpose | Zero-based start | 40001 notation |
|---|---|---|---|---|
| Pr1000 | #2500 | Check the CAM template on the machine. | 8500 | 48501 |
| Pr1001 | #2501 | Check the CAM template on the machine. | 8502 | 48503 |
| Pr1002 | #2502 | Check the CAM template on the machine. | 8504 | 48505 |
| Pr1003 | #2503 | Check the CAM template on the machine. | 8506 | 48507 |
| Pr1004 | #2504 | Check the CAM template on the machine. | 8508 | 48509 |
| Pr1005 | #2505 | Check the CAM template on the machine. | 8510 | 48511 |
| Pr1006 | #2506 | Check the CAM template on the machine. | 8512 | 48513 |
| Pr1007 | #2507 | Check the CAM template on the machine. | 8514 | 48515 |
| Pr1008 | #2508 | Check the CAM template on the machine. | 8516 | 48517 |
| Pr1009 | #2509 | Check the CAM template on the machine. | 8518 | 48519 |
| Pr1010 | #2510 | Check the CAM template on the machine. | 8520 | 48521 |
| Pr1011 | #2511 | Check the CAM template on the machine. | 8522 | 48523 |
| Pr1012 | #2512 | Check the CAM template on the machine. | 8524 | 48525 |
| Pr1013 | #2513 | Check the CAM template on the machine. | 8526 | 48527 |
| Pr1014 | #2514 | Check the CAM template on the machine. | 8528 | 48529 |
| Pr1015 | #2515 | Check the CAM template on the machine. | 8530 | 48531 |
| Pr1016 | #2516 | Check the CAM template on the machine. | 8532 | 48533 |
| Pr1017 | #2517 | Check the CAM template on the machine. | 8534 | 48535 |
| Pr1018 | #2518 | Check the CAM template on the machine. | 8536 | 48537 |
| Pr1019 | #2519 | Check the CAM template on the machine. | 8538 | 48539 |
| Pr1020 | #2520 | Check the CAM template on the machine. | 8540 | 48541 |
| Pr1021 | #2521 | Check the CAM template on the machine. | 8542 | 48543 |
| Pr1022 | #2522 | Check the CAM template on the machine. | 8544 | 48545 |
| Pr1023 | #2523 | Check the CAM template on the machine. | 8546 | 48547 |
| Pr1024 | #2524 | Check the CAM template on the machine. | 8548 | 48549 |
| Pr1025 | #2525 | Check the CAM template on the machine. | 8550 | 48551 |
| Pr1026 | #2526 | Check the CAM template on the machine. | 8552 | 48553 |
| Pr1027 | #2527 | Check the CAM template on the machine. | 8554 | 48555 |
| Pr1028 | #2528 | Check the CAM template on the machine. | 8556 | 48557 |
| Pr1029 | #2529 | Check the CAM template on the machine. | 8558 | 48559 |
| Pr1030 | #2530 | Check the CAM template on the machine. | 8560 | 48561 |
| Pr1031 | #2531 | Check the CAM template on the machine. | 8562 | 48563 |
| Pr1032 | #2532 | Check the CAM template on the machine. | 8564 | 48565 |
| Pr1033 | #2533 | Check the CAM template on the machine. | 8566 | 48567 |
| Pr1034 | #2534 | Check the CAM template on the machine. | 8568 | 48569 |
| Pr1035 | #2535 | Check the CAM template on the machine. | 8570 | 48571 |
| Pr1036 | #2536 | Check the CAM template on the machine. | 8572 | 48573 |
| Pr1037 | #2537 | Check the CAM template on the machine. | 8574 | 48575 |
| Pr1038 | #2538 | Check the CAM template on the machine. | 8576 | 48577 |
| Pr1039 | #2539 | Check the CAM template on the machine. | 8578 | 48579 |
| Pr1040 | #2540 | Check the CAM template on the machine. | 8580 | 48581 |
| Pr1041 | #2541 | Check the CAM template on the machine. | 8582 | 48583 |
| Pr1042 | #2542 | Check the CAM template on the machine. | 8584 | 48585 |
| Pr1043 | #2543 | Check the CAM template on the machine. | 8586 | 48587 |
| Pr1044 | #2544 | Check the CAM template on the machine. | 8588 | 48589 |
| Pr1045 | #2545 | Check the CAM template on the machine. | 8590 | 48591 |
| Pr1046 | #2546 | Check the CAM template on the machine. | 8592 | 48593 |
| Pr1047 | #2547 | Check the CAM template on the machine. | 8594 | 48595 |
| Pr1048 | #2548 | Check the CAM template on the machine. | 8596 | 48597 |
| Pr1049 | #2549 | Check the CAM template on the machine. | 8598 | 48599 |
| Pr1050 | #2550 | Check the CAM template on the machine. | 8600 | 48601 |
| Pr1051 | #2551 | Check the CAM template on the machine. | 8602 | 48603 |
| Pr1052 | #2552 | Check the CAM template on the machine. | 8604 | 48605 |
| Pr1053 | #2553 | Check the CAM template on the machine. | 8606 | 48607 |
| Pr1054 | #2554 | Check the CAM template on the machine. | 8608 | 48609 |
| Pr1055 | #2555 | Check the CAM template on the machine. | 8610 | 48611 |
| Pr1056 | #2556 | Check the CAM template on the machine. | 8612 | 48613 |
| Pr1057 | #2557 | Check the CAM template on the machine. | 8614 | 48615 |
| Pr1058 | #2558 | Check the CAM template on the machine. | 8616 | 48617 |
| Pr1059 | #2559 | Check the CAM template on the machine. | 8618 | 48619 |
| Pr1060 | #2560 | Check the CAM template on the machine. | 8620 | 48621 |
| Pr1061 | #2561 | Check the CAM template on the machine. | 8622 | 48623 |
| Pr1062 | #2562 | Check the CAM template on the machine. | 8624 | 48625 |
| Pr1063 | #2563 | Check the CAM template on the machine. | 8626 | 48627 |
| Pr1064 | #2564 | Check the CAM template on the machine. | 8628 | 48629 |
| Pr1065 | #2565 | Check the CAM template on the machine. | 8630 | 48631 |
| Pr1066 | #2566 | Check the CAM template on the machine. | 8632 | 48633 |
| Pr1067 | #2567 | Check the CAM template on the machine. | 8634 | 48635 |
| Pr1068 | #2568 | Check the CAM template on the machine. | 8636 | 48637 |
| Pr1069 | #2569 | Check the CAM template on the machine. | 8638 | 48639 |
| Pr1070 | #2570 | Check the CAM template on the machine. | 8640 | 48641 |
| Pr1071 | #2571 | Check the CAM template on the machine. | 8642 | 48643 |
| Pr1072 | #2572 | Check the CAM template on the machine. | 8644 | 48645 |
| Pr1073 | #2573 | Check the CAM template on the machine. | 8646 | 48647 |
| Pr1074 | #2574 | Check the CAM template on the machine. | 8648 | 48649 |
| Pr1075 | #2575 | Check the CAM template on the machine. | 8650 | 48651 |
| Pr1076 | #2576 | Check the CAM template on the machine. | 8652 | 48653 |
| Pr1077 | #2577 | Check the CAM template on the machine. | 8654 | 48655 |
| Pr1078 | #2578 | Check the CAM template on the machine. | 8656 | 48657 |
| Pr1079 | #2579 | Check the CAM template on the machine. | 8658 | 48659 |
| Pr1080 | #2580 | Check the CAM template on the machine. | 8660 | 48661 |
| Pr1081 | #2581 | Check the CAM template on the machine. | 8662 | 48663 |
| Pr1082 | #2582 | Check the CAM template on the machine. | 8664 | 48665 |
| Pr1083 | #2583 | Check the CAM template on the machine. | 8666 | 48667 |
| Pr1084 | #2584 | Check the CAM template on the machine. | 8668 | 48669 |
| Pr1085 | #2585 | Check the CAM template on the machine. | 8670 | 48671 |
| Pr1086 | #2586 | Check the CAM template on the machine. | 8672 | 48673 |
| Pr1087 | #2587 | Check the CAM template on the machine. | 8674 | 48675 |
| Pr1088 | #2588 | Check the CAM template on the machine. | 8676 | 48677 |
| Pr1089 | #2589 | Check the CAM template on the machine. | 8678 | 48679 |
| Pr1090 | #2590 | Check the CAM template on the machine. | 8680 | 48681 |
| Pr1091 | #2591 | Check the CAM template on the machine. | 8682 | 48683 |
| Pr1092 | #2592 | Check the CAM template on the machine. | 8684 | 48685 |
| Pr1093 | #2593 | Check the CAM template on the machine. | 8686 | 48687 |
| Pr1094 | #2594 | Check the CAM template on the machine. | 8688 | 48689 |
| Pr1095 | #2595 | Check the CAM template on the machine. | 8690 | 48691 |
| Pr1096 | #2596 | Check the CAM template on the machine. | 8692 | 48693 |
| Pr1097 | #2597 | Check the CAM template on the machine. | 8694 | 48695 |
| Pr1098 | #2598 | Check the CAM template on the machine. | 8696 | 48697 |
| Pr1099 | #2599 | Check the CAM template on the machine. | 8698 | 48699 |
| Pr1100 | #2600 | CAM1 example: absolute X target position [mm] | 8700 | 48701 |
| Pr1101 | #2601 | CAM1 example: dwell time [ms] | 8702 | 48703 |
| Pr1102 | #2602 | CAM1 example: round-trip feed rate [mm/min] | 8704 | 48705 |
| Pr1103 | #2603 | Defined by the CAM template. | 8706 | 48707 |
| Pr1104 | #2604 | Defined by the CAM template. | 8708 | 48709 |
| Pr1105 | #2605 | Defined by the CAM template. | 8710 | 48711 |
| Pr1106 | #2606 | Defined by the CAM template. | 8712 | 48713 |
| Pr1107 | #2607 | Defined by the CAM template. | 8714 | 48715 |
| Pr1108 | #2608 | Defined by the CAM template. | 8716 | 48717 |
| Pr1109 | #2609 | Defined by the CAM template. | 8718 | 48719 |
| Pr1110 | #2610 | Defined by the CAM template. | 8720 | 48721 |
| Pr1111 | #2611 | Defined by the CAM template. | 8722 | 48723 |
| Pr1112 | #2612 | Defined by the CAM template. | 8724 | 48725 |
| Pr1113 | #2613 | Defined by the CAM template. | 8726 | 48727 |
| Pr1114 | #2614 | Defined by the CAM template. | 8728 | 48729 |
| Pr1115 | #2615 | Defined by the CAM template. | 8730 | 48731 |
| Pr1116 | #2616 | Defined by the CAM template. | 8732 | 48733 |
| Pr1117 | #2617 | Defined by the CAM template. | 8734 | 48735 |
| Pr1118 | #2618 | Defined by the CAM template. | 8736 | 48737 |
| Pr1119 | #2619 | Defined by the CAM template. | 8738 | 48739 |
| Pr1120 | #2620 | Defined by the CAM template. | 8740 | 48741 |
| Pr1121 | #2621 | Defined by the CAM template. | 8742 | 48743 |
| Pr1122 | #2622 | Defined by the CAM template. | 8744 | 48745 |
| Pr1123 | #2623 | Defined by the CAM template. | 8746 | 48747 |
| Pr1124 | #2624 | Defined by the CAM template. | 8748 | 48749 |
| Pr1125 | #2625 | Defined by the CAM template. | 8750 | 48751 |
| Pr1126 | #2626 | Defined by the CAM template. | 8752 | 48753 |
| Pr1127 | #2627 | Defined by the CAM template. | 8754 | 48755 |
| Pr1128 | #2628 | Defined by the CAM template. | 8756 | 48757 |
| Pr1129 | #2629 | Defined by the CAM template. | 8758 | 48759 |
| Pr1130 | #2630 | Defined by the CAM template. | 8760 | 48761 |
| Pr1131 | #2631 | Defined by the CAM template. | 8762 | 48763 |
| Pr1132 | #2632 | Defined by the CAM template. | 8764 | 48765 |
| Pr1133 | #2633 | Defined by the CAM template. | 8766 | 48767 |
| Pr1134 | #2634 | Defined by the CAM template. | 8768 | 48769 |
| Pr1135 | #2635 | Defined by the CAM template. | 8770 | 48771 |
| Pr1136 | #2636 | Defined by the CAM template. | 8772 | 48773 |
| Pr1137 | #2637 | Defined by the CAM template. | 8774 | 48775 |
| Pr1138 | #2638 | Defined by the CAM template. | 8776 | 48777 |
| Pr1139 | #2639 | Defined by the CAM template. | 8778 | 48779 |
| Pr1140 | #2640 | Defined by the CAM template. | 8780 | 48781 |
| Pr1141 | #2641 | Defined by the CAM template. | 8782 | 48783 |
| Pr1142 | #2642 | Defined by the CAM template. | 8784 | 48785 |
| Pr1143 | #2643 | Defined by the CAM template. | 8786 | 48787 |
| Pr1144 | #2644 | Defined by the CAM template. | 8788 | 48789 |
| Pr1145 | #2645 | Defined by the CAM template. | 8790 | 48791 |
| Pr1146 | #2646 | Defined by the CAM template. | 8792 | 48793 |
| Pr1147 | #2647 | Defined by the CAM template. | 8794 | 48795 |
| Pr1148 | #2648 | Defined by the CAM template. | 8796 | 48797 |
| Pr1149 | #2649 | Defined by the CAM template. | 8798 | 48799 |
| Pr1150 | #2650 | Defined by the CAM template. | 8800 | 48801 |
| Pr1151 | #2651 | Defined by the CAM template. | 8802 | 48803 |
| Pr1152 | #2652 | Defined by the CAM template. | 8804 | 48805 |
| Pr1153 | #2653 | Defined by the CAM template. | 8806 | 48807 |
| Pr1154 | #2654 | Defined by the CAM template. | 8808 | 48809 |
| Pr1155 | #2655 | Defined by the CAM template. | 8810 | 48811 |
| Pr1156 | #2656 | Defined by the CAM template. | 8812 | 48813 |
| Pr1157 | #2657 | Defined by the CAM template. | 8814 | 48815 |
| Pr1158 | #2658 | Defined by the CAM template. | 8816 | 48817 |
| Pr1159 | #2659 | Defined by the CAM template. | 8818 | 48819 |
| Pr1160 | #2660 | Defined by the CAM template. | 8820 | 48821 |
| Pr1161 | #2661 | Defined by the CAM template. | 8822 | 48823 |
| Pr1162 | #2662 | Defined by the CAM template. | 8824 | 48825 |
| Pr1163 | #2663 | Defined by the CAM template. | 8826 | 48827 |
| Pr1164 | #2664 | Defined by the CAM template. | 8828 | 48829 |
| Pr1165 | #2665 | Defined by the CAM template. | 8830 | 48831 |
| Pr1166 | #2666 | Defined by the CAM template. | 8832 | 48833 |
| Pr1167 | #2667 | Defined by the CAM template. | 8834 | 48835 |
| Pr1168 | #2668 | Defined by the CAM template. | 8836 | 48837 |
| Pr1169 | #2669 | Defined by the CAM template. | 8838 | 48839 |
| Pr1170 | #2670 | Defined by the CAM template. | 8840 | 48841 |
| Pr1171 | #2671 | Defined by the CAM template. | 8842 | 48843 |
| Pr1172 | #2672 | Defined by the CAM template. | 8844 | 48845 |
| Pr1173 | #2673 | Defined by the CAM template. | 8846 | 48847 |
| Pr1174 | #2674 | Defined by the CAM template. | 8848 | 48849 |
| Pr1175 | #2675 | Defined by the CAM template. | 8850 | 48851 |
| Pr1176 | #2676 | Defined by the CAM template. | 8852 | 48853 |
| Pr1177 | #2677 | Defined by the CAM template. | 8854 | 48855 |
| Pr1178 | #2678 | Defined by the CAM template. | 8856 | 48857 |
| Pr1179 | #2679 | Defined by the CAM template. | 8858 | 48859 |
| Pr1180 | #2680 | Defined by the CAM template. | 8860 | 48861 |
| Pr1181 | #2681 | Defined by the CAM template. | 8862 | 48863 |
| Pr1182 | #2682 | Defined by the CAM template. | 8864 | 48865 |
| Pr1183 | #2683 | Defined by the CAM template. | 8866 | 48867 |
| Pr1184 | #2684 | Defined by the CAM template. | 8868 | 48869 |
| Pr1185 | #2685 | Defined by the CAM template. | 8870 | 48871 |
| Pr1186 | #2686 | Defined by the CAM template. | 8872 | 48873 |
| Pr1187 | #2687 | Defined by the CAM template. | 8874 | 48875 |
| Pr1188 | #2688 | Defined by the CAM template. | 8876 | 48877 |
| Pr1189 | #2689 | Defined by the CAM template. | 8878 | 48879 |
| Pr1190 | #2690 | Defined by the CAM template. | 8880 | 48881 |
| Pr1191 | #2691 | Defined by the CAM template. | 8882 | 48883 |
| Pr1192 | #2692 | Defined by the CAM template. | 8884 | 48885 |
| Pr1193 | #2693 | Defined by the CAM template. | 8886 | 48887 |
| Pr1194 | #2694 | Defined by the CAM template. | 8888 | 48889 |
| Pr1195 | #2695 | Defined by the CAM template. | 8890 | 48891 |
| Pr1196 | #2696 | Defined by the CAM template. | 8892 | 48893 |
| Pr1197 | #2697 | Defined by the CAM template. | 8894 | 48895 |
| Pr1198 | #2698 | Defined by the CAM template. | 8896 | 48897 |
| Pr1199 | #2699 | Defined by the CAM template. | 8898 | 48899 |
| Pr1200 | #2700 | Defined by the CAM template. | 8900 | 48901 |
| Pr1201 | #2701 | Defined by the CAM template. | 8902 | 48903 |
| Pr1202 | #2702 | Defined by the CAM template. | 8904 | 48905 |
| Pr1203 | #2703 | Defined by the CAM template. | 8906 | 48907 |
| Pr1204 | #2704 | Defined by the CAM template. | 8908 | 48909 |
| Pr1205 | #2705 | Defined by the CAM template. | 8910 | 48911 |
| Pr1206 | #2706 | Defined by the CAM template. | 8912 | 48913 |
| Pr1207 | #2707 | Defined by the CAM template. | 8914 | 48915 |
| Pr1208 | #2708 | Defined by the CAM template. | 8916 | 48917 |
| Pr1209 | #2709 | Defined by the CAM template. | 8918 | 48919 |
| Pr1210 | #2710 | Defined by the CAM template. | 8920 | 48921 |
| Pr1211 | #2711 | Defined by the CAM template. | 8922 | 48923 |
| Pr1212 | #2712 | Defined by the CAM template. | 8924 | 48925 |
| Pr1213 | #2713 | Defined by the CAM template. | 8926 | 48927 |
| Pr1214 | #2714 | Defined by the CAM template. | 8928 | 48929 |
| Pr1215 | #2715 | Defined by the CAM template. | 8930 | 48931 |
| Pr1216 | #2716 | Defined by the CAM template. | 8932 | 48933 |
| Pr1217 | #2717 | Defined by the CAM template. | 8934 | 48935 |
| Pr1218 | #2718 | Defined by the CAM template. | 8936 | 48937 |
| Pr1219 | #2719 | Defined by the CAM template. | 8938 | 48939 |
| Pr1220 | #2720 | Defined by the CAM template. | 8940 | 48941 |
| Pr1221 | #2721 | Defined by the CAM template. | 8942 | 48943 |
| Pr1222 | #2722 | Defined by the CAM template. | 8944 | 48945 |
| Pr1223 | #2723 | Defined by the CAM template. | 8946 | 48947 |
| Pr1224 | #2724 | Defined by the CAM template. | 8948 | 48949 |
| Pr1225 | #2725 | Defined by the CAM template. | 8950 | 48951 |
| Pr1226 | #2726 | Defined by the CAM template. | 8952 | 48953 |
| Pr1227 | #2727 | Defined by the CAM template. | 8954 | 48955 |
| Pr1228 | #2728 | Defined by the CAM template. | 8956 | 48957 |
| Pr1229 | #2729 | Defined by the CAM template. | 8958 | 48959 |
| Pr1230 | #2730 | Defined by the CAM template. | 8960 | 48961 |
| Pr1231 | #2731 | Defined by the CAM template. | 8962 | 48963 |
| Pr1232 | #2732 | Defined by the CAM template. | 8964 | 48965 |
| Pr1233 | #2733 | Defined by the CAM template. | 8966 | 48967 |
| Pr1234 | #2734 | Defined by the CAM template. | 8968 | 48969 |
| Pr1235 | #2735 | Defined by the CAM template. | 8970 | 48971 |
| Pr1236 | #2736 | Defined by the CAM template. | 8972 | 48973 |
| Pr1237 | #2737 | Defined by the CAM template. | 8974 | 48975 |
| Pr1238 | #2738 | Defined by the CAM template. | 8976 | 48977 |
| Pr1239 | #2739 | Defined by the CAM template. | 8978 | 48979 |
| Pr1240 | #2740 | Defined by the CAM template. | 8980 | 48981 |
| Pr1241 | #2741 | Defined by the CAM template. | 8982 | 48983 |
| Pr1242 | #2742 | Defined by the CAM template. | 8984 | 48985 |
| Pr1243 | #2743 | Defined by the CAM template. | 8986 | 48987 |
| Pr1244 | #2744 | Defined by the CAM template. | 8988 | 48989 |
| Pr1245 | #2745 | Defined by the CAM template. | 8990 | 48991 |
| Pr1246 | #2746 | Defined by the CAM template. | 8992 | 48993 |
| Pr1247 | #2747 | Defined by the CAM template. | 8994 | 48995 |
| Pr1248 | #2748 | Defined by the CAM template. | 8996 | 48997 |
| Pr1249 | #2749 | Defined by the CAM template. | 8998 | 48999 |
| Pr1250 | #2750 | Defined by the CAM template. | 9000 | 49001 |
| Pr1251 | #2751 | Defined by the CAM template. | 9002 | 49003 |
| Pr1252 | #2752 | Defined by the CAM template. | 9004 | 49005 |
| Pr1253 | #2753 | Defined by the CAM template. | 9006 | 49007 |
| Pr1254 | #2754 | Defined by the CAM template. | 9008 | 49009 |
| Pr1255 | #2755 | Defined by the CAM template. | 9010 | 49011 |
| Pr1256 | #2756 | Defined by the CAM template. | 9012 | 49013 |
| Pr1257 | #2757 | Defined by the CAM template. | 9014 | 49015 |
| Pr1258 | #2758 | Defined by the CAM template. | 9016 | 49017 |
| Pr1259 | #2759 | Defined by the CAM template. | 9018 | 49019 |
| Pr1260 | #2760 | Defined by the CAM template. | 9020 | 49021 |
| Pr1261 | #2761 | Defined by the CAM template. | 9022 | 49023 |
| Pr1262 | #2762 | Defined by the CAM template. | 9024 | 49025 |
| Pr1263 | #2763 | Defined by the CAM template. | 9026 | 49027 |
| Pr1264 | #2764 | Defined by the CAM template. | 9028 | 49029 |
| Pr1265 | #2765 | Defined by the CAM template. | 9030 | 49031 |
| Pr1266 | #2766 | Defined by the CAM template. | 9032 | 49033 |
| Pr1267 | #2767 | Defined by the CAM template. | 9034 | 49035 |
| Pr1268 | #2768 | Defined by the CAM template. | 9036 | 49037 |
| Pr1269 | #2769 | Defined by the CAM template. | 9038 | 49039 |
| Pr1270 | #2770 | Defined by the CAM template. | 9040 | 49041 |
| Pr1271 | #2771 | Defined by the CAM template. | 9042 | 49043 |
| Pr1272 | #2772 | Defined by the CAM template. | 9044 | 49045 |
| Pr1273 | #2773 | Defined by the CAM template. | 9046 | 49047 |
| Pr1274 | #2774 | Defined by the CAM template. | 9048 | 49049 |
| Pr1275 | #2775 | Defined by the CAM template. | 9050 | 49051 |
| Pr1276 | #2776 | Defined by the CAM template. | 9052 | 49053 |
| Pr1277 | #2777 | Defined by the CAM template. | 9054 | 49055 |
| Pr1278 | #2778 | Defined by the CAM template. | 9056 | 49057 |
| Pr1279 | #2779 | Defined by the CAM template. | 9058 | 49059 |
| Pr1280 | #2780 | Defined by the CAM template. | 9060 | 49061 |
| Pr1281 | #2781 | Defined by the CAM template. | 9062 | 49063 |
| Pr1282 | #2782 | Defined by the CAM template. | 9064 | 49065 |
| Pr1283 | #2783 | Defined by the CAM template. | 9066 | 49067 |
| Pr1284 | #2784 | Defined by the CAM template. | 9068 | 49069 |
| Pr1285 | #2785 | Defined by the CAM template. | 9070 | 49071 |
| Pr1286 | #2786 | Defined by the CAM template. | 9072 | 49073 |
| Pr1287 | #2787 | Defined by the CAM template. | 9074 | 49075 |
| Pr1288 | #2788 | Defined by the CAM template. | 9076 | 49077 |
| Pr1289 | #2789 | Defined by the CAM template. | 9078 | 49079 |
| Pr1290 | #2790 | Defined by the CAM template. | 9080 | 49081 |
| Pr1291 | #2791 | Defined by the CAM template. | 9082 | 49083 |
| Pr1292 | #2792 | Defined by the CAM template. | 9084 | 49085 |
| Pr1293 | #2793 | Defined by the CAM template. | 9086 | 49087 |
| Pr1294 | #2794 | Defined by the CAM template. | 9088 | 49089 |
| Pr1295 | #2795 | Defined by the CAM template. | 9090 | 49091 |
| Pr1296 | #2796 | Defined by the CAM template. | 9092 | 49093 |
| Pr1297 | #2797 | Defined by the CAM template. | 9094 | 49095 |
| Pr1298 | #2798 | Defined by the CAM template. | 9096 | 49097 |
| Pr1299 | #2799 | Defined by the CAM template. | 9098 | 49099 |
| Pr1300 | #2800 | Defined by the CAM template. | 9100 | 49101 |
| Pr1301 | #2801 | Defined by the CAM template. | 9102 | 49103 |
| Pr1302 | #2802 | Defined by the CAM template. | 9104 | 49105 |
| Pr1303 | #2803 | Defined by the CAM template. | 9106 | 49107 |
| Pr1304 | #2804 | Defined by the CAM template. | 9108 | 49109 |
| Pr1305 | #2805 | Defined by the CAM template. | 9110 | 49111 |
| Pr1306 | #2806 | Defined by the CAM template. | 9112 | 49113 |
| Pr1307 | #2807 | Defined by the CAM template. | 9114 | 49115 |
| Pr1308 | #2808 | Defined by the CAM template. | 9116 | 49117 |
| Pr1309 | #2809 | Defined by the CAM template. | 9118 | 49119 |
| Pr1310 | #2810 | Defined by the CAM template. | 9120 | 49121 |
| Pr1311 | #2811 | Defined by the CAM template. | 9122 | 49123 |
| Pr1312 | #2812 | Defined by the CAM template. | 9124 | 49125 |
| Pr1313 | #2813 | Defined by the CAM template. | 9126 | 49127 |
| Pr1314 | #2814 | Defined by the CAM template. | 9128 | 49129 |
| Pr1315 | #2815 | Defined by the CAM template. | 9130 | 49131 |
| Pr1316 | #2816 | Defined by the CAM template. | 9132 | 49133 |
| Pr1317 | #2817 | Defined by the CAM template. | 9134 | 49135 |
| Pr1318 | #2818 | Defined by the CAM template. | 9136 | 49137 |
| Pr1319 | #2819 | Defined by the CAM template. | 9138 | 49139 |
| Pr1320 | #2820 | Defined by the CAM template. | 9140 | 49141 |
| Pr1321 | #2821 | Defined by the CAM template. | 9142 | 49143 |
| Pr1322 | #2822 | Defined by the CAM template. | 9144 | 49145 |
| Pr1323 | #2823 | Defined by the CAM template. | 9146 | 49147 |
| Pr1324 | #2824 | Defined by the CAM template. | 9148 | 49149 |
| Pr1325 | #2825 | Defined by the CAM template. | 9150 | 49151 |
| Pr1326 | #2826 | Defined by the CAM template. | 9152 | 49153 |
| Pr1327 | #2827 | Defined by the CAM template. | 9154 | 49155 |
| Pr1328 | #2828 | Defined by the CAM template. | 9156 | 49157 |
| Pr1329 | #2829 | Defined by the CAM template. | 9158 | 49159 |
| Pr1330 | #2830 | Defined by the CAM template. | 9160 | 49161 |
| Pr1331 | #2831 | Defined by the CAM template. | 9162 | 49163 |
| Pr1332 | #2832 | Defined by the CAM template. | 9164 | 49165 |
| Pr1333 | #2833 | Defined by the CAM template. | 9166 | 49167 |
| Pr1334 | #2834 | Defined by the CAM template. | 9168 | 49169 |
| Pr1335 | #2835 | Defined by the CAM template. | 9170 | 49171 |
| Pr1336 | #2836 | Defined by the CAM template. | 9172 | 49173 |
| Pr1337 | #2837 | Defined by the CAM template. | 9174 | 49175 |
| Pr1338 | #2838 | Defined by the CAM template. | 9176 | 49177 |
| Pr1339 | #2839 | Defined by the CAM template. | 9178 | 49179 |
| Pr1340 | #2840 | Defined by the CAM template. | 9180 | 49181 |
| Pr1341 | #2841 | Defined by the CAM template. | 9182 | 49183 |
| Pr1342 | #2842 | Defined by the CAM template. | 9184 | 49185 |
| Pr1343 | #2843 | Defined by the CAM template. | 9186 | 49187 |
| Pr1344 | #2844 | Defined by the CAM template. | 9188 | 49189 |
| Pr1345 | #2845 | Defined by the CAM template. | 9190 | 49191 |
| Pr1346 | #2846 | Defined by the CAM template. | 9192 | 49193 |
| Pr1347 | #2847 | Defined by the CAM template. | 9194 | 49195 |
| Pr1348 | #2848 | Defined by the CAM template. | 9196 | 49197 |
| Pr1349 | #2849 | Defined by the CAM template. | 9198 | 49199 |
| Pr1350 | #2850 | Defined by the CAM template. | 9200 | 49201 |
| Pr1351 | #2851 | Defined by the CAM template. | 9202 | 49203 |
| Pr1352 | #2852 | Defined by the CAM template. | 9204 | 49205 |
| Pr1353 | #2853 | Defined by the CAM template. | 9206 | 49207 |
| Pr1354 | #2854 | Defined by the CAM template. | 9208 | 49209 |
| Pr1355 | #2855 | Defined by the CAM template. | 9210 | 49211 |
| Pr1356 | #2856 | Defined by the CAM template. | 9212 | 49213 |
| Pr1357 | #2857 | Defined by the CAM template. | 9214 | 49215 |
| Pr1358 | #2858 | Defined by the CAM template. | 9216 | 49217 |
| Pr1359 | #2859 | Defined by the CAM template. | 9218 | 49219 |
| Pr1360 | #2860 | Defined by the CAM template. | 9220 | 49221 |
| Pr1361 | #2861 | Defined by the CAM template. | 9222 | 49223 |
| Pr1362 | #2862 | Defined by the CAM template. | 9224 | 49225 |
| Pr1363 | #2863 | Defined by the CAM template. | 9226 | 49227 |
| Pr1364 | #2864 | Defined by the CAM template. | 9228 | 49229 |
| Pr1365 | #2865 | Defined by the CAM template. | 9230 | 49231 |
| Pr1366 | #2866 | Defined by the CAM template. | 9232 | 49233 |
| Pr1367 | #2867 | Defined by the CAM template. | 9234 | 49235 |
| Pr1368 | #2868 | Defined by the CAM template. | 9236 | 49237 |
| Pr1369 | #2869 | Defined by the CAM template. | 9238 | 49239 |
| Pr1370 | #2870 | Defined by the CAM template. | 9240 | 49241 |
| Pr1371 | #2871 | Defined by the CAM template. | 9242 | 49243 |
| Pr1372 | #2872 | Defined by the CAM template. | 9244 | 49245 |
| Pr1373 | #2873 | Defined by the CAM template. | 9246 | 49247 |
| Pr1374 | #2874 | Defined by the CAM template. | 9248 | 49249 |
| Pr1375 | #2875 | Defined by the CAM template. | 9250 | 49251 |
| Pr1376 | #2876 | Defined by the CAM template. | 9252 | 49253 |
| Pr1377 | #2877 | Defined by the CAM template. | 9254 | 49255 |
| Pr1378 | #2878 | Defined by the CAM template. | 9256 | 49257 |
| Pr1379 | #2879 | Defined by the CAM template. | 9258 | 49259 |
| Pr1380 | #2880 | Defined by the CAM template. | 9260 | 49261 |
| Pr1381 | #2881 | Defined by the CAM template. | 9262 | 49263 |
| Pr1382 | #2882 | Defined by the CAM template. | 9264 | 49265 |
| Pr1383 | #2883 | Defined by the CAM template. | 9266 | 49267 |
| Pr1384 | #2884 | Defined by the CAM template. | 9268 | 49269 |
| Pr1385 | #2885 | Defined by the CAM template. | 9270 | 49271 |
| Pr1386 | #2886 | Defined by the CAM template. | 9272 | 49273 |
| Pr1387 | #2887 | Defined by the CAM template. | 9274 | 49275 |
| Pr1388 | #2888 | Defined by the CAM template. | 9276 | 49277 |
| Pr1389 | #2889 | Defined by the CAM template. | 9278 | 49279 |
| Pr1390 | #2890 | Defined by the CAM template. | 9280 | 49281 |
| Pr1391 | #2891 | Defined by the CAM template. | 9282 | 49283 |
| Pr1392 | #2892 | Defined by the CAM template. | 9284 | 49285 |
| Pr1393 | #2893 | Defined by the CAM template. | 9286 | 49287 |
| Pr1394 | #2894 | Defined by the CAM template. | 9288 | 49289 |
| Pr1395 | #2895 | Defined by the CAM template. | 9290 | 49291 |
| Pr1396 | #2896 | Defined by the CAM template. | 9292 | 49293 |
| Pr1397 | #2897 | Defined by the CAM template. | 9294 | 49295 |
| Pr1398 | #2898 | Defined by the CAM template. | 9296 | 49297 |
| Pr1399 | #2899 | Defined by the CAM template. | 9298 | 49299 |
| Pr1400 | #2900 | Defined by the CAM template. | 9300 | 49301 |
| Pr1401 | #2901 | Defined by the CAM template. | 9302 | 49303 |
| Pr1402 | #2902 | Defined by the CAM template. | 9304 | 49305 |
| Pr1403 | #2903 | Defined by the CAM template. | 9306 | 49307 |
| Pr1404 | #2904 | Defined by the CAM template. | 9308 | 49309 |
| Pr1405 | #2905 | Defined by the CAM template. | 9310 | 49311 |
| Pr1406 | #2906 | Defined by the CAM template. | 9312 | 49313 |
| Pr1407 | #2907 | Defined by the CAM template. | 9314 | 49315 |
| Pr1408 | #2908 | Defined by the CAM template. | 9316 | 49317 |
| Pr1409 | #2909 | Defined by the CAM template. | 9318 | 49319 |
| Pr1410 | #2910 | Defined by the CAM template. | 9320 | 49321 |
| Pr1411 | #2911 | Defined by the CAM template. | 9322 | 49323 |
| Pr1412 | #2912 | Defined by the CAM template. | 9324 | 49325 |
| Pr1413 | #2913 | Defined by the CAM template. | 9326 | 49327 |
| Pr1414 | #2914 | Defined by the CAM template. | 9328 | 49329 |
| Pr1415 | #2915 | Defined by the CAM template. | 9330 | 49331 |
| Pr1416 | #2916 | Defined by the CAM template. | 9332 | 49333 |
| Pr1417 | #2917 | Defined by the CAM template. | 9334 | 49335 |
| Pr1418 | #2918 | Defined by the CAM template. | 9336 | 49337 |
| Pr1419 | #2919 | Defined by the CAM template. | 9338 | 49339 |
| Pr1420 | #2920 | Defined by the CAM template. | 9340 | 49341 |
| Pr1421 | #2921 | Defined by the CAM template. | 9342 | 49343 |
| Pr1422 | #2922 | Defined by the CAM template. | 9344 | 49345 |
| Pr1423 | #2923 | Defined by the CAM template. | 9346 | 49347 |
| Pr1424 | #2924 | Defined by the CAM template. | 9348 | 49349 |
| Pr1425 | #2925 | Defined by the CAM template. | 9350 | 49351 |
| Pr1426 | #2926 | Defined by the CAM template. | 9352 | 49353 |
| Pr1427 | #2927 | Defined by the CAM template. | 9354 | 49355 |
| Pr1428 | #2928 | Defined by the CAM template. | 9356 | 49357 |
| Pr1429 | #2929 | Defined by the CAM template. | 9358 | 49359 |
| Pr1430 | #2930 | Defined by the CAM template. | 9360 | 49361 |
| Pr1431 | #2931 | Defined by the CAM template. | 9362 | 49363 |
| Pr1432 | #2932 | Defined by the CAM template. | 9364 | 49365 |
| Pr1433 | #2933 | Defined by the CAM template. | 9366 | 49367 |
| Pr1434 | #2934 | Defined by the CAM template. | 9368 | 49369 |
| Pr1435 | #2935 | Defined by the CAM template. | 9370 | 49371 |
| Pr1436 | #2936 | Defined by the CAM template. | 9372 | 49373 |
| Pr1437 | #2937 | Defined by the CAM template. | 9374 | 49375 |
| Pr1438 | #2938 | Defined by the CAM template. | 9376 | 49377 |
| Pr1439 | #2939 | Defined by the CAM template. | 9378 | 49379 |
| Pr1440 | #2940 | Defined by the CAM template. | 9380 | 49381 |
| Pr1441 | #2941 | Defined by the CAM template. | 9382 | 49383 |
| Pr1442 | #2942 | Defined by the CAM template. | 9384 | 49385 |
| Pr1443 | #2943 | Defined by the CAM template. | 9386 | 49387 |
| Pr1444 | #2944 | Defined by the CAM template. | 9388 | 49389 |
| Pr1445 | #2945 | Defined by the CAM template. | 9390 | 49391 |
| Pr1446 | #2946 | Defined by the CAM template. | 9392 | 49393 |
| Pr1447 | #2947 | Defined by the CAM template. | 9394 | 49395 |
| Pr1448 | #2948 | Defined by the CAM template. | 9396 | 49397 |
| Pr1449 | #2949 | Defined by the CAM template. | 9398 | 49399 |
| Pr1450 | #2950 | Defined by the CAM template. | 9400 | 49401 |
| Pr1451 | #2951 | Defined by the CAM template. | 9402 | 49403 |
| Pr1452 | #2952 | Defined by the CAM template. | 9404 | 49405 |
| Pr1453 | #2953 | Defined by the CAM template. | 9406 | 49407 |
| Pr1454 | #2954 | Defined by the CAM template. | 9408 | 49409 |
| Pr1455 | #2955 | Defined by the CAM template. | 9410 | 49411 |
| Pr1456 | #2956 | Defined by the CAM template. | 9412 | 49413 |
| Pr1457 | #2957 | Defined by the CAM template. | 9414 | 49415 |
| Pr1458 | #2958 | Defined by the CAM template. | 9416 | 49417 |
| Pr1459 | #2959 | Defined by the CAM template. | 9418 | 49419 |
| Pr1460 | #2960 | Defined by the CAM template. | 9420 | 49421 |
| Pr1461 | #2961 | Defined by the CAM template. | 9422 | 49423 |
| Pr1462 | #2962 | Defined by the CAM template. | 9424 | 49425 |
| Pr1463 | #2963 | Defined by the CAM template. | 9426 | 49427 |
| Pr1464 | #2964 | Defined by the CAM template. | 9428 | 49429 |
| Pr1465 | #2965 | Defined by the CAM template. | 9430 | 49431 |
| Pr1466 | #2966 | Defined by the CAM template. | 9432 | 49433 |
| Pr1467 | #2967 | Defined by the CAM template. | 9434 | 49435 |
| Pr1468 | #2968 | Defined by the CAM template. | 9436 | 49437 |
| Pr1469 | #2969 | Defined by the CAM template. | 9438 | 49439 |
| Pr1470 | #2970 | Defined by the CAM template. | 9440 | 49441 |
| Pr1471 | #2971 | Defined by the CAM template. | 9442 | 49443 |
| Pr1472 | #2972 | Defined by the CAM template. | 9444 | 49445 |
| Pr1473 | #2973 | Defined by the CAM template. | 9446 | 49447 |
| Pr1474 | #2974 | Defined by the CAM template. | 9448 | 49449 |
| Pr1475 | #2975 | Defined by the CAM template. | 9450 | 49451 |
| Pr1476 | #2976 | Defined by the CAM template. | 9452 | 49453 |
| Pr1477 | #2977 | Defined by the CAM template. | 9454 | 49455 |
| Pr1478 | #2978 | Defined by the CAM template. | 9456 | 49457 |
| Pr1479 | #2979 | Defined by the CAM template. | 9458 | 49459 |
| Pr1480 | #2980 | Defined by the CAM template. | 9460 | 49461 |
| Pr1481 | #2981 | Defined by the CAM template. | 9462 | 49463 |
| Pr1482 | #2982 | Defined by the CAM template. | 9464 | 49465 |
| Pr1483 | #2983 | Defined by the CAM template. | 9466 | 49467 |
| Pr1484 | #2984 | Defined by the CAM template. | 9468 | 49469 |
| Pr1485 | #2985 | Defined by the CAM template. | 9470 | 49471 |
| Pr1486 | #2986 | Defined by the CAM template. | 9472 | 49473 |
| Pr1487 | #2987 | Defined by the CAM template. | 9474 | 49475 |
| Pr1488 | #2988 | Defined by the CAM template. | 9476 | 49477 |
| Pr1489 | #2989 | Defined by the CAM template. | 9478 | 49479 |
| Pr1490 | #2990 | Defined by the CAM template. | 9480 | 49481 |
| Pr1491 | #2991 | Defined by the CAM template. | 9482 | 49483 |
| Pr1492 | #2992 | Defined by the CAM template. | 9484 | 49485 |
| Pr1493 | #2993 | Defined by the CAM template. | 9486 | 49487 |
| Pr1494 | #2994 | Defined by the CAM template. | 9488 | 49489 |
| Pr1495 | #2995 | Defined by the CAM template. | 9490 | 49491 |
| Pr1496 | #2996 | Defined by the CAM template. | 9492 | 49493 |
| Pr1497 | #2997 | Defined by the CAM template. | 9494 | 49495 |
| Pr1498 | #2998 | Defined by the CAM template. | 9496 | 49497 |
| Pr1499 | #2999 | Defined by the CAM template. | 9498 | 49499 |

<a id="public-macros"></a>

## Appendix C. Public macro variable address index

Each of the 1,000 entries uses two registers and is decoded as float32, low word first. I/O reference values can lag the physical signals. Use the configured I/O interface for live I/O. Key status depends on the machine configuration. Slave writes cannot initiate a master request. Use only the addresses assigned by the machine builder or project.

| NC public macro | Zero-based start | 40001 notation | Known purpose |
|---|---|---|---|
| #1500 | 15000 | 55001 | M01 optional stop status |
| #1501 | 15002 | 55003 | rigid tapping direction |
| #1502 | 15004 | 55005 | tool setting mode |
| #1503 | 15006 | 55007 | system message |
| #1504 | 15008 | 55009 | next tool number |
| #1505 | 15010 | 55011 | modal dialog result (waiting, canceled, or confirmed) |
| #1506 | 15012 | 55013 | part completion flag |
| #1507 | 15014 | 55015 | machining timer setting |
| #1508 | 15016 | 55017 | second fixed tool-setting configuration |
| #1509 | 15018 | 55019 | buzzer switch |
| #1510 | 15020 | 55021 | message text 1 |
| #1511 | 15022 | 55023 | message text 2 |
| #1512 | 15024 | 55025 | message text 3 |
| #1513 | 15026 | 55027 | message text 4 |
| #1514 | 15028 | 55029 | safe Z when paused |
| #1515 | 15030 | 55031 | X homing flag |
| #1516 | 15032 | 55033 | Y homing flag |
| #1517 | 15034 | 55035 | Z homing flag |
| #1518 | 15036 | 55037 | Fourth axis homing flag |
| #1519 | 15038 | 55039 | Fifth axis homing flag |
| #1520 | 15040 | 55041 | input 1 status reference |
| #1521 | 15042 | 55043 | input 2 status reference |
| #1522 | 15044 | 55045 | input 3 status reference |
| #1523 | 15046 | 55047 | input 4 status reference |
| #1524 | 15048 | 55049 | input 5 status reference |
| #1525 | 15050 | 55051 | input 6 status reference |
| #1526 | 15052 | 55053 | input 7 status reference |
| #1527 | 15054 | 55055 | input 8 status reference |
| #1528 | 15056 | 55057 | input 9 status reference |
| #1529 | 15058 | 55059 | input 10 status reference |
| #1530 | 15060 | 55061 | input 11 status reference |
| #1531 | 15062 | 55063 | input 12 status reference |
| #1532 | 15064 | 55065 | input 13 status reference |
| #1533 | 15066 | 55067 | input 14 status reference |
| #1534 | 15068 | 55069 | input 15 status reference |
| #1535 | 15070 | 55071 | input 16 status reference |
| #1536 | 15072 | 55073 | input 17 status reference |
| #1537 | 15074 | 55075 | input 18 status reference |
| #1538 | 15076 | 55077 | input 19 status reference |
| #1539 | 15078 | 55079 | input 20 status reference |
| #1540 | 15080 | 55081 | input 21 status reference |
| #1541 | 15082 | 55083 | input 22 status reference |
| #1542 | 15084 | 55085 | input 23 status reference |
| #1543 | 15086 | 55087 | input 24 status reference |
| #1544 | 15088 | 55089 | input 25 status reference |
| #1545 | 15090 | 55091 | input 26 status reference |
| #1546 | 15092 | 55093 | input 27 status reference |
| #1547 | 15094 | 55095 | input 28 status reference |
| #1548 | 15096 | 55097 | input 29 status reference |
| #1549 | 15098 | 55099 | input 30 status reference |
| #1550 | 15100 | 55101 | input 31 status reference |
| #1551 | 15102 | 55103 | input 32 status reference |
| #1552 | 15104 | 55105 | output 1 status reference |
| #1553 | 15106 | 55107 | output 2 status reference |
| #1554 | 15108 | 55109 | output 3 status reference |
| #1555 | 15110 | 55111 | output 4 status reference |
| #1556 | 15112 | 55113 | output 5 status reference |
| #1557 | 15114 | 55115 | output 6 status reference |
| #1558 | 15116 | 55117 | output 7 status reference |
| #1559 | 15118 | 55119 | output 8 status reference |
| #1560 | 15120 | 55121 | output 9 status reference |
| #1561 | 15122 | 55123 | output 10 status reference |
| #1562 | 15124 | 55125 | output 11 status reference |
| #1563 | 15126 | 55127 | output 12 status reference |
| #1564 | 15128 | 55129 | output 13 status reference |
| #1565 | 15130 | 55131 | output 14 status reference |
| #1566 | 15132 | 55133 | output 15 status reference |
| #1567 | 15134 | 55135 | output 16 status reference |
| #1568 | 15136 | 55137 | output 17 status reference |
| #1569 | 15138 | 55139 | output 18 status reference |
| #1570 | 15140 | 55141 | output 19 status reference |
| #1571 | 15142 | 55143 | output 20 status reference |
| #1572 | 15144 | 55145 | output 21 status reference |
| #1573 | 15146 | 55147 | output 22 status reference |
| #1574 | 15148 | 55149 | output 23 status reference |
| #1575 | 15150 | 55151 | output 24 status reference |
| #1576 | 15152 | 55153 | output 25 status reference |
| #1577 | 15154 | 55155 | output 26 status reference |
| #1578 | 15156 | 55157 | output 27 status reference |
| #1579 | 15158 | 55159 | output 28 status reference |
| #1580 | 15160 | 55161 | output 29 status reference |
| #1581 | 15162 | 55163 | output 30 status reference |
| #1582 | 15164 | 55165 | output 31 status reference |
| #1583 | 15166 | 55167 | output 32 status reference |
| #1584 | 15168 | 55169 | Reserved. Do not read or write without confirmation. |
| #1585 | 15170 | 55171 | Reserved. Do not read or write without confirmation. |
| #1586 | 15172 | 55173 | Reserved. Do not read or write without confirmation. |
| #1587 | 15174 | 55175 | Reserved. Do not read or write without confirmation. |
| #1588 | 15176 | 55177 | Reserved. Do not read or write without confirmation. |
| #1589 | 15178 | 55179 | Reserved. Do not read or write without confirmation. |
| #1590 | 15180 | 55181 | Reserved. Do not read or write without confirmation. |
| #1591 | 15182 | 55183 | Reserved. Do not read or write without confirmation. |
| #1592 | 15184 | 55185 | Reserved. Do not read or write without confirmation. |
| #1593 | 15186 | 55187 | Reserved. Do not read or write without confirmation. |
| #1594 | 15188 | 55189 | Reserved. Do not read or write without confirmation. |
| #1595 | 15190 | 55191 | Reserved. Do not read or write without confirmation. |
| #1596 | 15192 | 55193 | Reserved. Do not read or write without confirmation. |
| #1597 | 15194 | 55195 | Reserved. Do not read or write without confirmation. |
| #1598 | 15196 | 55197 | Reserved. Do not read or write without confirmation. |
| #1599 | 15198 | 55199 | Reserved. Do not read or write without confirmation. |
| #1600 | 15200 | 55201 | Reserved. Do not read or write without confirmation. |
| #1601 | 15202 | 55203 | Reserved. Do not read or write without confirmation. |
| #1602 | 15204 | 55205 | Reserved. Do not read or write without confirmation. |
| #1603 | 15206 | 55207 | Reserved. Do not read or write without confirmation. |
| #1604 | 15208 | 55209 | Reserved. Do not read or write without confirmation. |
| #1605 | 15210 | 55211 | Reserved. Do not read or write without confirmation. |
| #1606 | 15212 | 55213 | Reserved. Do not read or write without confirmation. |
| #1607 | 15214 | 55215 | Reserved. Do not read or write without confirmation. |
| #1608 | 15216 | 55217 | Reserved. Do not read or write without confirmation. |
| #1609 | 15218 | 55219 | Reserved. Do not read or write without confirmation. |
| #1610 | 15220 | 55221 | Reserved. Do not read or write without confirmation. |
| #1611 | 15222 | 55223 | Reserved. Do not read or write without confirmation. |
| #1612 | 15224 | 55225 | Reserved. Do not read or write without confirmation. |
| #1613 | 15226 | 55227 | Reserved. Do not read or write without confirmation. |
| #1614 | 15228 | 55229 | Reserved. Do not read or write without confirmation. |
| #1615 | 15230 | 55231 | Reserved. Do not read or write without confirmation. |
| #1616 | 15232 | 55233 | PWM status |
| #1617 | 15234 | 55235 | PWM control |
| #1618 | 15236 | 55237 | machine home status |
| #1619 | 15238 | 55239 | display label information |
| #1620 | 15240 | 55241 | channel 1 run control |
| #1621 | 15242 | 55243 | channel 2 run control |
| #1622 | 15244 | 55245 | channel 3 run control |
| #1623 | 15246 | 55247 | channel 4 run control |
| #1624 | 15248 | 55249 | channel 5 run control |
| #1625 | 15250 | 55251 | channel 6 run control |
| #1626 | 15252 | 55253 | channel 7 run control |
| #1627 | 15254 | 55255 | Reserved. Do not read or write without confirmation. |
| #1628 | 15256 | 55257 | Reserved. Do not read or write without confirmation. |
| #1629 | 15258 | 55259 | Reserved. Do not read or write without confirmation. |
| #1630 | 15260 | 55261 | channel 1 parser status |
| #1631 | 15262 | 55263 | channel 2 parser status |
| #1632 | 15264 | 55265 | channel 3 parser status |
| #1633 | 15266 | 55267 | channel 4 parser status |
| #1634 | 15268 | 55269 | channel 5 parser status |
| #1635 | 15270 | 55271 | channel 6 parser status |
| #1636 | 15272 | 55273 | channel 7 parser status |
| #1637 | 15274 | 55275 | Reserved. Do not read or write without confirmation. |
| #1638 | 15276 | 55277 | Reserved. Do not read or write without confirmation. |
| #1639 | 15278 | 55279 | Reserved. Do not read or write without confirmation. |
| #1640 | 15280 | 55281 | channel 1 paused X machine coordinate |
| #1641 | 15282 | 55283 | channel 1 paused Y machine coordinate |
| #1642 | 15284 | 55285 | channel 1 paused Z machine coordinate |
| #1643 | 15286 | 55287 | channel 1 paused Fourth axis machine coordinate |
| #1644 | 15288 | 55289 | channel 1 paused Fifth axis machine coordinate |
| #1645 | 15290 | 55291 | channel 2 paused X machine coordinate |
| #1646 | 15292 | 55293 | channel 2 paused Y machine coordinate |
| #1647 | 15294 | 55295 | channel 2 paused Z machine coordinate |
| #1648 | 15296 | 55297 | channel 2 paused Fourth axis machine coordinate |
| #1649 | 15298 | 55299 | channel 2 paused Fifth axis machine coordinate |
| #1650 | 15300 | 55301 | channel 3 paused X machine coordinate |
| #1651 | 15302 | 55303 | channel 3 paused Y machine coordinate |
| #1652 | 15304 | 55305 | channel 3 paused Z machine coordinate |
| #1653 | 15306 | 55307 | channel 3 paused Fourth axis machine coordinate |
| #1654 | 15308 | 55309 | channel 3 paused Fifth axis machine coordinate |
| #1655 | 15310 | 55311 | channel 4 paused X machine coordinate |
| #1656 | 15312 | 55313 | channel 4 paused Y machine coordinate |
| #1657 | 15314 | 55315 | channel 4 paused Z machine coordinate |
| #1658 | 15316 | 55317 | channel 4 paused Fourth axis machine coordinate |
| #1659 | 15318 | 55319 | channel 4 paused Fifth axis machine coordinate |
| #1660 | 15320 | 55321 | channel 5 paused X machine coordinate |
| #1661 | 15322 | 55323 | channel 5 paused Y machine coordinate |
| #1662 | 15324 | 55325 | channel 5 paused Z machine coordinate |
| #1663 | 15326 | 55327 | channel 5 paused Fourth axis machine coordinate |
| #1664 | 15328 | 55329 | channel 5 paused Fifth axis machine coordinate |
| #1665 | 15330 | 55331 | channel 6 paused X machine coordinate |
| #1666 | 15332 | 55333 | channel 6 paused Y machine coordinate |
| #1667 | 15334 | 55335 | channel 6 paused Z machine coordinate |
| #1668 | 15336 | 55337 | channel 6 paused Fourth axis machine coordinate |
| #1669 | 15338 | 55339 | channel 6 paused Fifth axis machine coordinate |
| #1670 | 15340 | 55341 | channel 7 paused X machine coordinate |
| #1671 | 15342 | 55343 | channel 7 paused Y machine coordinate |
| #1672 | 15344 | 55345 | channel 7 paused Z machine coordinate |
| #1673 | 15346 | 55347 | channel 7 paused Fourth axis machine coordinate |
| #1674 | 15348 | 55349 | channel 7 paused Fifth axis machine coordinate |
| #1675 | 15350 | 55351 | Reserved. Do not read or write without confirmation. |
| #1676 | 15352 | 55353 | Reserved. Do not read or write without confirmation. |
| #1677 | 15354 | 55355 | Reserved. Do not read or write without confirmation. |
| #1678 | 15356 | 55357 | Reserved. Do not read or write without confirmation. |
| #1679 | 15358 | 55359 | Reserved. Do not read or write without confirmation. |
| #1680 | 15360 | 55361 | Reserved. Do not read or write without confirmation. |
| #1681 | 15362 | 55363 | Reserved. Do not read or write without confirmation. |
| #1682 | 15364 | 55365 | Reserved. Do not read or write without confirmation. |
| #1683 | 15366 | 55367 | Reserved. Do not read or write without confirmation. |
| #1684 | 15368 | 55369 | Reserved. Do not read or write without confirmation. |
| #1685 | 15370 | 55371 | Reserved. Do not read or write without confirmation. |
| #1686 | 15372 | 55373 | Reserved. Do not read or write without confirmation. |
| #1687 | 15374 | 55375 | Reserved. Do not read or write without confirmation. |
| #1688 | 15376 | 55377 | Reserved. Do not read or write without confirmation. |
| #1689 | 15378 | 55379 | Reserved. Do not read or write without confirmation. |
| #1690 | 15380 | 55381 | Reserved. Do not read or write without confirmation. |
| #1691 | 15382 | 55383 | Reserved. Do not read or write without confirmation. |
| #1692 | 15384 | 55385 | Reserved. Do not read or write without confirmation. |
| #1693 | 15386 | 55387 | Reserved. Do not read or write without confirmation. |
| #1694 | 15388 | 55389 | Reserved. Do not read or write without confirmation. |
| #1695 | 15390 | 55391 | Reserved. Do not read or write without confirmation. |
| #1696 | 15392 | 55393 | Reserved. Do not read or write without confirmation. |
| #1697 | 15394 | 55395 | Reserved. Do not read or write without confirmation. |
| #1698 | 15396 | 55397 | Reserved. Do not read or write without confirmation. |
| #1699 | 15398 | 55399 | Reserved. Do not read or write without confirmation. |
| #1700 | 15400 | 55401 | function key 1 status |
| #1701 | 15402 | 55403 | function key 2 status |
| #1702 | 15404 | 55405 | function key 3 status |
| #1703 | 15406 | 55407 | function key 4 status |
| #1704 | 15408 | 55409 | function key 5 status |
| #1705 | 15410 | 55411 | function key 6 status |
| #1706 | 15412 | 55413 | function key 7 status |
| #1707 | 15414 | 55415 | function key 8 status |
| #1708 | 15416 | 55417 | function key 9 status |
| #1709 | 15418 | 55419 | function key 10 status |
| #1710 | 15420 | 55421 | function key 11 status |
| #1711 | 15422 | 55423 | auxiliary key 1 status |
| #1712 | 15424 | 55425 | auxiliary key 2 status |
| #1713 | 15426 | 55427 | auxiliary key 3 status |
| #1714 | 15428 | 55429 | auxiliary key 4 status |
| #1715 | 15430 | 55431 | auxiliary key 5 status |
| #1716 | 15432 | 55433 | auxiliary key 6 status |
| #1717 | 15434 | 55435 | auxiliary key 7 status |
| #1718 | 15436 | 55437 | auxiliary key 8 status |
| #1719 | 15438 | 55439 | Reserved. Do not read or write without confirmation. |
| #1720 | 15440 | 55441 | Reserved. Do not read or write without confirmation. |
| #1721 | 15442 | 55443 | Reserved. Do not read or write without confirmation. |
| #1722 | 15444 | 55445 | Reserved. Do not read or write without confirmation. |
| #1723 | 15446 | 55447 | Reserved. Do not read or write without confirmation. |
| #1724 | 15448 | 55449 | Reserved. Do not read or write without confirmation. |
| #1725 | 15450 | 55451 | Reserved. Do not read or write without confirmation. |
| #1726 | 15452 | 55453 | Reserved. Do not read or write without confirmation. |
| #1727 | 15454 | 55455 | Reserved. Do not read or write without confirmation. |
| #1728 | 15456 | 55457 | Reserved. Do not read or write without confirmation. |
| #1729 | 15458 | 55459 | Reserved. Do not read or write without confirmation. |
| #1730 | 15460 | 55461 | Reserved. Do not read or write without confirmation. |
| #1731 | 15462 | 55463 | Reserved. Do not read or write without confirmation. |
| #1732 | 15464 | 55465 | Reserved. Do not read or write without confirmation. |
| #1733 | 15466 | 55467 | Reserved. Do not read or write without confirmation. |
| #1734 | 15468 | 55469 | Reserved. Do not read or write without confirmation. |
| #1735 | 15470 | 55471 | Reserved. Do not read or write without confirmation. |
| #1736 | 15472 | 55473 | Reserved. Do not read or write without confirmation. |
| #1737 | 15474 | 55475 | Reserved. Do not read or write without confirmation. |
| #1738 | 15476 | 55477 | Reserved. Do not read or write without confirmation. |
| #1739 | 15478 | 55479 | Reserved. Do not read or write without confirmation. |
| #1740 | 15480 | 55481 | Reserved. Do not read or write without confirmation. |
| #1741 | 15482 | 55483 | Reserved. Do not read or write without confirmation. |
| #1742 | 15484 | 55485 | Reserved. Do not read or write without confirmation. |
| #1743 | 15486 | 55487 | Reserved. Do not read or write without confirmation. |
| #1744 | 15488 | 55489 | Reserved. Do not read or write without confirmation. |
| #1745 | 15490 | 55491 | Reserved. Do not read or write without confirmation. |
| #1746 | 15492 | 55493 | Reserved. Do not read or write without confirmation. |
| #1747 | 15494 | 55495 | Reserved. Do not read or write without confirmation. |
| #1748 | 15496 | 55497 | Reserved. Do not read or write without confirmation. |
| #1749 | 15498 | 55499 | Reserved. Do not read or write without confirmation. |
| #1750 | 15500 | 55501 | Reserved. Do not read or write without confirmation. |
| #1751 | 15502 | 55503 | Reserved. Do not read or write without confirmation. |
| #1752 | 15504 | 55505 | Reserved. Do not read or write without confirmation. |
| #1753 | 15506 | 55507 | Reserved. Do not read or write without confirmation. |
| #1754 | 15508 | 55509 | Reserved. Do not read or write without confirmation. |
| #1755 | 15510 | 55511 | Reserved. Do not read or write without confirmation. |
| #1756 | 15512 | 55513 | Reserved. Do not read or write without confirmation. |
| #1757 | 15514 | 55515 | Reserved. Do not read or write without confirmation. |
| #1758 | 15516 | 55517 | Reserved. Do not read or write without confirmation. |
| #1759 | 15518 | 55519 | Reserved. Do not read or write without confirmation. |
| #1760 | 15520 | 55521 | Reserved. Do not read or write without confirmation. |
| #1761 | 15522 | 55523 | Reserved. Do not read or write without confirmation. |
| #1762 | 15524 | 55525 | Reserved. Do not read or write without confirmation. |
| #1763 | 15526 | 55527 | Reserved. Do not read or write without confirmation. |
| #1764 | 15528 | 55529 | Reserved. Do not read or write without confirmation. |
| #1765 | 15530 | 55531 | Reserved. Do not read or write without confirmation. |
| #1766 | 15532 | 55533 | Reserved. Do not read or write without confirmation. |
| #1767 | 15534 | 55535 | Reserved. Do not read or write without confirmation. |
| #1768 | 15536 | 55537 | Reserved. Do not read or write without confirmation. |
| #1769 | 15538 | 55539 | Reserved. Do not read or write without confirmation. |
| #1770 | 15540 | 55541 | Reserved. Do not read or write without confirmation. |
| #1771 | 15542 | 55543 | Reserved. Do not read or write without confirmation. |
| #1772 | 15544 | 55545 | Reserved. Do not read or write without confirmation. |
| #1773 | 15546 | 55547 | Reserved. Do not read or write without confirmation. |
| #1774 | 15548 | 55549 | Reserved. Do not read or write without confirmation. |
| #1775 | 15550 | 55551 | Reserved. Do not read or write without confirmation. |
| #1776 | 15552 | 55553 | Reserved. Do not read or write without confirmation. |
| #1777 | 15554 | 55555 | Reserved. Do not read or write without confirmation. |
| #1778 | 15556 | 55557 | Reserved. Do not read or write without confirmation. |
| #1779 | 15558 | 55559 | Reserved. Do not read or write without confirmation. |
| #1780 | 15560 | 55561 | Reserved. Do not read or write without confirmation. |
| #1781 | 15562 | 55563 | Reserved. Do not read or write without confirmation. |
| #1782 | 15564 | 55565 | Reserved. Do not read or write without confirmation. |
| #1783 | 15566 | 55567 | Reserved. Do not read or write without confirmation. |
| #1784 | 15568 | 55569 | Reserved. Do not read or write without confirmation. |
| #1785 | 15570 | 55571 | Reserved. Do not read or write without confirmation. |
| #1786 | 15572 | 55573 | Reserved. Do not read or write without confirmation. |
| #1787 | 15574 | 55575 | Reserved. Do not read or write without confirmation. |
| #1788 | 15576 | 55577 | Reserved. Do not read or write without confirmation. |
| #1789 | 15578 | 55579 | Reserved. Do not read or write without confirmation. |
| #1790 | 15580 | 55581 | Reserved. Do not read or write without confirmation. |
| #1791 | 15582 | 55583 | Reserved. Do not read or write without confirmation. |
| #1792 | 15584 | 55585 | Reserved. Do not read or write without confirmation. |
| #1793 | 15586 | 55587 | Reserved. Do not read or write without confirmation. |
| #1794 | 15588 | 55589 | Reserved. Do not read or write without confirmation. |
| #1795 | 15590 | 55591 | Reserved. Do not read or write without confirmation. |
| #1796 | 15592 | 55593 | Reserved. Do not read or write without confirmation. |
| #1797 | 15594 | 55595 | Reserved. Do not read or write without confirmation. |
| #1798 | 15596 | 55597 | Reserved. Do not read or write without confirmation. |
| #1799 | 15598 | 55599 | Reserved. Do not read or write without confirmation. |
| #1800 | 15600 | 55601 | X channel control |
| #1801 | 15602 | 55603 | Y channel control |
| #1802 | 15604 | 55605 | Z channel control |
| #1803 | 15606 | 55607 | Fourth axis channel control |
| #1804 | 15608 | 55609 | Fifth axis channel control |
| #1805 | 15610 | 55611 | Reserved. Do not read or write without confirmation. |
| #1806 | 15612 | 55613 | Reserved. Do not read or write without confirmation. |
| #1807 | 15614 | 55615 | Reserved. Do not read or write without confirmation. |
| #1808 | 15616 | 55617 | Reserved. Do not read or write without confirmation. |
| #1809 | 15618 | 55619 | Reserved. Do not read or write without confirmation. |
| #1810 | 15620 | 55621 | Reserved. Do not read or write without confirmation. |
| #1811 | 15622 | 55623 | Reserved. Do not read or write without confirmation. |
| #1812 | 15624 | 55625 | Reserved. Do not read or write without confirmation. |
| #1813 | 15626 | 55627 | Reserved. Do not read or write without confirmation. |
| #1814 | 15628 | 55629 | Reserved. Do not read or write without confirmation. |
| #1815 | 15630 | 55631 | Reserved. Do not read or write without confirmation. |
| #1816 | 15632 | 55633 | Reserved. Do not read or write without confirmation. |
| #1817 | 15634 | 55635 | Reserved. Do not read or write without confirmation. |
| #1818 | 15636 | 55637 | Reserved. Do not read or write without confirmation. |
| #1819 | 15638 | 55639 | Reserved. Do not read or write without confirmation. |
| #1820 | 15640 | 55641 | Reserved. Do not read or write without confirmation. |
| #1821 | 15642 | 55643 | Reserved. Do not read or write without confirmation. |
| #1822 | 15644 | 55645 | Reserved. Do not read or write without confirmation. |
| #1823 | 15646 | 55647 | Reserved. Do not read or write without confirmation. |
| #1824 | 15648 | 55649 | Reserved. Do not read or write without confirmation. |
| #1825 | 15650 | 55651 | Reserved. Do not read or write without confirmation. |
| #1826 | 15652 | 55653 | Reserved. Do not read or write without confirmation. |
| #1827 | 15654 | 55655 | Reserved. Do not read or write without confirmation. |
| #1828 | 15656 | 55657 | Reserved. Do not read or write without confirmation. |
| #1829 | 15658 | 55659 | Reserved. Do not read or write without confirmation. |
| #1830 | 15660 | 55661 | Reserved. Do not read or write without confirmation. |
| #1831 | 15662 | 55663 | Reserved. Do not read or write without confirmation. |
| #1832 | 15664 | 55665 | Reserved. Do not read or write without confirmation. |
| #1833 | 15666 | 55667 | Reserved. Do not read or write without confirmation. |
| #1834 | 15668 | 55669 | Reserved. Do not read or write without confirmation. |
| #1835 | 15670 | 55671 | Reserved. Do not read or write without confirmation. |
| #1836 | 15672 | 55673 | Reserved. Do not read or write without confirmation. |
| #1837 | 15674 | 55675 | Reserved. Do not read or write without confirmation. |
| #1838 | 15676 | 55677 | Reserved. Do not read or write without confirmation. |
| #1839 | 15678 | 55679 | Reserved. Do not read or write without confirmation. |
| #1840 | 15680 | 55681 | Reserved. Do not read or write without confirmation. |
| #1841 | 15682 | 55683 | Reserved. Do not read or write without confirmation. |
| #1842 | 15684 | 55685 | Reserved. Do not read or write without confirmation. |
| #1843 | 15686 | 55687 | Reserved. Do not read or write without confirmation. |
| #1844 | 15688 | 55689 | Reserved. Do not read or write without confirmation. |
| #1845 | 15690 | 55691 | Reserved. Do not read or write without confirmation. |
| #1846 | 15692 | 55693 | Reserved. Do not read or write without confirmation. |
| #1847 | 15694 | 55695 | Reserved. Do not read or write without confirmation. |
| #1848 | 15696 | 55697 | Reserved. Do not read or write without confirmation. |
| #1849 | 15698 | 55699 | Reserved. Do not read or write without confirmation. |
| #1850 | 15700 | 55701 | Reserved. Do not read or write without confirmation. |
| #1851 | 15702 | 55703 | Reserved. Do not read or write without confirmation. |
| #1852 | 15704 | 55705 | Reserved. Do not read or write without confirmation. |
| #1853 | 15706 | 55707 | Reserved. Do not read or write without confirmation. |
| #1854 | 15708 | 55709 | Reserved. Do not read or write without confirmation. |
| #1855 | 15710 | 55711 | Reserved. Do not read or write without confirmation. |
| #1856 | 15712 | 55713 | Reserved. Do not read or write without confirmation. |
| #1857 | 15714 | 55715 | Reserved. Do not read or write without confirmation. |
| #1858 | 15716 | 55717 | Reserved. Do not read or write without confirmation. |
| #1859 | 15718 | 55719 | Reserved. Do not read or write without confirmation. |
| #1860 | 15720 | 55721 | Reserved. Do not read or write without confirmation. |
| #1861 | 15722 | 55723 | Reserved. Do not read or write without confirmation. |
| #1862 | 15724 | 55725 | Reserved. Do not read or write without confirmation. |
| #1863 | 15726 | 55727 | Reserved. Do not read or write without confirmation. |
| #1864 | 15728 | 55729 | Reserved. Do not read or write without confirmation. |
| #1865 | 15730 | 55731 | Reserved. Do not read or write without confirmation. |
| #1866 | 15732 | 55733 | Reserved. Do not read or write without confirmation. |
| #1867 | 15734 | 55735 | Reserved. Do not read or write without confirmation. |
| #1868 | 15736 | 55737 | Reserved. Do not read or write without confirmation. |
| #1869 | 15738 | 55739 | Reserved. Do not read or write without confirmation. |
| #1870 | 15740 | 55741 | Reserved. Do not read or write without confirmation. |
| #1871 | 15742 | 55743 | Reserved. Do not read or write without confirmation. |
| #1872 | 15744 | 55745 | Reserved. Do not read or write without confirmation. |
| #1873 | 15746 | 55747 | Reserved. Do not read or write without confirmation. |
| #1874 | 15748 | 55749 | Reserved. Do not read or write without confirmation. |
| #1875 | 15750 | 55751 | Reserved. Do not read or write without confirmation. |
| #1876 | 15752 | 55753 | Reserved. Do not read or write without confirmation. |
| #1877 | 15754 | 55755 | Reserved. Do not read or write without confirmation. |
| #1878 | 15756 | 55757 | Reserved. Do not read or write without confirmation. |
| #1879 | 15758 | 55759 | Reserved. Do not read or write without confirmation. |
| #1880 | 15760 | 55761 | Reserved. Do not read or write without confirmation. |
| #1881 | 15762 | 55763 | Reserved. Do not read or write without confirmation. |
| #1882 | 15764 | 55765 | Reserved. Do not read or write without confirmation. |
| #1883 | 15766 | 55767 | Reserved. Do not read or write without confirmation. |
| #1884 | 15768 | 55769 | Reserved. Do not read or write without confirmation. |
| #1885 | 15770 | 55771 | Reserved. Do not read or write without confirmation. |
| #1886 | 15772 | 55773 | Reserved. Do not read or write without confirmation. |
| #1887 | 15774 | 55775 | Reserved. Do not read or write without confirmation. |
| #1888 | 15776 | 55777 | Reserved. Do not read or write without confirmation. |
| #1889 | 15778 | 55779 | Reserved. Do not read or write without confirmation. |
| #1890 | 15780 | 55781 | Reserved. Do not read or write without confirmation. |
| #1891 | 15782 | 55783 | Reserved. Do not read or write without confirmation. |
| #1892 | 15784 | 55785 | Reserved. Do not read or write without confirmation. |
| #1893 | 15786 | 55787 | Reserved. Do not read or write without confirmation. |
| #1894 | 15788 | 55789 | Reserved. Do not read or write without confirmation. |
| #1895 | 15790 | 55791 | G31 X probe speed |
| #1896 | 15792 | 55793 | G31 Y probe speed |
| #1897 | 15794 | 55795 | G31 Z probe speed |
| #1898 | 15796 | 55797 | G31 Fourth axis probe speed |
| #1899 | 15798 | 55799 | G31 Fifth axis probe speed |
| #1900 | 15800 | 55801 | G31 X probe input point |
| #1901 | 15802 | 55803 | G31 Y probe input point |
| #1902 | 15804 | 55805 | G31 Z probe input point |
| #1903 | 15806 | 55807 | G31 Fourth axis probe input point |
| #1904 | 15808 | 55809 | G31 Fifth axis probe input point |
| #1905 | 15810 | 55811 | G31 X probe stop mode |
| #1906 | 15812 | 55813 | G31 Y probe stop mode |
| #1907 | 15814 | 55815 | G31 Z probe stop mode |
| #1908 | 15816 | 55817 | G31 Fourth axis probe stop mode |
| #1909 | 15818 | 55819 | G31 Fifth axis probe stop mode |
| #1910 | 15820 | 55821 | G31 X probe active level |
| #1911 | 15822 | 55823 | G31 Y probe active level |
| #1912 | 15824 | 55825 | G31 Z probe active level |
| #1913 | 15826 | 55827 | G31 Fourth axis probe active level |
| #1914 | 15828 | 55829 | G31 Fifth axis probe active level |
| #1915 | 15830 | 55831 | G31 X probe setting |
| #1916 | 15832 | 55833 | G31 Y probe setting |
| #1917 | 15834 | 55835 | G31 Z probe setting |
| #1918 | 15836 | 55837 | G31 Fourth axis probe setting |
| #1919 | 15838 | 55839 | G31 Fifth axis probe setting |
| #1920 | 15840 | 55841 | G31 X probe result |
| #1921 | 15842 | 55843 | G31 Y probe result |
| #1922 | 15844 | 55845 | G31 Z probe result |
| #1923 | 15846 | 55847 | G31 Fourth axis probe result |
| #1924 | 15848 | 55849 | G31 Fifth axis probe result |
| #1925 | 15850 | 55851 | G31 X probe machine coordinate |
| #1926 | 15852 | 55853 | G31 Y probe machine coordinate |
| #1927 | 15854 | 55855 | G31 Z probe machine coordinate |
| #1928 | 15856 | 55857 | G31 Fourth axis probe machine coordinate |
| #1929 | 15858 | 55859 | G31 Fifth axis probe machine coordinate |
| #1930 | 15860 | 55861 | panel indicator control slot 1 |
| #1931 | 15862 | 55863 | panel indicator control slot 2 |
| #1932 | 15864 | 55865 | panel indicator control slot 3 |
| #1933 | 15866 | 55867 | panel indicator control slot 4 |
| #1934 | 15868 | 55869 | panel indicator control slot 5 |
| #1935 | 15870 | 55871 | panel indicator control slot 6 |
| #1936 | 15872 | 55873 | panel indicator control slot 7 |
| #1937 | 15874 | 55875 | panel indicator control slot 8 |
| #1938 | 15876 | 55877 | panel indicator control slot 9 |
| #1939 | 15878 | 55879 | panel indicator control slot 10 |
| #1940 | 15880 | 55881 | panel indicator control slot 11 |
| #1941 | 15882 | 55883 | panel indicator control slot 12 |
| #1942 | 15884 | 55885 | panel indicator control slot 13 |
| #1943 | 15886 | 55887 | panel indicator control slot 14 |
| #1944 | 15888 | 55889 | panel indicator control slot 15 |
| #1945 | 15890 | 55891 | panel indicator control slot 16 |
| #1946 | 15892 | 55893 | panel indicator control slot 17 |
| #1947 | 15894 | 55895 | panel indicator control slot 18 |
| #1948 | 15896 | 55897 | panel indicator control slot 19 |
| #1949 | 15898 | 55899 | panel indicator control slot 20 |
| #1950 | 15900 | 55901 | panel indicator control slot 21 |
| #1951 | 15902 | 55903 | panel indicator control slot 22 |
| #1952 | 15904 | 55905 | panel indicator control slot 23 |
| #1953 | 15906 | 55907 | panel indicator control slot 24 |
| #1954 | 15908 | 55909 | panel indicator control slot 25 |
| #1955 | 15910 | 55911 | panel indicator control slot 26 |
| #1956 | 15912 | 55913 | panel indicator control slot 27 |
| #1957 | 15914 | 55915 | panel indicator control slot 28 |
| #1958 | 15916 | 55917 | panel indicator control slot 29 |
| #1959 | 15918 | 55919 | panel indicator control slot 30 |
| #1960 | 15920 | 55921 | panel indicator control slot 31 |
| #1961 | 15922 | 55923 | panel indicator control slot 32 |
| #1962 | 15924 | 55925 | Reserved. Do not read or write without confirmation. |
| #1963 | 15926 | 55927 | Reserved. Do not read or write without confirmation. |
| #1964 | 15928 | 55929 | Reserved. Do not read or write without confirmation. |
| #1965 | 15930 | 55931 | Reserved. Do not read or write without confirmation. |
| #1966 | 15932 | 55933 | Reserved. Do not read or write without confirmation. |
| #1967 | 15934 | 55935 | Reserved. Do not read or write without confirmation. |
| #1968 | 15936 | 55937 | Reserved. Do not read or write without confirmation. |
| #1969 | 15938 | 55939 | Reserved. Do not read or write without confirmation. |
| #1970 | 15940 | 55941 | Tool number 1 in the multi-tool setting list |
| #1971 | 15942 | 55943 | Tool number 2 in the multi-tool setting list |
| #1972 | 15944 | 55945 | Tool number 3 in the multi-tool setting list |
| #1973 | 15946 | 55947 | Tool number 4 in the multi-tool setting list |
| #1974 | 15948 | 55949 | Tool number 5 in the multi-tool setting list |
| #1975 | 15950 | 55951 | Tool number 6 in the multi-tool setting list |
| #1976 | 15952 | 55953 | Tool number 7 in the multi-tool setting list |
| #1977 | 15954 | 55955 | Tool number 8 in the multi-tool setting list |
| #1978 | 15956 | 55957 | Tool number 9 in the multi-tool setting list |
| #1979 | 15958 | 55959 | Tool number 10 in the multi-tool setting list |
| #1980 | 15960 | 55961 | Tool number 11 in the multi-tool setting list |
| #1981 | 15962 | 55963 | Tool number 12 in the multi-tool setting list |
| #1982 | 15964 | 55965 | Tool number 13 in the multi-tool setting list |
| #1983 | 15966 | 55967 | Tool number 14 in the multi-tool setting list |
| #1984 | 15968 | 55969 | Tool number 15 in the multi-tool setting list |
| #1985 | 15970 | 55971 | Tool number 16 in the multi-tool setting list |
| #1986 | 15972 | 55973 | Tool number 17 in the multi-tool setting list |
| #1987 | 15974 | 55975 | Tool number 18 in the multi-tool setting list |
| #1988 | 15976 | 55977 | Tool number 19 in the multi-tool setting list |
| #1989 | 15978 | 55979 | Tool number 20 in the multi-tool setting list |
| #1990 | 15980 | 55981 | Reserved. Do not read or write without confirmation. |
| #1991 | 15982 | 55983 | system operating mode |
| #1992 | 15984 | 55985 | machine homing status |
| #1993 | 15986 | 55987 | probe enable flag |
| #1994 | 15988 | 55989 | RTCP status |
| #1995 | 15990 | 55991 | current axis count |
| #1996 | 15992 | 55993 | custom M-code index |
| #1997 | 15994 | 55995 | manual custom key 1 status |
| #1998 | 15996 | 55997 | manual custom key 2 status |
| #1999 | 15998 | 55999 | manual custom key 3 status |
| #2000 | 16000 | 56001 | manual custom key 4 status |
| #2001 | 16002 | 56003 | manual custom key 5 status |
| #2002 | 16004 | 56005 | manual custom key 6 status |
| #2003 | 16006 | 56007 | manual custom key 7 status |
| #2004 | 16008 | 56009 | manual custom key 8 status |
| #2005 | 16010 | 56011 | manual custom key 9 status |
| #2006 | 16012 | 56013 | manual custom key 10 status |
| #2007 | 16014 | 56015 | manual custom key 11 status |
| #2008 | 16016 | 56017 | manual custom key 12 status |
| #2009 | 16018 | 56019 | manual custom key 13 status |
| #2010 | 16020 | 56021 | manual custom key 14 status |
| #2011 | 16022 | 56023 | reserved manual custom-key point |
| #2012 | 16024 | 56025 | reserved manual custom-key point |
| #2013 | 16026 | 56027 | reserved manual custom-key point |
| #2014 | 16028 | 56029 | reserved manual custom-key point |
| #2015 | 16030 | 56031 | reserved manual custom-key point |
| #2016 | 16032 | 56033 | reserved manual custom-key point |
| #2017 | 16034 | 56035 | automatic custom key 1 status |
| #2018 | 16036 | 56037 | automatic custom key 2 status |
| #2019 | 16038 | 56039 | automatic custom key 3 status |
| #2020 | 16040 | 56041 | automatic custom key 4 status |
| #2021 | 16042 | 56043 | automatic custom key 5 status |
| #2022 | 16044 | 56045 | automatic custom key 6 status |
| #2023 | 16046 | 56047 | automatic custom key 7 status |
| #2024 | 16048 | 56049 | automatic custom key 8 status |
| #2025 | 16050 | 56051 | automatic custom key 9 status |
| #2026 | 16052 | 56053 | automatic custom key 10 status |
| #2027 | 16054 | 56055 | automatic custom key 11 status |
| #2028 | 16056 | 56057 | automatic custom key 12 status |
| #2029 | 16058 | 56059 | automatic custom key 13 status |
| #2030 | 16060 | 56061 | automatic custom key 14 status |
| #2031 | 16062 | 56063 | current G-code line number (read only) |
| #2032 | 16064 | 56065 | Reserved. Do not read or write without confirmation. |
| #2033 | 16066 | 56067 | Reserved. Do not read or write without confirmation. |
| #2034 | 16068 | 56069 | Reserved. Do not read or write without confirmation. |
| #2035 | 16070 | 56071 | Reserved. Do not read or write without confirmation. |
| #2036 | 16072 | 56073 | file byte offset of current G-code line (read only) |
| #2037 | 16074 | 56075 | custom key code |
| #2038 | 16076 | 56077 | key code and status |
| #2039 | 16078 | 56079 | message background color |
| #2040 | 16080 | 56081 | message display mode |
| #2041 | 16082 | 56083 | NC parsing error exit flag |
| #2042 | 16084 | 56085 | buzzer enable or duration |
| #2043 | 16086 | 56087 | buzzer cycle |
| #2044 | 16088 | 56089 | feed override |
| #2045 | 16090 | 56091 | Reserved. Do not read or write without confirmation. |
| #2046 | 16092 | 56093 | Reserved. Do not read or write without confirmation. |
| #2047 | 16094 | 56095 | Reserved. Do not read or write without confirmation. |
| #2048 | 16096 | 56097 | Reserved. Do not read or write without confirmation. |
| #2049 | 16098 | 56099 | Reserved. Do not read or write without confirmation. |
| #2050 | 16100 | 56101 | Reserved. Do not read or write without confirmation. |
| #2051 | 16102 | 56103 | Reserved. Do not read or write without confirmation. |
| #2052 | 16104 | 56105 | Reserved. Do not read or write without confirmation. |
| #2053 | 16106 | 56107 | Reserved. Do not read or write without confirmation. |
| #2054 | 16108 | 56109 | Reserved. Do not read or write without confirmation. |
| #2055 | 16110 | 56111 | Reserved. Do not read or write without confirmation. |
| #2056 | 16112 | 56113 | Reserved. Do not read or write without confirmation. |
| #2057 | 16114 | 56115 | Reserved. Do not read or write without confirmation. |
| #2058 | 16116 | 56117 | Reserved. Do not read or write without confirmation. |
| #2059 | 16118 | 56119 | Reserved. Do not read or write without confirmation. |
| #2060 | 16120 | 56121 | Reserved. Do not read or write without confirmation. |
| #2061 | 16122 | 56123 | Reserved. Do not read or write without confirmation. |
| #2062 | 16124 | 56125 | Reserved. Do not read or write without confirmation. |
| #2063 | 16126 | 56127 | Reserved. Do not read or write without confirmation. |
| #2064 | 16128 | 56129 | Reserved. Do not read or write without confirmation. |
| #2065 | 16130 | 56131 | Reserved. Do not read or write without confirmation. |
| #2066 | 16132 | 56133 | Reserved. Do not read or write without confirmation. |
| #2067 | 16134 | 56135 | Reserved. Do not read or write without confirmation. |
| #2068 | 16136 | 56137 | Reserved. Do not read or write without confirmation. |
| #2069 | 16138 | 56139 | Reserved. Do not read or write without confirmation. |
| #2070 | 16140 | 56141 | dialog with record |
| #2071 | 16142 | 56143 | system function number |
| #2072 | 16144 | 56145 | custom key indicator 1 status |
| #2073 | 16146 | 56147 | custom key indicator 2 status |
| #2074 | 16148 | 56149 | custom key indicator 3 status |
| #2075 | 16150 | 56151 | custom key indicator 4 status |
| #2076 | 16152 | 56153 | custom key indicator 5 status |
| #2077 | 16154 | 56155 | custom key indicator 6 status |
| #2078 | 16156 | 56157 | custom key indicator 7 status |
| #2079 | 16158 | 56159 | custom key indicator 8 status |
| #2080 | 16160 | 56161 | Reserved. Do not read or write without confirmation. |
| #2081 | 16162 | 56163 | Reserved. Do not read or write without confirmation. |
| #2082 | 16164 | 56165 | Reserved. Do not read or write without confirmation. |
| #2083 | 16166 | 56167 | Reserved. Do not read or write without confirmation. |
| #2084 | 16168 | 56169 | Reserved. Do not read or write without confirmation. |
| #2085 | 16170 | 56171 | Reserved. Do not read or write without confirmation. |
| #2086 | 16172 | 56173 | Reserved. Do not read or write without confirmation. |
| #2087 | 16174 | 56175 | Reserved. Do not read or write without confirmation. |
| #2088 | 16176 | 56177 | Reserved. Do not read or write without confirmation. |
| #2089 | 16178 | 56179 | Reserved. Do not read or write without confirmation. |
| #2090 | 16180 | 56181 | Reserved. Do not read or write without confirmation. |
| #2091 | 16182 | 56183 | Reserved. Do not read or write without confirmation. |
| #2092 | 16184 | 56185 | CAM M118 input number |
| #2093 | 16186 | 56187 | CAM M118 active input level |
| #2094 | 16188 | 56189 | probe reading request |
| #2095 | 16190 | 56191 | probe reading result |
| #2096 | 16192 | 56193 | probe reading |
| #2097 | 16194 | 56195 | probe reading save setting |
| #2098 | 16196 | 56197 | Reserved. Do not read or write without confirmation. |
| #2099 | 16198 | 56199 | Reserved. Do not read or write without confirmation. |
| #2100 | 16200 | 56201 | Axis 1 home switch position |
| #2101 | 16202 | 56203 | Axis 2 home switch position |
| #2102 | 16204 | 56205 | Axis 3 home switch position |
| #2103 | 16206 | 56207 | Axis 4 home switch position |
| #2104 | 16208 | 56209 | Axis 5 home switch position |
| #2105 | 16210 | 56211 | home detection enable |
| #2106 | 16212 | 56213 | maximum home detection error |
| #2107 | 16214 | 56215 | Reserved. Do not read or write without confirmation. |
| #2108 | 16216 | 56217 | Reserved. Do not read or write without confirmation. |
| #2109 | 16218 | 56219 | Reserved. Do not read or write without confirmation. |
| #2110 | 16220 | 56221 | external keypad indicator area start |
| #2111 | 16222 | 56223 | external keypad indicator slot 1 |
| #2112 | 16224 | 56225 | external keypad indicator slot 2 |
| #2113 | 16226 | 56227 | external keypad indicator slot 3 |
| #2114 | 16228 | 56229 | external keypad indicator slot 4 |
| #2115 | 16230 | 56231 | external keypad indicator slot 5 |
| #2116 | 16232 | 56233 | external keypad indicator slot 6 |
| #2117 | 16234 | 56235 | external keypad indicator slot 7 |
| #2118 | 16236 | 56237 | external keypad indicator slot 8 |
| #2119 | 16238 | 56239 | external keypad indicator slot 9 |
| #2120 | 16240 | 56241 | external keypad indicator slot 10 |
| #2121 | 16242 | 56243 | external keypad indicator slot 11 |
| #2122 | 16244 | 56245 | external keypad indicator slot 12 |
| #2123 | 16246 | 56247 | external keypad indicator slot 13 |
| #2124 | 16248 | 56249 | external keypad indicator slot 14 |
| #2125 | 16250 | 56251 | external keypad indicator slot 15 |
| #2126 | 16252 | 56253 | external keypad indicator slot 16 |
| #2127 | 16254 | 56255 | external keypad indicator slot 17 |
| #2128 | 16256 | 56257 | external keypad indicator slot 18 |
| #2129 | 16258 | 56259 | external keypad indicator slot 19 |
| #2130 | 16260 | 56261 | external keypad indicator slot 20 |
| #2131 | 16262 | 56263 | external keypad indicator slot 21 |
| #2132 | 16264 | 56265 | external keypad indicator slot 22 |
| #2133 | 16266 | 56267 | external keypad indicator slot 23 |
| #2134 | 16268 | 56269 | external keypad indicator slot 24 |
| #2135 | 16270 | 56271 | external keypad indicator slot 25 |
| #2136 | 16272 | 56273 | external keypad indicator slot 26 |
| #2137 | 16274 | 56275 | external keypad indicator slot 27 |
| #2138 | 16276 | 56277 | external keypad indicator slot 28 |
| #2139 | 16278 | 56279 | external keypad indicator slot 29 |
| #2140 | 16280 | 56281 | external keypad indicator slot 30 |
| #2141 | 16282 | 56283 | external keypad indicator slot 31 |
| #2142 | 16284 | 56285 | Reserved. Do not read or write without confirmation. |
| #2143 | 16286 | 56287 | Reserved. Do not read or write without confirmation. |
| #2144 | 16288 | 56289 | Reserved. Do not read or write without confirmation. |
| #2145 | 16290 | 56291 | Reserved. Do not read or write without confirmation. |
| #2146 | 16292 | 56293 | Reserved. Do not read or write without confirmation. |
| #2147 | 16294 | 56295 | Reserved. Do not read or write without confirmation. |
| #2148 | 16296 | 56297 | Reserved. Do not read or write without confirmation. |
| #2149 | 16298 | 56299 | Reserved. Do not read or write without confirmation. |
| #2150 | 16300 | 56301 | Reserved. Do not read or write without confirmation. |
| #2151 | 16302 | 56303 | Reserved. Do not read or write without confirmation. |
| #2152 | 16304 | 56305 | Reserved. Do not read or write without confirmation. |
| #2153 | 16306 | 56307 | Reserved. Do not read or write without confirmation. |
| #2154 | 16308 | 56309 | Reserved. Do not read or write without confirmation. |
| #2155 | 16310 | 56311 | Reserved. Do not read or write without confirmation. |
| #2156 | 16312 | 56313 | Reserved. Do not read or write without confirmation. |
| #2157 | 16314 | 56315 | Reserved. Do not read or write without confirmation. |
| #2158 | 16316 | 56317 | Reserved. Do not read or write without confirmation. |
| #2159 | 16318 | 56319 | Reserved. Do not read or write without confirmation. |
| #2160 | 16320 | 56321 | Reserved. Do not read or write without confirmation. |
| #2161 | 16322 | 56323 | Reserved. Do not read or write without confirmation. |
| #2162 | 16324 | 56325 | Reserved. Do not read or write without confirmation. |
| #2163 | 16326 | 56327 | Reserved. Do not read or write without confirmation. |
| #2164 | 16328 | 56329 | Reserved. Do not read or write without confirmation. |
| #2165 | 16330 | 56331 | Reserved. Do not read or write without confirmation. |
| #2166 | 16332 | 56333 | Reserved. Do not read or write without confirmation. |
| #2167 | 16334 | 56335 | Reserved. Do not read or write without confirmation. |
| #2168 | 16336 | 56337 | Reserved. Do not read or write without confirmation. |
| #2169 | 16338 | 56339 | Reserved. Do not read or write without confirmation. |
| #2170 | 16340 | 56341 | Reserved. Do not read or write without confirmation. |
| #2171 | 16342 | 56343 | Reserved. Do not read or write without confirmation. |
| #2172 | 16344 | 56345 | Reserved. Do not read or write without confirmation. |
| #2173 | 16346 | 56347 | Reserved. Do not read or write without confirmation. |
| #2174 | 16348 | 56349 | Reserved. Do not read or write without confirmation. |
| #2175 | 16350 | 56351 | Reserved. Do not read or write without confirmation. |
| #2176 | 16352 | 56353 | Reserved. Do not read or write without confirmation. |
| #2177 | 16354 | 56355 | Reserved. Do not read or write without confirmation. |
| #2178 | 16356 | 56357 | Reserved. Do not read or write without confirmation. |
| #2179 | 16358 | 56359 | Reserved. Do not read or write without confirmation. |
| #2180 | 16360 | 56361 | Reserved. Do not read or write without confirmation. |
| #2181 | 16362 | 56363 | Reserved. Do not read or write without confirmation. |
| #2182 | 16364 | 56365 | Reserved. Do not read or write without confirmation. |
| #2183 | 16366 | 56367 | Reserved. Do not read or write without confirmation. |
| #2184 | 16368 | 56369 | Reserved. Do not read or write without confirmation. |
| #2185 | 16370 | 56371 | Reserved. Do not read or write without confirmation. |
| #2186 | 16372 | 56373 | Reserved. Do not read or write without confirmation. |
| #2187 | 16374 | 56375 | Reserved. Do not read or write without confirmation. |
| #2188 | 16376 | 56377 | Reserved. Do not read or write without confirmation. |
| #2189 | 16378 | 56379 | Reserved. Do not read or write without confirmation. |
| #2190 | 16380 | 56381 | Reserved. Do not read or write without confirmation. |
| #2191 | 16382 | 56383 | Reserved. Do not read or write without confirmation. |
| #2192 | 16384 | 56385 | Reserved. Do not read or write without confirmation. |
| #2193 | 16386 | 56387 | Reserved. Do not read or write without confirmation. |
| #2194 | 16388 | 56389 | Reserved. Do not read or write without confirmation. |
| #2195 | 16390 | 56391 | Reserved. Do not read or write without confirmation. |
| #2196 | 16392 | 56393 | Reserved. Do not read or write without confirmation. |
| #2197 | 16394 | 56395 | Reserved. Do not read or write without confirmation. |
| #2198 | 16396 | 56397 | Reserved. Do not read or write without confirmation. |
| #2199 | 16398 | 56399 | Reserved. Do not read or write without confirmation. |
| #2200 | 16400 | 56401 | Reserved. Do not read or write without confirmation. |
| #2201 | 16402 | 56403 | Reserved. Do not read or write without confirmation. |
| #2202 | 16404 | 56405 | Reserved. Do not read or write without confirmation. |
| #2203 | 16406 | 56407 | Reserved. Do not read or write without confirmation. |
| #2204 | 16408 | 56409 | Reserved. Do not read or write without confirmation. |
| #2205 | 16410 | 56411 | Reserved. Do not read or write without confirmation. |
| #2206 | 16412 | 56413 | Reserved. Do not read or write without confirmation. |
| #2207 | 16414 | 56415 | Reserved. Do not read or write without confirmation. |
| #2208 | 16416 | 56417 | Reserved. Do not read or write without confirmation. |
| #2209 | 16418 | 56419 | Reserved. Do not read or write without confirmation. |
| #2210 | 16420 | 56421 | Reserved. Do not read or write without confirmation. |
| #2211 | 16422 | 56423 | Reserved. Do not read or write without confirmation. |
| #2212 | 16424 | 56425 | Reserved. Do not read or write without confirmation. |
| #2213 | 16426 | 56427 | Reserved. Do not read or write without confirmation. |
| #2214 | 16428 | 56429 | Reserved. Do not read or write without confirmation. |
| #2215 | 16430 | 56431 | Reserved. Do not read or write without confirmation. |
| #2216 | 16432 | 56433 | Reserved. Do not read or write without confirmation. |
| #2217 | 16434 | 56435 | Reserved. Do not read or write without confirmation. |
| #2218 | 16436 | 56437 | Reserved. Do not read or write without confirmation. |
| #2219 | 16438 | 56439 | Reserved. Do not read or write without confirmation. |
| #2220 | 16440 | 56441 | Reserved. Do not read or write without confirmation. |
| #2221 | 16442 | 56443 | Reserved. Do not read or write without confirmation. |
| #2222 | 16444 | 56445 | Reserved. Do not read or write without confirmation. |
| #2223 | 16446 | 56447 | Reserved. Do not read or write without confirmation. |
| #2224 | 16448 | 56449 | Reserved. Do not read or write without confirmation. |
| #2225 | 16450 | 56451 | Reserved. Do not read or write without confirmation. |
| #2226 | 16452 | 56453 | Reserved. Do not read or write without confirmation. |
| #2227 | 16454 | 56455 | Reserved. Do not read or write without confirmation. |
| #2228 | 16456 | 56457 | Reserved. Do not read or write without confirmation. |
| #2229 | 16458 | 56459 | Reserved. Do not read or write without confirmation. |
| #2230 | 16460 | 56461 | Reserved. Do not read or write without confirmation. |
| #2231 | 16462 | 56463 | Reserved. Do not read or write without confirmation. |
| #2232 | 16464 | 56465 | Reserved. Do not read or write without confirmation. |
| #2233 | 16466 | 56467 | Reserved. Do not read or write without confirmation. |
| #2234 | 16468 | 56469 | Reserved. Do not read or write without confirmation. |
| #2235 | 16470 | 56471 | Reserved. Do not read or write without confirmation. |
| #2236 | 16472 | 56473 | Reserved. Do not read or write without confirmation. |
| #2237 | 16474 | 56475 | Reserved. Do not read or write without confirmation. |
| #2238 | 16476 | 56477 | Reserved. Do not read or write without confirmation. |
| #2239 | 16478 | 56479 | Reserved. Do not read or write without confirmation. |
| #2240 | 16480 | 56481 | Reserved. Do not read or write without confirmation. |
| #2241 | 16482 | 56483 | Reserved. Do not read or write without confirmation. |
| #2242 | 16484 | 56485 | Reserved. Do not read or write without confirmation. |
| #2243 | 16486 | 56487 | Reserved. Do not read or write without confirmation. |
| #2244 | 16488 | 56489 | Reserved. Do not read or write without confirmation. |
| #2245 | 16490 | 56491 | Reserved. Do not read or write without confirmation. |
| #2246 | 16492 | 56493 | Reserved. Do not read or write without confirmation. |
| #2247 | 16494 | 56495 | Reserved. Do not read or write without confirmation. |
| #2248 | 16496 | 56497 | Reserved. Do not read or write without confirmation. |
| #2249 | 16498 | 56499 | Reserved. Do not read or write without confirmation. |
| #2250 | 16500 | 56501 | Reserved. Do not read or write without confirmation. |
| #2251 | 16502 | 56503 | Reserved. Do not read or write without confirmation. |
| #2252 | 16504 | 56505 | Reserved. Do not read or write without confirmation. |
| #2253 | 16506 | 56507 | Reserved. Do not read or write without confirmation. |
| #2254 | 16508 | 56509 | Reserved. Do not read or write without confirmation. |
| #2255 | 16510 | 56511 | Reserved. Do not read or write without confirmation. |
| #2256 | 16512 | 56513 | Reserved. Do not read or write without confirmation. |
| #2257 | 16514 | 56515 | Reserved. Do not read or write without confirmation. |
| #2258 | 16516 | 56517 | Reserved. Do not read or write without confirmation. |
| #2259 | 16518 | 56519 | Reserved. Do not read or write without confirmation. |
| #2260 | 16520 | 56521 | Reserved. Do not read or write without confirmation. |
| #2261 | 16522 | 56523 | Reserved. Do not read or write without confirmation. |
| #2262 | 16524 | 56525 | Reserved. Do not read or write without confirmation. |
| #2263 | 16526 | 56527 | Reserved. Do not read or write without confirmation. |
| #2264 | 16528 | 56529 | Reserved. Do not read or write without confirmation. |
| #2265 | 16530 | 56531 | Reserved. Do not read or write without confirmation. |
| #2266 | 16532 | 56533 | Reserved. Do not read or write without confirmation. |
| #2267 | 16534 | 56535 | Reserved. Do not read or write without confirmation. |
| #2268 | 16536 | 56537 | Reserved. Do not read or write without confirmation. |
| #2269 | 16538 | 56539 | Reserved. Do not read or write without confirmation. |
| #2270 | 16540 | 56541 | Reserved. Do not read or write without confirmation. |
| #2271 | 16542 | 56543 | Reserved. Do not read or write without confirmation. |
| #2272 | 16544 | 56545 | Reserved. Do not read or write without confirmation. |
| #2273 | 16546 | 56547 | Reserved. Do not read or write without confirmation. |
| #2274 | 16548 | 56549 | Reserved. Do not read or write without confirmation. |
| #2275 | 16550 | 56551 | Reserved. Do not read or write without confirmation. |
| #2276 | 16552 | 56553 | Reserved. Do not read or write without confirmation. |
| #2277 | 16554 | 56555 | Reserved. Do not read or write without confirmation. |
| #2278 | 16556 | 56557 | Reserved. Do not read or write without confirmation. |
| #2279 | 16558 | 56559 | Reserved. Do not read or write without confirmation. |
| #2280 | 16560 | 56561 | Reserved. Do not read or write without confirmation. |
| #2281 | 16562 | 56563 | Reserved. Do not read or write without confirmation. |
| #2282 | 16564 | 56565 | Reserved. Do not read or write without confirmation. |
| #2283 | 16566 | 56567 | Reserved. Do not read or write without confirmation. |
| #2284 | 16568 | 56569 | Reserved. Do not read or write without confirmation. |
| #2285 | 16570 | 56571 | Reserved. Do not read or write without confirmation. |
| #2286 | 16572 | 56573 | Reserved. Do not read or write without confirmation. |
| #2287 | 16574 | 56575 | Reserved. Do not read or write without confirmation. |
| #2288 | 16576 | 56577 | Reserved. Do not read or write without confirmation. |
| #2289 | 16578 | 56579 | Reserved. Do not read or write without confirmation. |
| #2290 | 16580 | 56581 | Reserved. Do not read or write without confirmation. |
| #2291 | 16582 | 56583 | Reserved. Do not read or write without confirmation. |
| #2292 | 16584 | 56585 | Reserved. Do not read or write without confirmation. |
| #2293 | 16586 | 56587 | Reserved. Do not read or write without confirmation. |
| #2294 | 16588 | 56589 | Reserved. Do not read or write without confirmation. |
| #2295 | 16590 | 56591 | Reserved. Do not read or write without confirmation. |
| #2296 | 16592 | 56593 | Reserved. Do not read or write without confirmation. |
| #2297 | 16594 | 56595 | Reserved. Do not read or write without confirmation. |
| #2298 | 16596 | 56597 | Reserved. Do not read or write without confirmation. |
| #2299 | 16598 | 56599 | Reserved. Do not read or write without confirmation. |
| #2300 | 16600 | 56601 | Reserved. Do not read or write without confirmation. |
| #2301 | 16602 | 56603 | Reserved. Do not read or write without confirmation. |
| #2302 | 16604 | 56605 | Reserved. Do not read or write without confirmation. |
| #2303 | 16606 | 56607 | Reserved. Do not read or write without confirmation. |
| #2304 | 16608 | 56609 | Reserved. Do not read or write without confirmation. |
| #2305 | 16610 | 56611 | Reserved. Do not read or write without confirmation. |
| #2306 | 16612 | 56613 | Reserved. Do not read or write without confirmation. |
| #2307 | 16614 | 56615 | Reserved. Do not read or write without confirmation. |
| #2308 | 16616 | 56617 | Reserved. Do not read or write without confirmation. |
| #2309 | 16618 | 56619 | Reserved. Do not read or write without confirmation. |
| #2310 | 16620 | 56621 | Reserved. Do not read or write without confirmation. |
| #2311 | 16622 | 56623 | Reserved. Do not read or write without confirmation. |
| #2312 | 16624 | 56625 | Reserved. Do not read or write without confirmation. |
| #2313 | 16626 | 56627 | Reserved. Do not read or write without confirmation. |
| #2314 | 16628 | 56629 | Reserved. Do not read or write without confirmation. |
| #2315 | 16630 | 56631 | Reserved. Do not read or write without confirmation. |
| #2316 | 16632 | 56633 | Reserved. Do not read or write without confirmation. |
| #2317 | 16634 | 56635 | Reserved. Do not read or write without confirmation. |
| #2318 | 16636 | 56637 | Reserved. Do not read or write without confirmation. |
| #2319 | 16638 | 56639 | Reserved. Do not read or write without confirmation. |
| #2320 | 16640 | 56641 | Reserved. Do not read or write without confirmation. |
| #2321 | 16642 | 56643 | Reserved. Do not read or write without confirmation. |
| #2322 | 16644 | 56645 | Reserved. Do not read or write without confirmation. |
| #2323 | 16646 | 56647 | Reserved. Do not read or write without confirmation. |
| #2324 | 16648 | 56649 | Reserved. Do not read or write without confirmation. |
| #2325 | 16650 | 56651 | Reserved. Do not read or write without confirmation. |
| #2326 | 16652 | 56653 | Reserved. Do not read or write without confirmation. |
| #2327 | 16654 | 56655 | Reserved. Do not read or write without confirmation. |
| #2328 | 16656 | 56657 | Reserved. Do not read or write without confirmation. |
| #2329 | 16658 | 56659 | Reserved. Do not read or write without confirmation. |
| #2330 | 16660 | 56661 | Reserved. Do not read or write without confirmation. |
| #2331 | 16662 | 56663 | Reserved. Do not read or write without confirmation. |
| #2332 | 16664 | 56665 | Reserved. Do not read or write without confirmation. |
| #2333 | 16666 | 56667 | Reserved. Do not read or write without confirmation. |
| #2334 | 16668 | 56669 | Reserved. Do not read or write without confirmation. |
| #2335 | 16670 | 56671 | Reserved. Do not read or write without confirmation. |
| #2336 | 16672 | 56673 | Reserved. Do not read or write without confirmation. |
| #2337 | 16674 | 56675 | Reserved. Do not read or write without confirmation. |
| #2338 | 16676 | 56677 | Reserved. Do not read or write without confirmation. |
| #2339 | 16678 | 56679 | Reserved. Do not read or write without confirmation. |
| #2340 | 16680 | 56681 | Reserved. Do not read or write without confirmation. |
| #2341 | 16682 | 56683 | Reserved. Do not read or write without confirmation. |
| #2342 | 16684 | 56685 | Reserved. Do not read or write without confirmation. |
| #2343 | 16686 | 56687 | Reserved. Do not read or write without confirmation. |
| #2344 | 16688 | 56689 | Reserved. Do not read or write without confirmation. |
| #2345 | 16690 | 56691 | Reserved. Do not read or write without confirmation. |
| #2346 | 16692 | 56693 | Reserved. Do not read or write without confirmation. |
| #2347 | 16694 | 56695 | Reserved. Do not read or write without confirmation. |
| #2348 | 16696 | 56697 | Reserved. Do not read or write without confirmation. |
| #2349 | 16698 | 56699 | Reserved. Do not read or write without confirmation. |
| #2350 | 16700 | 56701 | Reserved. Do not read or write without confirmation. |
| #2351 | 16702 | 56703 | Reserved. Do not read or write without confirmation. |
| #2352 | 16704 | 56705 | Reserved. Do not read or write without confirmation. |
| #2353 | 16706 | 56707 | Reserved. Do not read or write without confirmation. |
| #2354 | 16708 | 56709 | Reserved. Do not read or write without confirmation. |
| #2355 | 16710 | 56711 | Reserved. Do not read or write without confirmation. |
| #2356 | 16712 | 56713 | Reserved. Do not read or write without confirmation. |
| #2357 | 16714 | 56715 | Reserved. Do not read or write without confirmation. |
| #2358 | 16716 | 56717 | Reserved. Do not read or write without confirmation. |
| #2359 | 16718 | 56719 | Reserved. Do not read or write without confirmation. |
| #2360 | 16720 | 56721 | Reserved. Do not read or write without confirmation. |
| #2361 | 16722 | 56723 | Reserved. Do not read or write without confirmation. |
| #2362 | 16724 | 56725 | Reserved. Do not read or write without confirmation. |
| #2363 | 16726 | 56727 | Reserved. Do not read or write without confirmation. |
| #2364 | 16728 | 56729 | Reserved. Do not read or write without confirmation. |
| #2365 | 16730 | 56731 | Reserved. Do not read or write without confirmation. |
| #2366 | 16732 | 56733 | Reserved. Do not read or write without confirmation. |
| #2367 | 16734 | 56735 | Reserved. Do not read or write without confirmation. |
| #2368 | 16736 | 56737 | Reserved. Do not read or write without confirmation. |
| #2369 | 16738 | 56739 | Reserved. Do not read or write without confirmation. |
| #2370 | 16740 | 56741 | Reserved. Do not read or write without confirmation. |
| #2371 | 16742 | 56743 | Reserved. Do not read or write without confirmation. |
| #2372 | 16744 | 56745 | Reserved. Do not read or write without confirmation. |
| #2373 | 16746 | 56747 | Reserved. Do not read or write without confirmation. |
| #2374 | 16748 | 56749 | Reserved. Do not read or write without confirmation. |
| #2375 | 16750 | 56751 | Reserved. Do not read or write without confirmation. |
| #2376 | 16752 | 56753 | Reserved. Do not read or write without confirmation. |
| #2377 | 16754 | 56755 | Reserved. Do not read or write without confirmation. |
| #2378 | 16756 | 56757 | Reserved. Do not read or write without confirmation. |
| #2379 | 16758 | 56759 | Reserved. Do not read or write without confirmation. |
| #2380 | 16760 | 56761 | Reserved. Do not read or write without confirmation. |
| #2381 | 16762 | 56763 | Reserved. Do not read or write without confirmation. |
| #2382 | 16764 | 56765 | Reserved. Do not read or write without confirmation. |
| #2383 | 16766 | 56767 | Reserved. Do not read or write without confirmation. |
| #2384 | 16768 | 56769 | Reserved. Do not read or write without confirmation. |
| #2385 | 16770 | 56771 | Reserved. Do not read or write without confirmation. |
| #2386 | 16772 | 56773 | Reserved. Do not read or write without confirmation. |
| #2387 | 16774 | 56775 | Reserved. Do not read or write without confirmation. |
| #2388 | 16776 | 56777 | Reserved. Do not read or write without confirmation. |
| #2389 | 16778 | 56779 | Reserved. Do not read or write without confirmation. |
| #2390 | 16780 | 56781 | Reserved. Do not read or write without confirmation. |
| #2391 | 16782 | 56783 | Reserved. Do not read or write without confirmation. |
| #2392 | 16784 | 56785 | Reserved. Do not read or write without confirmation. |
| #2393 | 16786 | 56787 | Reserved. Do not read or write without confirmation. |
| #2394 | 16788 | 56789 | Reserved. Do not read or write without confirmation. |
| #2395 | 16790 | 56791 | Reserved. Do not read or write without confirmation. |
| #2396 | 16792 | 56793 | Reserved. Do not read or write without confirmation. |
| #2397 | 16794 | 56795 | Reserved. Do not read or write without confirmation. |
| #2398 | 16796 | 56797 | Reserved. Do not read or write without confirmation. |
| #2399 | 16798 | 56799 | Reserved. Do not read or write without confirmation. |
| #2400 | 16800 | 56801 | Reserved. Do not read or write without confirmation. |
| #2401 | 16802 | 56803 | Reserved. Do not read or write without confirmation. |
| #2402 | 16804 | 56805 | Reserved. Do not read or write without confirmation. |
| #2403 | 16806 | 56807 | Reserved. Do not read or write without confirmation. |
| #2404 | 16808 | 56809 | Reserved. Do not read or write without confirmation. |
| #2405 | 16810 | 56811 | Reserved. Do not read or write without confirmation. |
| #2406 | 16812 | 56813 | Reserved. Do not read or write without confirmation. |
| #2407 | 16814 | 56815 | Reserved. Do not read or write without confirmation. |
| #2408 | 16816 | 56817 | Reserved. Do not read or write without confirmation. |
| #2409 | 16818 | 56819 | Reserved. Do not read or write without confirmation. |
| #2410 | 16820 | 56821 | Reserved. Do not read or write without confirmation. |
| #2411 | 16822 | 56823 | Reserved. Do not read or write without confirmation. |
| #2412 | 16824 | 56825 | Reserved. Do not read or write without confirmation. |
| #2413 | 16826 | 56827 | Reserved. Do not read or write without confirmation. |
| #2414 | 16828 | 56829 | Reserved. Do not read or write without confirmation. |
| #2415 | 16830 | 56831 | Reserved. Do not read or write without confirmation. |
| #2416 | 16832 | 56833 | Reserved. Do not read or write without confirmation. |
| #2417 | 16834 | 56835 | Reserved. Do not read or write without confirmation. |
| #2418 | 16836 | 56837 | Reserved. Do not read or write without confirmation. |
| #2419 | 16838 | 56839 | Reserved. Do not read or write without confirmation. |
| #2420 | 16840 | 56841 | Reserved. Do not read or write without confirmation. |
| #2421 | 16842 | 56843 | Reserved. Do not read or write without confirmation. |
| #2422 | 16844 | 56845 | Reserved. Do not read or write without confirmation. |
| #2423 | 16846 | 56847 | Reserved. Do not read or write without confirmation. |
| #2424 | 16848 | 56849 | Reserved. Do not read or write without confirmation. |
| #2425 | 16850 | 56851 | Reserved. Do not read or write without confirmation. |
| #2426 | 16852 | 56853 | Reserved. Do not read or write without confirmation. |
| #2427 | 16854 | 56855 | Reserved. Do not read or write without confirmation. |
| #2428 | 16856 | 56857 | Reserved. Do not read or write without confirmation. |
| #2429 | 16858 | 56859 | Reserved. Do not read or write without confirmation. |
| #2430 | 16860 | 56861 | Reserved. Do not read or write without confirmation. |
| #2431 | 16862 | 56863 | Reserved. Do not read or write without confirmation. |
| #2432 | 16864 | 56865 | Reserved. Do not read or write without confirmation. |
| #2433 | 16866 | 56867 | Reserved. Do not read or write without confirmation. |
| #2434 | 16868 | 56869 | Reserved. Do not read or write without confirmation. |
| #2435 | 16870 | 56871 | Reserved. Do not read or write without confirmation. |
| #2436 | 16872 | 56873 | Reserved. Do not read or write without confirmation. |
| #2437 | 16874 | 56875 | Reserved. Do not read or write without confirmation. |
| #2438 | 16876 | 56877 | Reserved. Do not read or write without confirmation. |
| #2439 | 16878 | 56879 | Reserved. Do not read or write without confirmation. |
| #2440 | 16880 | 56881 | Reserved. Do not read or write without confirmation. |
| #2441 | 16882 | 56883 | Reserved. Do not read or write without confirmation. |
| #2442 | 16884 | 56885 | Reserved. Do not read or write without confirmation. |
| #2443 | 16886 | 56887 | Reserved. Do not read or write without confirmation. |
| #2444 | 16888 | 56889 | Reserved. Do not read or write without confirmation. |
| #2445 | 16890 | 56891 | Reserved. Do not read or write without confirmation. |
| #2446 | 16892 | 56893 | Reserved. Do not read or write without confirmation. |
| #2447 | 16894 | 56895 | Reserved. Do not read or write without confirmation. |
| #2448 | 16896 | 56897 | Reserved. Do not read or write without confirmation. |
| #2449 | 16898 | 56899 | Reserved. Do not read or write without confirmation. |
| #2450 | 16900 | 56901 | Reserved. Do not read or write without confirmation. |
| #2451 | 16902 | 56903 | Reserved. Do not read or write without confirmation. |
| #2452 | 16904 | 56905 | Reserved. Do not read or write without confirmation. |
| #2453 | 16906 | 56907 | Reserved. Do not read or write without confirmation. |
| #2454 | 16908 | 56909 | Reserved. Do not read or write without confirmation. |
| #2455 | 16910 | 56911 | Reserved. Do not read or write without confirmation. |
| #2456 | 16912 | 56913 | Reserved. Do not read or write without confirmation. |
| #2457 | 16914 | 56915 | Reserved. Do not read or write without confirmation. |
| #2458 | 16916 | 56917 | Reserved. Do not read or write without confirmation. |
| #2459 | 16918 | 56919 | Reserved. Do not read or write without confirmation. |
| #2460 | 16920 | 56921 | Reserved. Do not read or write without confirmation. |
| #2461 | 16922 | 56923 | Reserved. Do not read or write without confirmation. |
| #2462 | 16924 | 56925 | Reserved. Do not read or write without confirmation. |
| #2463 | 16926 | 56927 | Reserved. Do not read or write without confirmation. |
| #2464 | 16928 | 56929 | Reserved. Do not read or write without confirmation. |
| #2465 | 16930 | 56931 | Reserved. Do not read or write without confirmation. |
| #2466 | 16932 | 56933 | Reserved. Do not read or write without confirmation. |
| #2467 | 16934 | 56935 | Reserved. Do not read or write without confirmation. |
| #2468 | 16936 | 56937 | Reserved. Do not read or write without confirmation. |
| #2469 | 16938 | 56939 | Reserved. Do not read or write without confirmation. |
| #2470 | 16940 | 56941 | Reserved. Do not read or write without confirmation. |
| #2471 | 16942 | 56943 | Reserved. Do not read or write without confirmation. |
| #2472 | 16944 | 56945 | Reserved. Do not read or write without confirmation. |
| #2473 | 16946 | 56947 | Reserved. Do not read or write without confirmation. |
| #2474 | 16948 | 56949 | Reserved. Do not read or write without confirmation. |
| #2475 | 16950 | 56951 | Reserved. Do not read or write without confirmation. |
| #2476 | 16952 | 56953 | Reserved. Do not read or write without confirmation. |
| #2477 | 16954 | 56955 | Reserved. Do not read or write without confirmation. |
| #2478 | 16956 | 56957 | Reserved. Do not read or write without confirmation. |
| #2479 | 16958 | 56959 | Reserved. Do not read or write without confirmation. |
| #2480 | 16960 | 56961 | Reserved. Do not read or write without confirmation. |
| #2481 | 16962 | 56963 | Reserved. Do not read or write without confirmation. |
| #2482 | 16964 | 56965 | Reserved. Do not read or write without confirmation. |
| #2483 | 16966 | 56967 | Reserved. Do not read or write without confirmation. |
| #2484 | 16968 | 56969 | Reserved. Do not read or write without confirmation. |
| #2485 | 16970 | 56971 | Reserved. Do not read or write without confirmation. |
| #2486 | 16972 | 56973 | Reserved. Do not read or write without confirmation. |
| #2487 | 16974 | 56975 | Reserved. Do not read or write without confirmation. |
| #2488 | 16976 | 56977 | Reserved. Do not read or write without confirmation. |
| #2489 | 16978 | 56979 | Reserved. Do not read or write without confirmation. |
| #2490 | 16980 | 56981 | Reserved. Do not read or write without confirmation. |
| #2491 | 16982 | 56983 | Reserved. Do not read or write without confirmation. |
| #2492 | 16984 | 56985 | Reserved. Do not read or write without confirmation. |
| #2493 | 16986 | 56987 | Reserved. Do not read or write without confirmation. |
| #2494 | 16988 | 56989 | Reserved. Do not read or write without confirmation. |
| #2495 | 16990 | 56991 | Reserved. Do not read or write without confirmation. |
| #2496 | 16992 | 56993 | Reserved. Do not read or write without confirmation. |
| #2497 | 16994 | 56995 | Reserved. Do not read or write without confirmation. |
| #2498 | 16996 | 56997 | Reserved. Do not read or write without confirmation. |
| #2499 | 16998 | 56999 | Reserved. Do not read or write without confirmation. |

## Appendix D. Serial diagnostic frames

The request travels from the M350 master to the external slave. The reply travels in the opposite direction. Values are hexadecimal. The last two bytes are the CRC, low byte first.

| Function | Master request | Normal slave reply |
|---|---|---|
| 01H | `01 01 00 13 00 13 8C 02` | `01 01 03 01 03 04 6C BD` |
| 02H | `01 02 00 C4 00 14 39 F8` | `01 02 03 03 05 09 4B 18` |
| 03H | `01 03 00 6B 00 03 74 17` | `01 03 06 03 E8 07 D0 0B B8 46 9E` |
| 04H | `01 04 00 08 00 01 B0 08` | `01 04 02 01 2C B9 7D` |
| 0FH | `01 0F 00 06 00 0C 02 03 04 E4 E5` | `01 0F 00 06 00 0C B5 CF` |
| 10H | `01 10 00 05 00 02 04 08 07 0A 09 46 97` | `01 10 00 05 00 02 51 C9` |

## Related links

- [M350 V1 / V2 firmware downloads](https://foinnccnc.com/pages/m350-resources-firmware)
- [Modbus Application Protocol Specification V1.1b3](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf)
- [Modbus Serial Line Protocol and Implementation Guide V1.02](https://www.modbus.org/file/secure/modbusoverserial.pdf)
