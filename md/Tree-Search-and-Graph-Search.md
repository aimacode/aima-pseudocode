# BEST-FIRST-SEARCH

## AIMA4e

__function__ BEST-FIRST-SEARCH(_problem_, _f_) __returns__ a solution node or _failure_  
&emsp;_node_ &larr; NODE(STATE=_problem_.INITIAL)  
&emsp;_frontier_ &larr; a priority queue ordered by _f_, with _node_ as an element  
&emsp;_reached_ &larr; a lookup table, with one entry with key _problem_.INITIAL and value _node_  
&emsp;__while not__ IS-EMPTY(_frontier_) __do__  
&emsp;&emsp;&emsp;_node_ &larr; POP(_frontier_)  
&emsp;&emsp;&emsp;__if__ _problem_.IS-GOAL(_node_.STATE) __then return__ _node_  
&emsp;&emsp;&emsp;__for each__ _child_ __in__ EXPAND(_problem_, _node_) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_s_ &larr; _child_.STATE  
&emsp;&emsp;&emsp;&emsp;&emsp;__if__ _s_ is not in _reached_ __or__ _child_.PATH-COST < _reached_[_s_].PATH-COST __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_reached_[_s_] &larr; _child_  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;add _child_ to _frontier_  
&emsp;__return__ _failure_  

__function__ EXPAND(_problem_, _node_) __yields__ nodes  
&emsp;_s_ &larr; _node_.STATE  
&emsp;__for each__ _action_ __in__ _problem_.ACTIONS(_s_) __do__  
&emsp;&emsp;&emsp;_s'_ &larr; _problem_.RESULT(_s_, _action_)  
&emsp;&emsp;&emsp;_cost_ &larr; _node_.PATH-COST + _problem_.ACTION-COST(_s_, _action_, _s'_)  
&emsp;&emsp;&emsp;__yield__ NODE(STATE=_s'_, PARENT=_node_, ACTION=_action_, PATH-COST=_cost_)  

---
__Figure 3.7__ The best-first search algorithm, and the function for expanding a node. The data structures used here are described in Section ??. See Appendix B for __yield__.

# TREE-SEARCH and GRAPH-SEARCH
## AIMA3e
__function__ TREE-SEARCH(_problem_) __returns__ a solution, or failure  
&emsp;initialize the frontier using the initial state of _problem_  
&emsp;__loop do__  
&emsp;&emsp;&emsp;__if__ the frontier is empty __then return__ failure  
&emsp;&emsp;&emsp;choose a leaf node and remove it from the frontier  
&emsp;&emsp;&emsp;__if__ the node contains a goal state __then return__ the corresponding solution  
&emsp;&emsp;&emsp;expand the chosen node, adding the resulting nodes to the frontier  

---
__function__ GRAPH-SEARCH(_problem_) __returns__ a solution, or failure  
&emsp;initialize the frontier using the initial state of _problem_  
&emsp;**_initialize the explored set to be empty_**  
&emsp;__loop do__  
&emsp;&emsp;&emsp;__if__ the frontier is empty __then return__ failure  
&emsp;&emsp;&emsp;choose a leaf node and remove it from the frontier  
&emsp;&emsp;&emsp;__if__ the node contains a goal state __then return__ the corresponding solution  
&emsp;&emsp;&emsp;**_add the node to the explored set_**  
&emsp;&emsp;&emsp;expand the chosen node, adding the resulting nodes to the frontier  
&emsp;&emsp;&emsp;&emsp;**_only if not in the frontier or explored set_**

---
__Figure__ ?? An informal description of the general tree\-search and graph\-search algorithms. The parts of GRAPH\-SEARCH marked in bold italic are the additions needed to handle repeated states.
