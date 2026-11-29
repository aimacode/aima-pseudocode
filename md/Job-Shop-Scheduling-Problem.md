# JOB-SHOP-SCHEDULING-PROBLEM

## AIMA4e

_Jobs_({_AddEngine1_ &#8826; _AddWheels1_ &#8826; _Inspect1_},  
&emsp;&emsp;{_AddEngine2_ &#8826; _AddWheels2_ &#8826; _Inspect2_})  

_Resources_(_EngineHoists_(1), _WheelStations_(1), _Inspectors_(_e2_), _LugNuts_(500))  

_Action_(_AddEngine1_, DURATION:30,  
&emsp;&emsp;USE:_EngineHoists_(1))  
_Action_(_AddEngine2_, DURATION:60,  
&emsp;&emsp;USE:_EngineHoists_(1))  
_Action_(_AddWheels1_, DURATION:30,  
&emsp;&emsp;CONSUME:_LugNuts_(20), USE:_WheelStations_(1))  
_Action_(_AddWheels2_, DURATION:15,  
&emsp;&emsp;CONSUME:_LugNuts_(20), USE:_WheelStations_(1))  
_Action_(_Inspect<sub>i</sub>_, DURATION:10,  
&emsp;&emsp;USE:_Inspectors_(1))  

---
__Figure 11.13__ A job-shop scheduling problem for assembling two cars, with resource constraints. The notation _A_ &#8826; _B_ means that action _A_ must precede action _B_.


## AIMA3e
_Jobs({AddEngine1 ≺ AddWheels1 ≺ Inspect1 },_  
&emsp;_{AddEngine2 ≺ AddWheels2 ≺ Inspect2 })_  
_Resources(EngineHoists(1), WheelStations(1), Inspectors(2), LugNuts(500))_  
_Action(AddEngine1_, DURATION: 30,  
&emsp;USE: _EngineHoists(1))_  
_Action(AddEngine2_, DURATION: 60,  
&emsp;USE: _EngineHoists(1))_  
_Action(AddWheels1_, DURATION: 30,  
&emsp;CONSUME: _LugNuts(20),_ USE: _WheelStations(1))_  
_Action(AddWheels2_, DURATION: 15,  
&emsp;CONSUME: _LugNuts(20)_, USE: _WheelStations(1))_  
_Action(Inspect<sub>i</sub>_, DURATION: 10,  
&emsp;USE: _Inspectors(1))_

---
__Figure ??__ A job-shop scheduling problem for assembling two cars, with resource constraints. The
notation _A_ ≺ _B_ means that action _A_ must precede action _B_.
