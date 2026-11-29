# MODEL-SELECTION

## AIMA4e
__function__ MODEL-SELECTION(_Learner_, _examples_, _k_) __returns__ a (hypothesis, error rate) pair  

&emsp;_err_ &larr; an array, indexed by _size_, storing validation-set error rates  
&emsp;_training\_set_, _test\_set_ &larr; a partition of _examples_ into two sets  
&emsp;__for__ _size_ = 1 __to__ &infin; __do__  
&emsp;&emsp;&emsp;_err_\[_size_\] &larr; CROSS-VALIDATION(_Learner_, _size_, _training\_set_, _k_)  
&emsp;&emsp;&emsp;__if__ _err_ is starting to increase significantly __then__  
&emsp;&emsp;&emsp;&emsp;&emsp;_best\_size_ &larr; the value of _size_ with minimum _err_\[_size_\]  
&emsp;&emsp;&emsp;&emsp;&emsp;_h_ &larr; _Learner_(_best\_size_, _training\_set_)  
&emsp;&emsp;&emsp;&emsp;&emsp;__return__ _h_, ERROR-RATE(_h_, _test\_set_)  

---
__function__ CROSS-VALIDATION(_Learner_, _size_, _examples_, _k_) __returns__ error rate  

&emsp;_N_ &larr; the number of _examples_  
&emsp;_errs_ &larr; 0  
&emsp;__for__ _i_ = 1 __to__ _k_ __do__  
&emsp;&emsp;&emsp;_validation\_set_ &larr; _examples_\[(_i_ &minus; 1) &times; _N_/_k_:_i_ &times; _N_/_k_\]  
&emsp;&emsp;&emsp;_training\_set_ &larr; _examples_ &minus; _validation\_set_  
&emsp;&emsp;&emsp;_h_ &larr; _Learner_(_size_, _training\_set_)  
&emsp;&emsp;&emsp;_errs_ &larr; _errs_ &plus; ERROR-RATE(_h_, _validation\_set_)  
&emsp;__return__ _errs_ / _k_&emsp;&emsp;/\* average error rate on validation sets, across k-fold cross-validation \*/  

---
__Figure 19.8__ An algorithm to select the model that has the lowest validation error. It builds models of increasing complexity, and choosing the one with best empirical error rate, _err_, on the validation data set. _Learner_(_size_, _examples_) returns a hypothesis whose complexity is set by the parameter _size_, and which is trained on _examples_. In CROSS-VALIDATION, each iteration of the __for__ loop selects a different slice of the _examples_ as the validation set, and keeps the other examples as the training set. It then returns the average validation set error over all the folds. Once we have determined which value of the _size_ parameter is best, MODEL-SELECTION returns the model (i.e., learner/hypothesis) of that size, trained on all the training examples, along with its error rate on the held-out test examples.

---

In the fourth edition, cross vaidation wrapper has been renamed to Model-Selection.

