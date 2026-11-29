# DEPTH-LIMITED-SEARCH

## AIMA4e

__function__ ITERATIVE-DEEPENING-SEARCH(_problem_) __returns__ a solution node or _failure_  
&emsp;__for__ _depth_ = 0 __to__ &infin; __do__  
&emsp;&emsp;&emsp;_result_ &larr; DEPTH-LIMITED-SEARCH(_problem_, _depth_)  
&emsp;&emsp;&emsp;__if__ _result_ &ne; _cutoff_ __then return__ _result_  

__function__ DEPTH-LIMITED-SEARCH(_problem_, _&ell;_) __returns__ a node or _failure_ or _cutoff_  
&emsp;_frontier_ &larr; a LIFO queue (stack) with NODE(_problem_.INITIAL) as an element  
&emsp;_result_ &larr; _failure_  
&emsp;__while not__ IS-EMPTY(_frontier_) __do__  
&emsp;&emsp;&emsp;_node_ &larr; POP(_frontier_)  
&emsp;&emsp;&emsp;__if__ _problem_.IS-GOAL(_node_.STATE) __then return__ _node_  
&emsp;&emsp;&emsp;__if__ DEPTH(_node_) > _&ell;_ __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_result_ &larr; _cutoff_  
&emsp;&emsp;&emsp;__else if not__ IS-CYCLE(_node_) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;__for each__ _child_ __in__ EXPAND(_problem_, _node_) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;add _child_ to _frontier_  
&emsp;__return__ _result_  

---
__Figure 3.12__ Iterative deepening and depth-limited tree-like search. Iterative deepening repeatedly applies depth-limited search with increasing limits. It returns one of three different types of values: either a solution node; or _failure_, when it has exhausted all nodes and proved there is no solution at any depth; or _cutoff_, to mean there might be a solution at a deeper depth than _&ell;_. This is a tree-like search algorithm that does not keep track of _reached_ states, and thus uses much less memory than best-first search, but runs the risk of visiting the same state multiple times on different paths. Also, if the IS-CYCLE check does not check _all_ cycles, then the algorithm may get caught in a loop.

## AIMA3e
__function__ DEPTH-LIMITED-SEARCH(_problem_,_limit_) __returns__ a solution, or failure/cutoff  
&emsp;__return__ RECURSIVE\-DLS(MAKE\-NODE(_problem_.INITIAL\-STATE),_problem_,_limit_)  

__function__ RECURSIVE\-DLS(_node_,_problem_,_limit_) __returns__ a solution, or failure/cutoff  
&emsp;__if__ _problem_.GOAL-TEST(_node_.STATE) __then return__ SOLUTION(_node_)  
&emsp;__else if__ _limit_ = 0 __then return__ _cutoff_  
&emsp;__else__  
&emsp;&emsp;&emsp;_cutoff\_occurred?_ &larr; false  
&emsp;&emsp;&emsp;__for each__ _action_ __in__ _problem_.ACTIONS(_node_.STATE) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_child_ &larr; CHILD\-NODE(_problem_,_node_,_action_)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_result_ &larr; RECURSIVE\-DLS(_child_,_problem_,_limit_\-1)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__if__ _result_ = _cutoff_ __then__ _cutoff\_occurred?_ &larr; true  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__else if__ _result_ &ne; _failure_ __then return__ _result_  
&emsp;&emsp;&emsp;__if__ _cutoff\_occurred?_ __then return__ _cutoff_ __else return__ _failure_  

---
__Figure__ ?? A recursive implementation of depth\-limited tree search.
