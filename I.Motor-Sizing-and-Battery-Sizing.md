# Motor Sizing:
## Weight Attached to First Servo:
* M=Weight 0f (Swimming part1+part2+part3 + tail)
* M=(135.6+71.9+55.2)*1.05+(3.6)1.38
* M=277.52g
* M=0.277kg
## Weight Attached to Second Servo:
* M=Weight 0f (Swimming part2+part3 + tail)
* M=(71.9+55.2)*1.05+(3.6)1.38
* M=138.5g
* M=0.139kg
## Weight Attached to Third Servo:
* M=Weight 0f (Swimming part3 + tail)
* M=(55.2)*1.05+(3.6)1.38
* M=63.9g
* M=0.064kg
## Force and Torque on First servo:
* Force:-
  * F=0.277*9.81
  * F=2.718N
* Torque:-
  * T=2.718*0.05
  * T=0.136N-M
  * T=1.385Kg-cm
## Force and Torque on Second servo:
* Force:-
  * F=0.139*9.81
  * F=1.364N
* Torque:-
  * T=1.364*0.03
  * T=0.041N-M
  * T=0.418Kg-cm
## Force and Torque on Third servo:
* Force:-
  * F=0.064*9.81
  * F=0.628N
* Torque:-
  * T=0.628*0.04
  * T=0.026N-M
  * T=0.266Kg-cm
# Battery Sizing:
* From specifications
* Servo Motor stall current=650mA
* Number of servo motors required are=3
* Servo motor current 3*650mA=1950mA @ 5V
* Considering Factor of safety
* Total current =1950mA*1.2=2340mA @ 5V
### Hence the Battery should supply at least 2.4A at 5v
2Ah battery can run the system nearly 45min
## Adapter specifications
|SL.NO|Parameters|Specifications|
|-----|----------|--------------|
|1|Input voltage|100-240v AC|
|2|Frequency|50Hz|
|3|Output Voltage|5V|
|4|Current|2.5A|

