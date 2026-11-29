# BIBF-SEARCH

## AIMA4e

__function__ BIBF-SEARCH(_problem<sub>F</sub>_, _f<sub>F</sub>_, _problem<sub>B</sub>_, _f<sub>B</sub>_) __returns__ a solution node, or _failure_  
&emsp;_node<sub>F</sub>_ &larr; NODE(_problem<sub>F</sub>_.INITIAL)&emsp;&emsp;&emsp;/\* Node for a start state \*/  
&emsp;_node<sub>B</sub>_ &larr; NODE(_problem<sub>B</sub>_.INITIAL)&emsp;&emsp;&emsp;/\* Node for a goal state \*/  
&emsp;_frontier<sub>F</sub>_ &larr; a priority queue ordered by _f<sub>F</sub>_, with _node<sub>F</sub>_ as an element  
&emsp;_frontier<sub>B</sub>_ &larr; a priority queue ordered by _f<sub>B</sub>_, with _node<sub>B</sub>_ as an element  
&emsp;_reached<sub>F</sub>_ &larr; a lookup table, with one key _node<sub>F</sub>_.STATE and value _node<sub>F</sub>_  
&emsp;_reached<sub>B</sub>_ &larr; a lookup table, with one key _node<sub>B</sub>_.STATE and value _node<sub>B</sub>_  
&emsp;_solution_ &larr; _failure_  
&emsp;__while not__ TERMINATED(_solution_, _frontier<sub>F</sub>_, _frontier<sub>B</sub>_) __do__  
&emsp;&emsp;&emsp;__if__ _f<sub>F</sub>_(TOP(_frontier<sub>F</sub>_)) < _f<sub>B</sub>_(TOP(_frontier<sub>B</sub>_)) __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_solution_ &larr; PROCEED(_F_, _problem<sub>F</sub>_ _frontier<sub>F</sub>_, _reached<sub>F</sub>_, _reached<sub>B</sub>_, _solution_)  
&emsp;&emsp;&emsp;__else__ _solution_ &larr; PROCEED(_B_, _problem<sub>B</sub>_, _frontier<sub>B</sub>_, _reached<sub>B</sub>_, _reached<sub>F</sub>_, _solution_)  
&emsp;__return__ _solution_  

__function__ PROCEED(_dir_, _problem_, _frontier_, _reached_, _reached<sub>2</sub>_, _solution_) __returns__ a solution  
&emsp;&emsp;&emsp;&emsp;&emsp;/\* Expand node on frontier; check against the other frontier in _reached<sub>2</sub>_. \*/  
&emsp;&emsp;&emsp;&emsp;&emsp;/\* The variable "dir" is the direction: either F for forward or B for backward. \*/  
&emsp;_node_ &larr; POP(_frontier_)  
&emsp;__for each__ _child_ __in__ EXPAND(_problem_, _node_) __do__  
&emsp;&emsp;&emsp;_s_ &larr; _child_.STATE  
&emsp;&emsp;&emsp;__if__ _s_ not in _reached_ __or__ PATH-COST(_child_) < PATH-COST(_reached_[_s_]) __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_reached_[_s_] &larr; _child_  
&emsp;&emsp;&emsp;&emsp;&emsp;add _child_ to _frontier_  
&emsp;&emsp;&emsp;&emsp;&emsp;__if__ _s_ is in _reached<sub>2</sub>_ __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_solution<sub>2</sub>_ &larr; JOIN-NODES(_dir_, _child_, _reached<sub>2</sub>_[s]))  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__if__ PATH-COST(_solution<sub>2</sub>_) < PATH-COST(_solution_) __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_solution_ &larr; _solution<sub>2</sub>_  
&emsp;__return__ _solution_  

---
__Figure 3.14__ Bidirectional best-first search keeps two frontiers and two tables of reached states. When a path in one frontier reaches a state that was also reached in the other half of the search, the two paths are joined (by the function JOIN-NODES) to form a solution. The first solution we get is not guaranteed to be the best; the function TERMINATED determines when to stop looking for new solutions.
