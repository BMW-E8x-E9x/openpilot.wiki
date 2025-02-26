## Steering rack
BMW E-series has several steering rack options and ratios:
- hydraulic power steering (heaviest) - 6cyl engines, etc
- hydraulic power steering with servotronic valve (lighter) - M3 rack
- electric power steering (EPS) (lightest) - smaller engines

Hydraulic power steering can be recognized by the steering fluid reservoir cap under the hood. 

(For best lateral performance, OP may need manual tuning to account different assist levels).

It is unlikely that E-series EPS steering can be controlled via CAN bus (though someone could try to hack into it e.g. [like this ](https://icanhack.nl/blog/vw-part1/)).

## Steering column
While the steering racks differ, the steering column for E8x, E9x are mostly dimensionally the same (so far).

<img width="800" alt="image" src="https://github.com/user-attachments/assets/0ab6a40c-c139-4d9b-9316-d528819c0f9b"> Type A (corrugated)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1699c52b-b6fd-4cba-9db0-a0462777cfa1"> Type B (ribs) 

(They are also very cheap.)


## Actuator mounts
Steering column shape allow for the actuator to be attached on its retractable shaft:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/29b15f02-bc71-4579-a412-7d9048bd1b92">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/3d641e04-294c-4c5f-9b1b-442dae336018">

### Assemblies
So far there are two solution:
- **[Nema17](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/wiki/Nema17-actuator-mount)** geared motor with helical gears
  - good for most roads
  - uses two half-gears that click on the shaft
  - doesn't feel smooth at high load
- **[Nema23](https://github.com/dzid26/openpilot-for-BMW-E8x-E9x/wiki/Nema23-actuator-mount)** motor with a belt and pulleys
  - it's a work in progress
  - should be good for all roads
  - needs removal of shaft end-bolt to install the belt and the pulley 
  - should be smoother under load


