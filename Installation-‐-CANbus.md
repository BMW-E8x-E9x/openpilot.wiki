
**In order for openpilot to be able to control vehicle speed, it needs to access to ignition status, PT-CAN and F-CAN.** (F-CAN doesn't need to be connected with VO540 )

Connection requirement:
| Car | **F_Can** | **PT_Can** |
| ---- | -------- | ---------- |
| E8x with DCC | Y | Y |
| E8x without DCC | o | Y |
| E9x with DCC| Y | Y |

Refer to [opendbc-BMW](https://github.com/dzid26/opendbc-BMW-E8x-E9x) to explore and contribute to decoding of BMW CAN messages.


CANbus connections description:

| Wire      |  **Main** & secondary color | Harness pin | Description                | Access location code |
| --------- | ------------------          | ---------  | ------------------          |------       |
| PT_CAN_H  | **blue** &  red             | CAN0H      |powertrain CAN               |   X10548    |
| PT_CAN_L  | **red**                     | CAN0L      |powertrain CAN               |   X10549    |
| F_CAN_H   |  **white** & yellow         | CAN1H      |chases CAN (see table above) |   X13722    |
| F_CAN_L   |  **white** & blue           | CAN1L      |chassis CAN                   |   X13723    |
| Optional: |                             |            |                             |             |
| KL_15     |  **green** & red            | IGN        |ignition indicator terminal  |   X10550    |
| K_CAN_H   |  **orange** & green         | CAN2H      |body CAN (optional)          |   X15003    |
| K_CAN_L   |  **green**                  | CAN2L      |body CAN (optional)          |   X15004    |
| D_CAN_H   |  **white** & yellow         | CAN3H (obd)|diagnostic bus (optional)    | X19527 OBDII pin 6  |
| D_CAN_L   |  **white** & blue           | CAN3L (obd)|diagnostic bus (optional)    | X19527 OBDII pin 14 |

StepperServoCAN can be added to F-CAN bus after desoldering 120ohm termination resistor from the PCB.
<img src="https://github.com/user-attachments/assets/dd243657-9e25-4f4a-a7aa-0fb16f23851d" height="200" />




[PT-CAN](https://www.newtis.info/tisv2/a/en/e90-335i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x8/x8091-x8091/Ck5ibwF8) and Ignition status are available as splices exposed within [big wire-loom](https://www.newtis.info/tisv2/a/en/e90-325i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x1/x10550-x10550/SQCw5q4) in a corner above foot-rest plastic.
[F-CAN](https://www.newtis.info/tisv2/a/en/e90-335i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x1/x14024-x14024/B5OUNoSj) is available as splices exposed in a [wire-loom](https://www.e90post.com/forums/showpost.php?p=20414970&postcount=9) below front of the driver door frame (under foot-well floor lining).
*(This is for LHD car. Verify CANbus placement for RHD)*