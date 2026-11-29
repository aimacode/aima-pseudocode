# GENERATE-MARKOV-LETTERS

## AIMA4e
__function__ GENERATE-MARKOV-LETTERS(_&lambda;_) __returns__ a vector of letters  
&emsp;_n_ &sim; _Poisson_(_&lambda;_)  
&emsp;_letters_ &larr; \[ \]  
&emsp;_letter\_probs_ &larr; MARKOV-INITIAL()  
&emsp;__for__ _i_ = 1 __to__ _n_ __do__  
&emsp;&emsp;&emsp;_letters_\[_i_\] &sim; _Categorical_(_letter\_probs_)  
&emsp;&emsp;&emsp;_letter\_probs_ &larr; MARKOV-TRANSITION(_letters_\[_i_\])  
&emsp;__return__ _letters_  

---
__Figure 15.15__ Generative program for an improved optical character recognition model that generates letters according to a letter bigram model whose pairwise letter frequencies are estimated from a list of English words.
