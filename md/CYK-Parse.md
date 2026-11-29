# CYK-PARSE

## AIMA3e
__function__ CYK-Parse(_words_, _grammar_) __returns__ _P_, a table of probabilities  
&emsp;_N_ &larr; Length(_words_)  
&emsp;_M_ &larr; the number of nonterminal symbols in _grammar_  
&emsp;_P_ &larr; an array of size [_M_, _N_, _N_], initially all 0  
&emsp;/\* insert lexical rules for each word \*/  
&emsp;__for__ _i_ = 1 __to__ _N_ __do__  
&emsp;&emsp;__for__ __each__ rule of form (_X_ &rarr; _words<sub>i</sub>_[_P_]) __do__  
&emsp;&emsp;&emsp;_P_[_X_, _i_, 1] &larr; p  
&emsp;/\* Combine first and second parts of right-hand sides of rules, from short to long \*/  
&emsp;__for__ _length_ = 2 __to__ _N_ __do__  
&emsp;&emsp;__for__ _start_ = 1 __to__ _N_ - _length_ + 1 __do__  
&emsp;&emsp;&emsp;__for__ _len1_ = 1 __to__ _length_ - 1 __do__  
&emsp;&emsp;&emsp;&emsp;_len2_ &larr; _length_ - _len1_  
&emsp;&emsp;&emsp;&emsp;__for each__ rule of the form (_X_ &rarr; _Y_ _Z_ [_p_]) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_P_[_X_, _start_, _length_] &larr; Max(_P_[_X_, _start_, _length_], _P_[_Y_, _start_, _len1_] x _P_[_Z_, _start_ + _len1_, _len2_] x _p_)  
&emsp;__return__ _P_  

---
__Figure ??__ The CYK algorithm for parsing. Given a sequence of words, it finds the most probable derivation for the whole sequence and for each subsequence. It returns the whole table, _P_, in which and entry _P_[_X_, _start_, _len_] is the probability of the most probable _X_ of length _len_ starting at position _start_. If there is no _X_ of that size at that location, the probability is 0.

---

## AIMA4e
__function__ CYK-PARSE(_words_, _grammar_) __returns__ a table of parse trees  
&emsp;__inputs__: _words_, a list of words  
&emsp;&emsp;&emsp;&emsp;&emsp;_grammar_, a structure with LEXICALRULES and GRAMMARRULES  
&emsp;_T_ &larr; a table&emsp;&emsp;/\* _T_\[_X_, _i_, _k_\] is most probable _X_ tree spanning _words_<sub>_i_:_k_</sub> \*/  
&emsp;_P_ &larr; a table, initially all 0&emsp;&emsp;/\* _P_\[_X_, _i_, _k_\] is probability of tree _T_\[_X_, _i_, _k_\] \*/  
&emsp;/\* Insert lexical categories for each word. \*/  
&emsp;__for__ _i_ = 1 __to__ LEN(_words_) __do__  
&emsp;&emsp;&emsp;__for each__ (_X_, _p_) __in__ _grammar_.LEXICALRULES(_words<sub>i</sub>_) __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_P_\[_X_, _i_, _i_\] &larr; p  
&emsp;&emsp;&emsp;&emsp;&emsp;_T_\[_X_, _i_, _i_\] &larr; TREE(_X_, _words<sub>i</sub>_)  
&emsp;/\* Construct _X_<sub>_i_:_k_</sub> from _Y_<sub>_i_:_j_</sub> &plus; _Z_<sub>_j_&plus;1:_k_</sub>, shortest spans first. \*/  
&emsp;__for each__ (_i_, _j_, _k_) __in__ SUBSPANS(LEN(_words_)) __do__  
&emsp;&emsp;&emsp;__for each__ (_X_, _Y_, _Z_, _p_) __in__ _grammar_.GRAMMARRULES __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_PYZ_ &larr; _P_\[_Y_, _i_, _j_\] &times; _P_\[_Z_, _j_ &plus; 1, _k_\] &times; _p_  
&emsp;&emsp;&emsp;&emsp;&emsp;__if__ _PYZ_ &gt; _P_\[_X_, _i_, _k_\] __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_P_\[_X_, _i_, _k_\] &larr; _PYZ_  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;_T_\[_X_, _i_, _k_\] &larr; TREE(_X_, _T_\[_Y_, _i_, _j_\], _T_\[_Z_, _j_ &plus; 1, _k_\])  
&emsp;__return__ _T_  

---
__function__ SUBSPANS(N) __yields__ (_i_, _j_, _k_) tuples  
&emsp;__for__ _length_ = 2 __to__ _N_ __do__  
&emsp;&emsp;&emsp;__for__ _i_ = 1 __to__ _N_ &plus; 1 &minus; _length_ __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_k_ &larr; _i_ &plus; _length_ &minus; 1  
&emsp;&emsp;&emsp;&emsp;&emsp;__for__ _j_ = _i_ __to__ _k_ &minus; 1 __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;__yield__ (_i_, _j_, _k_)  

---
__Figure 23.5__ The CYK algorithm for parsing. Given a sequence of words, it finds the most probable parse tree for the sequence and its subsequences. The table _P_\[_X_, _i_, _k_\] gives the probability of the most probable tree of category _X_ spanning _words_<sub>_i_:_k_</sub>. The output table _T_\[_X_, _i_, _k_\] contains the most probable tree of category _X_ spanning positions _i_ to _k_ inclusive. The function SUBSPANS returns all tuples (_i_, _j_, _k_) covering a span of _words_<sub>_i_:_k_</sub>, with _i_ &le; _j_ &lt; _k_, listing the tuples by increasing length of the _i_ : _k_ span, so that when we go to combine two shorter spans into a longer one, the shorter spans are already in the table. LEXICALRULES(_word_) returns a collection of (_X_, _p_) pairs, one for each rule of the form _X_ &rarr; _word_ \[htbp\], and GRAMMARRULES gives (_X_, _Y_, _Z_, _p_) tuples, one for each grammar rule of the form _X_ &rarr; _Y_ _Z_ \[_p_\].
