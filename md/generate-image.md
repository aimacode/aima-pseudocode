# GENERATE-IMAGE

## AIMA4e
__function__ GENERATE-IMAGE() __returns__ an image with some letters  
&emsp;_letters_ &larr; GENERATE-LETTERS(10)  
&emsp;__return__ RENDER-NOISY-IMAGE(_letters_, 32, 128)  

---
__function__ GENERATE-LETTERS(_&lambda;_) __returns__ a vector of letters  
&emsp;_n_ &sim; _Poisson_(_&lambda;_)  
&emsp;_letters_ &larr; \[ \]  
&emsp;__for__ _i_ = 1 __to__ _n_ __do__  
&emsp;&emsp;&emsp;_letters_\[_i_\] &sim; _UniformChoice_(\{_a_, _b_, _c_, &ctdot;\})  
&emsp;__return__ _letters_  

---
__function__ RENDER-NOISY-IMAGE(_letters_, _width_, _height_) __returns__ a noisy image of the letters  
&emsp;_clean\_image_ &larr; RENDER(_letters_, _width_, _height_, _text\_top_ = 10, _text\_left_ = 10)  
&emsp;_noisy\_image_ &larr; \[ \]  
&emsp;_noise\_variance_ &sim; _UniformReal_(0.1, 1)  
&emsp;__for__ _row_ = 1 __to__ _width_ __do__  
&emsp;&emsp;&emsp;__for__ _col_ = 1 __to__ _height_ __do__  
&emsp;&emsp;&emsp;&emsp;&emsp;_noisy\_image_\[_row_, _col_\] &sim; &#x1D4A9;(_clean\_image_\[_row_, _col_\], _noise\_variance_)  
&emsp;__return__ _noisy\_image_  

---
__Figure 15.11__ Generative program for an open-universe probability model for optical character recognition. The generative program produces degraded images containing sequences of letters by generating each sequence, rendering it into a 2D image, and incorporating additive noise at each pixel.
