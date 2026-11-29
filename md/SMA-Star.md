# SMA\*

## AIMA4e

This algorithm is not a figure of the book: section 3.5.5 describes SMA\* in words and refers to the online code repository for the complete algorithm. The implementation is `sma_star_search` in [aima-python](https://github.com/aimacode/aima-python/blob/master/aima/search.py).

__function__ SMA\*(_problem_, _memory_) __returns__ a solution node or _failure_  
&emsp;_root_ &larr; NODE(_problem_.INITIAL)  
&emsp;_tree_ &larr; a tree holding _root_ as its only node  
&emsp;__while__ _true_ __do__  
&emsp;&emsp;&emsp;_n_ &larr; the newest node of _tree_ with the lowest PRIORITY, among the goal nodes and the nodes with a successor not in _tree_  
&emsp;&emsp;&emsp;__if__ there is no such _n_ __or__ PRIORITY(_n_) = &infin; __then return__ _failure_  
&emsp;&emsp;&emsp;__if__ _problem_.IS-GOAL(_n_.STATE) __then return__ _n_  
&emsp;&emsp;&emsp;__if__ _tree_ holds _memory_ nodes __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_worst_ &larr; the oldest leaf of _tree_ other than _root_ and _n_ with the highest _f_  
&emsp;&emsp;&emsp;&emsp;&emsp;__if__ there is no such _worst_ __then__ /\* _tree_ is one path that fills the memory \*/  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_n_._f_ &larr; &infin;; mark every successor of _n_ as generated; BACKUP(_n_.PARENT)  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__continue__  
&emsp;&emsp;&emsp;&emsp;&emsp;remove _worst_ from _tree_  
&emsp;&emsp;&emsp;&emsp;&emsp;_worst_.PARENT.FORGOTTEN[_worst_.ACTION] &larr; _worst_._f_  
&emsp;&emsp;&emsp;&emsp;&emsp;BACKUP(_worst_.PARENT)  
&emsp;&emsp;&emsp;_s_ &larr; NEXT-SUCCESSOR(_n_) /\* a new one, else the forgotten one with the lowest _f_ \*/  
&emsp;&emsp;&emsp;__if__ _problem_.IS-GOAL(_s_.STATE) __then__ _s_._f_ &larr; max(_n_._f_, _g_(_s_) + _h_(_s_))  
&emsp;&emsp;&emsp;__else if__ DEPTH(_s_) &ge; _memory_ &minus; 1 __or__ _s_ has no successors __then__ _s_._f_ &larr; &infin;  
&emsp;&emsp;&emsp;__else__ _s_._f_ &larr; max(_n_._f_, _g_(_s_) + _h_(_s_), the _f_ remembered for _s_, if any)  
&emsp;&emsp;&emsp;add _s_ to _tree_ as a child of _n_  
&emsp;&emsp;&emsp;BACKUP(_n_)  

__function__ PRIORITY(_n_) __returns__ the _f_ of the next successor _n_ would generate  
&emsp;__if__ _n_ is a goal __or__ _n_ has successors never generated __then return__ _n_._f_  
&emsp;__return__ the lowest value in _n_.FORGOTTEN  

__function__ BACKUP(_n_)  
&emsp;__while__ _n_ is not null __and__ every successor of _n_ has been generated __do__  
&emsp;&emsp;&emsp;_f_ &larr; the lowest _f_ among the children of _n_ in _tree_ and the values in _n_.FORGOTTEN  
&emsp;&emsp;&emsp;__if__ _f_ = _n_._f_ __then return__  
&emsp;&emsp;&emsp;_n_._f_ &larr; _f_  
&emsp;&emsp;&emsp;_n_ &larr; _n_.PARENT  

---
__Section 3.5.5__ SMA\* proceeds like A\* until the search tree holds _memory_ nodes; then it drops the worst leaf and backs its _f_-value up to the parent, which regenerates the forgotten subtree only when every other path looks worse. It expands the newest best leaf and deletes the oldest worst leaf, so the two never coincide. It returns the best solution reachable within the memory.
