# REFINEMENT-HIGH-LEVEL-ACTIONS

## AIMA4e

_Refinement_(_Go_(_Home_, _SFO_),  
&emsp;STEPS: \[_Drive_(_Home_, _SFOLongTermParking_),  
&emsp;&emsp;&emsp;&emsp;_Shuttle_(_SFOLongTermParking_, _SFO_)\] )  
_Refinement_(_Go_(_Home_, _SFO_),  
&emsp;STEPS: \[_Taxi_(_Home_, _SFO_)\] )  

_Refinement_(_Navigate_(\[_a_, _b_\], \[_x_, _y_\]),  
&emsp;PRECOND: _a_ = _x_ &and; _b_ = _y_  
&emsp;STEPS: \[ \] )  
_Refinement_(_Navigate_(\[_a_, _b_\], \[_x_, _y_\]),  
&emsp;PRECOND: _Connected_(\[_a_, _b_\], \[_a_ &minus; 1, _b_\])  
&emsp;STEPS: \[_Left_, _Navigate_(\[_a_ &minus; 1, _b_\], \[_x_, _y_\])\] )  
_Refinement_(_Navigate_(\[_a_, _b_\], \[_x_, _y_\]),  
&emsp;PRECOND: _Connected_(\[_a_, _b_\], \[_a_ + 1, _b_\])  
&emsp;STEPS: \[_Right_, _Navigate_(\[_a_ + 1, _b_\], \[_x_, _y_\])\] )  
...  

---
__Figure 11.7__ Definitions of possible refinements for two high-level actions: going to San Francisco airport and navigating in the vacuum world. In the latter case, note the recursive nature of the refinements and the use of preconditions.


## AIMA3e

_Refinement (Go(Home, SFO),_  
&emsp;STEPS: _[Drive(Home, SFOLongTermParking ),_  
&emsp;&emsp;&emsp;_Shuttle(SFOLongTermParking, SFO)] )_  
_Refinement (Go(Home, SFO),_  
&emsp;STEPS: _[Taxi(Home, SFO)] )_  

---
_Refinement(Navigate([a, b], [x, y]),_  
&emsp;PRECOND: _a = x ∧ b = y_  
&emsp;STEPS: [ ] )  
_Refinement(Navigate([a, b], [x, y]),_  
&emsp;PRECOND: _Connected ([a, b], [a − 1, b])_  
&emsp;STEPS: _[Left , Navigate([a − 1, b], [x, y])] )_  
_Refinement (Navigate([a, b], [x, y]),_  
&emsp;PRECOND: _Connected ([a, b], [a + 1, b])_  
&emsp;STEPS: _[Right , Navigate([a + 1, b], [x, y])] )_  
...

---
__Figure ??__ Definitions of possible refinements for two high-level actions: going to San Francisco
airport and navigating in the vacuum world. In the latter case, note the recursive nature of the refine-
ments and the use of preconditions.
