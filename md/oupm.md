# OUPM

## AIMA4e
__type__ Researcher, Paper, Citation  
__random__ String Name(Researcher)  
__random__ String Title(Paper)  
__random__ Paper PubCited(Citation)  
__random__ String Text(Citation)  
__random__ Boolean Professor(Researcher)  
__origin__ Researcher Author(Paper)  

\#_Researcher_ &sim; _OM_(3, 1)  
_Name_(_r_) &sim; _NamePrior_()  
_Professor_(_r_) &sim; _Boolean_(0.2)  
\#_Paper_(_Author_ = _r_) &sim; __if__ _Professor_(_r_) __then__ _OM_(1.5, 0.5) __else__ _OM_(1, 0.5)  
_Title_(_p_) &sim; _PaperTitlePrior_()  
_CitedPaper_(_c_) &sim; _UniformChoice_(\{_Paper_ _p_\})  
_Text_(_c_) &sim; _HMMGrammar_(_Name_(_Author_(_CitedPaper_(_c_))), _Title_(_CitedPaper_(_c_)))  

---
__Figure 15.5__ An OUPM for citation information extraction. For simplicity the model assumes one author per paper and omits details of the grammar and error models.
