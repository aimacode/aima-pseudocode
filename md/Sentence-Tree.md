# SENTENCE-TREE

## AIMA3e

[ [S [NP-SBJ-2 Her eyes]  
&emsp;&emsp;[VP were  
&emsp;&emsp;&emsp;&emsp;[VP glazed  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[NP *-2]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[SBAR-ADV as if  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[S [NP-SBJ she]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[VP did n’t  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[VP [VP hear [NP *-1]]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;or  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[VP [ADVP even] see [NP *-1]]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[NP-1 him]]]]]]]]  
.]

---
__Figure ??__ Annotated tree for the sentence “Her eyes were glazed as if she didn’t hear or even
see him.” from the Penn Treebank. Note that in this grammar there is a distinction between an object
noun phrase (_NP_) and a subject noun phrase (_NP-SBJ_). Note also a grammatical phenomenon we have
not covered yet: the movement of a phrase from one part of the tree to another. This tree analyzes
the phrase “hear or even see him” as consisting of two constituent _VP_ s, [VP hear [NP *-1]] and [VP
[ADVP even] see [NP *-1]], both of which have a missing object, denoted *-1, which refers to the _NP_
labeled elsewhere in the tree as [NP-1 him].

---

## AIMA4e
[ [_S_ [_NP_-2 __Her eyes__]  
&emsp;&emsp;[_VP_ __were__  
&emsp;&emsp;&emsp;&emsp;[_VP_ __glazed__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_NP_ \*-2]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_SBAR-ADV_ __as if__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_S_ [_NP_ __she__]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_VP_ __did n’t__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_VP_ [_VP_ __hear__ [_NP_ \*-1]]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__or__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_VP_ [_ADVP_ __even__] __see__ [_NP_ \*-1]]  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;[_NP_-1 __him__]]]]]]]]  
&emsp;.]  

---
__Figure 23.8__ Annotated tree for the sentence “Her eyes were glazed as if she didn’t hear or even see him.” from the Penn Treebank. Note a grammatical phenomenon we have not covered yet: the movement of a phrase from one part of the tree to another. This tree analyzes the phrase “hear or even see him” as consisting of two constituent *VP*s, [_VP_ __hear__ [_NP_ \*-1]] and [_VP_ [_ADVP_ __even__] __see__ [_NP_ \*-1]], both of which have a missing object, denoted \*-1, which refers to the _NP_ labeled elsewhere in the tree as [_NP_-1 __him__]. Similarly, the [_NP_ \*-2] refers to the [_NP_-2 __Her eyes__].
