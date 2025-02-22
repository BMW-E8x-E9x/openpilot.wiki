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


Each cruise control option can operate in mph or kph (can be changed globally via vehicle setting or only for cruise using NCSExpert). Currently control units are [hardcoded](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/blob/master-ci/selfdrive/car/bmw/carstate.py#L110) to metric for better control resolution.
