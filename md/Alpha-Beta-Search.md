# ALPHA-BETA-SEARCH

## AIMA4e

__function__ ALPHA-BETA-SEARCH(_game_, _state_) __returns__ an action  
&emsp;player &larr; _game_.TO-MOVE(_state_)  
&emsp;_value_, _move_ &larr; MAX-VALUE(_game_, _state_, &minus;&infin;, &plus;&infin;)  
&emsp;__return__ _move_  

__function__ MAX-VALUE(_game_, _state_, _&alpha;_, _&beta;_) __returns__ a (_utility_, _move_) pair  
&emsp;__if__ _game_.IS-TERMINAL(_state_) __then return__ _game_.UTILITY(_state_, _player_), _null_  
&emsp;_v_ &larr; &minus;&infin;  
&emsp;__for each__ _a_ __in__ _game_.ACTIONS(_state_) __do__  
&emsp;&emsp;&emsp;_v2_, _a2_ &larr; MIN-VALUE(_game_, _game_.RESULT(_state_, _a_), _&alpha;_, _&beta;_)  
&emsp;&emsp;&emsp;__if__ _v2_ > _v_ __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_v_, _move_ &larr; _v2_, _a_  
&emsp;&emsp;&emsp;&emsp;&emsp;_&alpha;_ &larr; MAX(_&alpha;_, _v_)  
&emsp;&emsp;&emsp;__if__ _v_ &ge; _&beta;_ __then return__ _v_, _move_  
&emsp;__return__ _v_, _move_  

__function__ MIN-VALUE(_game_, _state_, _&alpha;_, _&beta;_) __returns__ a (_utility_, _move_) pair  
&emsp;__if__ _game_.IS-TERMINAL(_state_) __then return__ _game_.UTILITY(_state_, _player_), _null_  
&emsp;_v_ &larr; &plus;&infin;  
&emsp;__for each__ _a_ __in__ _game_.ACTIONS(_state_) __do__  
&emsp;&emsp;&emsp;_v2_, _a2_ &larr; MAX-VALUE(_game_, _game_.RESULT(_state_, _a_), _&alpha;_, _&beta;_)  
&emsp;&emsp;&emsp;__if__ _v2_ < _v_ __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_v_, _move_ &larr; _v2_, _a_  
&emsp;&emsp;&emsp;&emsp;&emsp;_&beta;_ &larr; MIN(_&beta;_, _v_)  
&emsp;&emsp;&emsp;__if__ _v_ &le; _&alpha;_ __then return__ _v_, _move_  
&emsp;__return__ _v_, _move_  

---
__Figure 5.7__ The alpha&ndash;beta search algorithm. Notice that these functions are the same as the MINIMAX-SEARCH functions in Figure ??, except that we maintain bounds in the variables _&alpha;_ and _&beta;_, and use them to cut off search when a value is outside the bounds.

## AIMA3e
__function__ ALPHA-BETA-SEARCH(_state_) __returns__ an action  
&emsp;_v_ &larr; MAX\-VALUE(_state_, &minus;&infin;, &plus;&infin;)  
&emsp;__return__ the _action_ in ACTIONS(_state_) with value _v_  

---
__function__ MAX\-VALUE(_state_, _&alpha;_, _&beta;_) __returns__ _a utility value_  
&emsp;__if__ TERMINAL\-TEST(_state_) __then return__ UTILITY(_state_)  
&emsp;_v_ &larr; &minus;&infin;  
&emsp;__for each__ _a_ __in__ ACTIONS(_state_) __do__  
&emsp;&emsp;&emsp;_v_ &larr; MAX(_v_, MIN\-VALUE(RESULT(_state_, _a_), _&alpha;_, _&beta;_))  
&emsp;&emsp;&emsp;__if__ _v_ &ge; _&beta;_ __then return__ _v_  
&emsp;&emsp;&emsp;_&alpha;_ &larr; MAX(_&alpha;_, _v_)  
&emsp;__return__ _v_  

---
__function__ MIN\-VALUE(_state_, _&alpha;_, _&beta;_) __returns__ _a utility value_  
&emsp;__if__ TERMINAL\-TEST(_state_) __then return__ UTILITY(_state_)  
&emsp;_v_ &larr; &plus;&infin;  
&emsp;__for each__ _a_ __in__ ACTIONS(_state_) __do__  
&emsp;&emsp;&emsp;_v_ &larr; MIN(_v_, MAX\-VALUE(RESULT(_state_, _a_), _&alpha;_, _&beta;_))  
&emsp;&emsp;&emsp;__if__ _v_ &le; _&alpha;_ __then return__ _v_  
&emsp;&emsp;&emsp;_&beta;_ &larr; MIN(_&beta;_, _v_)  
&emsp;__return__ _v_  


---
__Figure__ ?? The alpha\-beta search algorithm. Notice that these routines are the same as the MINIMAX functions in Figure ??, except for the two lines in each of MIN\-VALUE and MAX\-VALUE that maintain _&alpha;_ and _&beta;_ (and the bookkeeping to pass these parameters along).
