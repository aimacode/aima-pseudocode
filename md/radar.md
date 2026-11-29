# RADAR

## AIMA4e
\#_Aircraft_(_EntryTime_ = _t_) &sim; _Poisson_(_&lambda;<sub>a</sub>_)  
_Exits_(_a_, _t_) &sim; __if__ _InFlight_(_a_, _t_) __then__ _Boolean_(_&alpha;<sub>e</sub>_)  
_InFlight_(_a_, _t_) = (_t_ = _EntryTime_(_a_)) &or; (_InFlight_(_a_, _t_ &minus; 1) &and; &not; _Exits_(_a_, _t_ &minus; 1))  
_X_(_a_, _t_) &sim; __if__ _t_ = _EntryTime_(_a_) __then__ _InitX_()  
&emsp;__else if__ _InFlight_(_a_, _t_) __then__ &#x1D4A9;(__F__ _X_(_a_, _t_ &minus; 1), __&Sigma;__<sub>_x_</sub>)  
\#_Blip_(_Source_ = _a_, _Time_ = _t_) &sim; __if__ _InFlight_(_a_, _t_) __then__ _Bernoulli_(_DetectionProb_(_X_(_a_, _t_)))  
\#_Blip_(_Time_ = _t_) &sim; _Poisson_(_&lambda;<sub>f</sub>_)  
_Z_(_b_) &sim; __if__ _Source_(_b_) = _null_ __then__ _UniformZ_(_R_) __else__ &#x1D4A9;(__H__ _X_(_Source_(_b_), _Time_(_b_)), __&Sigma;__<sub>_z_</sub>)  

---
__Figure 15.9__ An OUPM for radar tracking of multiple targets with false alarms, detection failure, and entry and exit of aircraft. The rate at which new aircraft enter the scene is _&lambda;<sub>a</sub>_, while the probability per time step that an aircraft exits the scene is _&alpha;<sub>e</sub>_. False alarm blips (i.e., ones not produced by an aircraft) appear uniformly in space at a rate of _&lambda;<sub>f</sub>_ per time step. The probability that an aircraft is detected (i.e., produces a blip) depends on its current position.
