# PASSIVE-ADP-AGENT

## AIMA3e
__function__ Passive-ADP-Agent(_percept_) __returns__ and action  
&emsp;__inputs__: _percept_, a percept indication the current state _s'_ and reward signal _r'_  
&emsp;__persistent__: _&pi;_, a fixed policy  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_mdp_, an MDP with model _P_, rewards _R_, discount &gamma;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_U_, a table of utilities, initially empty  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_N<sub>sa</sub>_, a table of frequencies for state-action pairs, initially zero  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_N<sub>s'|sa</sub>_, a table of outcome frequencies given state-action pairs, initially zero  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_s_, _a_, the previous state and action, initially null  
&emsp;__if__ _s'_ is new __then__ _U_[_s'_] &larr; _r'_; _R_[_s'_] &larr; _r'_  
&emsp;__if__ _s_ is not null __then__  
&emsp;&emsp;&emsp;increment _N<sub>sa</sub>_[_s_, _a_] and _N<sub>s'|sa</sub>_[_s'_, _s_, _a_]  
&emsp;&emsp;&emsp;__for each__ _t_ such that _N<sub>s'|sa</sub>_[_t_, _s_, _a_] is nonzero __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_P_(_t_ | _s_, _a_) &larr; _N<sub>s'|sa</sub>_[_t_, _s_, _a_] / _N<sub>sa</sub>_[_s_, _a_]  
&emsp;_U_ &larr; Policy-Evaluation(_&pi;_, _U_, _mdp_)  
&emsp;__if__ _s'_.Terminal? __then__ _s_, _a_ &larr; null __else__ _s_, _a_ &larr; _s'_, _&pi;_[_s'_]  

---
__Figure ??__ A passive reinforcement learning agent based on adaptive dynamic programming. The Policy-Evaluation function solves the fixed-policy Bellman equations, as described on page ??.

---

## AIMA4e
__function__ PASSIVE-ADP-LEARNER(_percept_) __returns__ an action  
&emsp;__inputs__: _percept_, a percept indicating the current state _s&prime;_ and reward signal _r_  
&emsp;__persistent__: _&pi;_, a fixed policy  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_mdp_, an MDP with model _P_, rewards _R_, actions _A_, discount _&gamma;_  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_U_, a table of utilities for states, initially empty  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_N_<sub>_s&prime;_&vert;_s_,_a_</sub>, a table of outcome count vectors indexed by state and action, initially zero  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_s_, _a_, the previous state and action, initially null  

&emsp;__if__ _s&prime;_ is new __then__ _U_\[_s&prime;_\] &larr; 0  
&emsp;__if__ _s_ is not null __then__  
&emsp;&emsp;&emsp;increment _N_<sub>_s&prime;_&vert;_s_,_a_</sub>\[_s_, _a_\]\[_s&prime;_\]  
&emsp;&emsp;&emsp;_R_\[_s_, _a_, _s&prime;_\] &larr; _r_  
&emsp;&emsp;&emsp;add _a_ to _A_\[_s_\]  
&emsp;&emsp;&emsp;__P__(&middot; &vert; _s_, _a_) &larr; NORMALIZE(_N_<sub>_s&prime;_&vert;_s_,_a_</sub>\[_s_, _a_\])  
&emsp;&emsp;&emsp;_U_ &larr; POLICYEVALUATION(_&pi;_, _U_, _mdp_)  
&emsp;&emsp;&emsp;_s_, _a_ &larr; _s&prime;_, _&pi;_\[_s&prime;_\]  
&emsp;&emsp;&emsp;return _a_  

---
__Figure 22.2__ A passive reinforcement learning agent based on adaptive dynamic programming. The agent chooses a value for _&gamma;_ and then incrementally computes the _P_ and _R_ values of the MDP. The POLICY-EVALUATION function solves the fixed-policy Bellman equations, as described on page __??__.
