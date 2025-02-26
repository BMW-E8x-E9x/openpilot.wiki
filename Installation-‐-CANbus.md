
**In order for openpilot to be able to control vehicle speed, it needs to access to ignition status, PT-CAN and F-CAN.** (F-CAN doesn't need to be connected with VO540 )

Full CAN connections are [here](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/wiki/BMW-CAN-table).  But we don't need it all. 

Connection requirement:
| Car | **F_Can** | **PT_Can** |
| ---- | -------- | ---------- |
| DCC VO544 | Y | Y |
| CC VO544 | o | Y |
| E9x with DCC| Y | Y |

It is possible to code in DCC in many

## Where can CAN be accessed?

There are many places, but this one is best ;)


**PT-CAN** and Ignition status are spliced in a big wire-loom in the driver footwell corner above footrest plastic cover.
<img width="585" alt="image" src="https://github.com/user-attachments/assets/143bc182-d893-4e43-b6f3-cea9604bd17f" />
<img width="205" alt="image" src="https://github.com/user-attachments/assets/a84fd4bf-6db3-4279-9475-6a372fa00bde" />


"Splices" are just wires twisted together and covered with a plastic sleeve. As all CANbus, PT-CAN has two splices - CAN Low and CAN High. 

We need to add wire to each one of them and route it to the harness.

**F-CAN** is available as splices exposed in a wire-loom below front of the driver door frame (under footwell floor lining).
*(This is for LHD car. Verify CANbus placement for RHD)* 
<img width="585" alt="image" src="https://github.com/user-attachments/assets/ba75c2cf-44e9-4e8f-ab75-3a8ed560758e" />

F-CAN was harder to access as it required popping door step panel and lifting carpet floor a bit while adding a new wires to splice pair.

## Harness
Comma Harness Box can be used, but also it can be easily DIY'ed using a resistor, jumpers and screw terminals, as currently we don't need switching between the busses (this may change for ACC option). 
The resistor can be probably between 100-400 ohms. 

<img height="300" alt="Schematic" src="https://github.com/user-attachments/assets/a1e2b333-744f-4167-9d5a-0ddb180b7f2a" />
<img height="220"  alt="breakoutboard" src="https://github.com/user-attachments/assets/8c027613-95af-432c-ae6f-db258b98dd63" />


And finally, BMW CAN mapping is [here](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/blob/7e2588c87513a0093001721d9bb0757a5e08ccef/selfdrive/car/bmw/values.py#L33-L37).

And on the car side is [here](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/wiki/BMW-CAN-table).