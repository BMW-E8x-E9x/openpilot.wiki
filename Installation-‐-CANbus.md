This is development fork for openpilot integration specific to BMW E-series 2008-2013. (BMW E8x, E9x, maybe E60).
(My car is E82 with added DCC and servotronic).

- **Lateral control** is optional and supported via external steering actuator based on [StepperServoCAN](https://github.com/dzid26/StepperServoCAN).
- **Longitudinal control** is supported via injecting cruise control +/- stalk commands.
Since it uses cruise control CAN bus requests to adjust speed it inherits limitation of the stock cruise control, such as minimum 20mph engagement speed and acceleration rates.
The speed target relies purely on openpilot vision model and it may not always be accurate too.

BMW E-series 2008-2013 have 3 vehicle options regarding the cruise control:
- VO540 **[supported]** - normal cruise control - managed by ECU and typical for 1-series, but can be relatively easily programmed to VO544 on 6-cylinder cars[using NCSExpert](https://www.1addicts.com/forums/showthread.php?t=1138536)
- VO544 **[supported]**  - dynamic cruise control (DCC) - managed by DSC and enables brake activation if speed target is far from actual speed. This option is often present in  3-series and all E92.
- VO541 **[not yet supported]**  - active cruise control (ACC) - BMW's radar solution - this is rare option and reportedly, it had issues with going out of calibration. It probably would work with openpilot, but was not validated. I am investigating ACC interfaces and it they will allow for proper brake/gas control even for cars without ACC.


Each cruise control option can operate in mph or kph (can be changed globally via vehicle setting or only for cruise using NCSExpert). Currently control units are [hardcoded](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/blob/master-ci/selfdrive/car/bmw/carstate.py#L110) to metric for better control resolution. TODO autodetection of cruise units.

**In order for openpilot to be able to control vehicle speed, it needs to access ignition status, PT-CAN and F-CAN.** (F-CAN doesn't need to be connected with VO540)

Connection requirement:
| Car | **F_Can** | **PT_Can** |
| ---- | -------- | ---------- |
| E8x with DCC | Y | Y |
| E8x without DCC | o | Y |
| E9x with DCC| Y | Y |

Refer to [opendbc-BMW](https://github.com/dzid26/opendbc-BMW-E8x-E9x) to explore and contribute to decoding of BMW CAN messages.


DIY hardware connections:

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
| D_CAN_H   |  **white** & yellow         | CAN3H (obd)|diagnostic bus (optional)    | OBD2 pin 6  |
| D_CAN_L   |  **white** & blue           | CAN3L (obd)|diagnostic bus (optional)    | OBD2 pin 14 |

STEPPER_SERVO_CAN can be connected instead of K-CAN or added to F-CAN network after desoldering 120 ohm termination resistor from the PCB.

[PT-CAN](https://www.newtis.info/tisv2/a/en/e90-335i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x8/x8091-x8091/Ck5ibwF8) and Ignition status are available as splices exposed within [big wire-loom](https://www.newtis.info/tisv2/a/en/e90-325i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x1/x10550-x10550/SQCw5q4) in a corner above foot-rest plastic.
[F-CAN](https://www.newtis.info/tisv2/a/en/e90-335i-lim/components-connectors/plug-in-comb-type-solder-connectors/connectors-from-x1/x14024-x14024/B5OUNoSj) is available as splices exposed in a [wire-loom](https://www.e90post.com/forums/showpost.php?p=20414970&postcount=9) below front of the driver door frame (under foot-well floor lining).
*(This is for LHD car. Verify CANbus placement for RHD)*