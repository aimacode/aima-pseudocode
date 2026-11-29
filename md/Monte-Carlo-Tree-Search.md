


# MONTE-CARLO-TREE-SEARCH

## AIMA4e

__function__ MONTE-CARLO-TREE-SEARCH(_state_) __returns__ _an action_  
&emsp;_tree_ &larr; NODE(_state_)  
&emsp;__while__ IS-TIME-REMAINING() __do__  
&emsp;&emsp;&emsp;_leaf_ &larr; SELECT(_tree_)  
&emsp;&emsp;&emsp;_child_ &larr; EXPAND(_leaf_)  
&emsp;&emsp;&emsp;_result_ &larr; SIMULATE(_child_)  
&emsp;&emsp;&emsp;BACK-PROPAGATE(_result_, _child_)  
&emsp;__return__ the move in ACTIONS(_state_) whose node has highest number of playouts  

---
__Figure 5.11__ The Monte Carlo tree search algorithm. A game tree, _tree_, is initialized, and then we repeat a cycle of SELECT / EXPAND / SIMULATE / BACK-PROPAGATE until we run out of time, and return the move that led to the node with the highest number of playouts.
