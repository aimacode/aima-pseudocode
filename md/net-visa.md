# NET-VISA

## AIMA4e
\#_SeismicEvents_ &sim; _Poisson_(_T_ &lowast; _&lambda;<sub>e</sub>_)  
_Time_(_e_) &sim; _UniformReal_(0, _T_)  
_EarthQuake_(_e_) &sim; _Boolean_(0.999)  
_Location_(_e_) &sim; __if__ _Earthquake_(_e_) __then__ _SpatialPrior_() __else__ _UniformEarth_()  
_Depth_(_e_) &sim; __if__ _Earthquake_(_e_) __then__ _UniformReal_(0, 700) __else__ _Exactly_(0)  
_Magnitude_(_e_) &sim; _Exponential_(_log_(10))  
_Detected_(_e_, _p_, _s_) &sim; _Logistic_(_weights_(_s_, _p_), _Magnitude_(_e_), _Depth_(_e_), _Dist_(_e_, _s_))  
\#_Detections_(_site_ = _s_) &sim; _Poisson_(_T_ &lowast; _&lambda;<sub>f</sub>_(_s_))  
\#_Detections_(_event_ = _e_, _phase_ = _p_, _station_ = _s_) = __if__ _Detected_(_e_, _p_, _s_) __then__ 1 __else__ 0  
_OnsetTime_(_a_, _s_) __if__ (_event_(_a_) = _null_) __then__ &sim; _UniformReal_(0, _T_)  
&emsp;__else__ = _Time_(_event_(_a_)) &plus; _GeoTT_(_Dist_(_event_(_a_), _s_), _Depth_(_event_(_a_)), _phase_(_a_))  
&emsp;&emsp;&emsp;&emsp;&emsp;&plus; _Laplace_(_&mu;<sub>t</sub>_(_s_), _&sigma;<sub>t</sub>_(_s_))  
_Amplitude_(_a_, _s_) __if__ (_event_(_a_) = _null_) __then__ &sim; _NoiseAmpModel_(_s_)  
&emsp;__else__ = _AmpModel_(_Magnitude_(_event_(_a_)), _Dist_(_event_(_a_), _s_), _Depth_(_event_(_a_)), _phase_(_a_))  
_Azimuth_(_a_, _s_) __if__ (_event_(_a_) = _null_) __then__ &sim; _UniformReal_(0, 360)  
&emsp;__else__ = _GeoAzimuth_(_Location_(_event_(_a_)), _Depth_(_event_(_a_)), _phase_(_a_), _Site_(_s_))  
&emsp;&emsp;&emsp;&emsp;&emsp;&plus; _Laplace_(0, _&sigma;<sub>a</sub>_(_s_))  
_Slowness_(_a_, _s_) __if__ (_event_(_a_) = _null_) __then__ &sim; _UniformReal_(0, 20)  
&emsp;__else__ = _GeoSlowness_(_Location_(_event_(_a_)), _Depth_(_event_(_a_)), _phase_(_a_), _Site_(_s_))  
&emsp;&emsp;&emsp;&emsp;&emsp;&plus; _Laplace_(0, _&sigma;<sub>s</sub>_(_s_))  
_ObservedPhase_(_a_, _s_) &sim; _CategoricalPhaseModel_(_phase_(_a_))  

---
__Figure 15.6__ A simplified version of the NET-VISA model (see text).
