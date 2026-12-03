# M350 Modbus RTU Guides

Use the [M350 Modbus RTU Operation Guide](M350-Modbus-RTU-Operation-Guide.en.md) for serial configuration, supported functions, NC macro instructions, and the slave register address tables. See the [address table appendices](M350-Modbus-RTU-Operation-Guide.en.md#address-overview) when looking up other readable registers.

## Test with M3X

Choose the example that matches the role you want to test. Both examples include screenshots of the M3X web interface and the M350 V2 panel.

| M350 role | M3X role | Example |
|---|---|---|
| Master | Simulated slave | [Read, change, and verify holding register 98](M3X-Testing-Example/M350-as-Master.en.md). Enter a new value on the M350 panel, then confirm the readback on M350 and M3X. |
| Slave | Master | [Read the Z-axis coordinates](M3X-Testing-Example/M350-as-Slave.en.md). Compare work Z and machine Z with the M350 panel, then try periodic reads. |

The master example uses [`macro_m3x98test.nc`](M3X-Testing-Example/macro_m3x98test.nc). Keep the lowercase `macro_` filename prefix to enable macro parsing. The slave example sends read-only requests from the M3X browser interface and requires no NC program on M350.
