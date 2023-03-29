## 2023-03-29 [LBN]

Investigated amplitude of the Oct signals. The conclusion was that the attenuation in the notes were wrong, the 'final' numbers are included in the table below. With these, the Oct Gaussian amplitudes look consistent with the 46dB flights, but the 40dB flights are suppressed.




![download (1)](https://user-images.githubusercontent.com/7266917/228662849-d453aed0-6cd6-4e9e-8871-8cd4c5633bbe.png)






After pickling, yamling, and fitting, the final list of 'OK' flights for analysis is in the table below. Ok here means: the validation plots in the tutorial notebook looked good/converged, the Gaussian fits for the co-pol channels vs frequency were in the right range, and a co-pol and cross-pol map at freq index 900 (448 MHz) looked like a co or cross map. 

Drone aligned N, EW grids:
* 200m grid --- 36dB attn --- Flight 533
* 100m grid --- 46dB attn --- Flight 619
* 200m grid --- 40dB attn --- Flight 647

Drone aligned N, NS grids:
* 100m grid --- 43dB attn --- Flight 536
* 100m grid --- 46dB attn --- Flight 618
* 100m grid --- 46dB attn --- Flight 623 *(South pol)
* 200m grid --- 46dB attn --- Flight 625
* 200m grid --- 40dB attn --- Flight 646

Drone aligned E, EW grids:
* 200m grid --- 36dB attn --- Flight 535
* 200m grid --- 40dB attn --- Flight 649

Drone aligned E, NS grids:
* 200m grid --- 36dB attn --- Flight 534
* 100m grid --- 46dB attn --- Flight 620
* 200m grid --- 40dB attn --- Flight 648

An improved version of the figure, now median'ed across frequencies with dishes labelled (by 'index', so I don't know if this is the actual dish labels from Pranav):
![download](https://user-images.githubusercontent.com/7266917/228574479-e6cfa893-bf5d-4be2-8c7f-0c65a2c0ff7b.png)


***


## 2023-03-28 [LBN]
The channels below are re-indexed in the concat class, such that:

Epols = [0,2,4,6,8,10,12,14]
Npols = [1,3,5,7,9,11,13,15]

Plotting centroid X, Y from the co-polarized Gaussian fits, the conclusion is:
- the indexing is working for all flight periods
- input 4: for E pol flights (should be co-pol), ths signal is a little co, a little cross in the maps. For N pol flights, it is always NaN (no maps). We should not use this channel ever. Pranav notes 'for inputs 4/5 referring to my notes from Thursday, October 21, 2021. There were big oscillations and leakages and at some point one of the pols went down completely. it was replaced then.'
- input 5: for N pol flights (should be copol), this signal is usually NaN (maps have no data), but in cross-pol flights it looks co-pol. We should not use this channel ever. Pranav notes 'for inputs 4/5 referring to my notes from Thursday, October 21, 2021. There were big oscillations and leakages and at some point one of the pols went down completely. it was replaced then.'
- input 12: for Epol flights (should be co pol), its a little copol, a little cross pol. In N pol flights (should be cross pol) its usually co-pol. We should not use this channel ever. Pranav notes 'dish 6 ie for inputs 12,13 was a chime-y feed with the skyworks lna on input 12 
- input 13: for N pol flights (should be copol), this signal is always NaN (maps have no data). We should not use this channel ever. Pranav's notes '13 should be the nothing since reserved for clock signal.'
- input 6 : no good amplitude fits for any flights. 
- input 7: amplitudes are all nearly identical for all flights no matter the attenuation. Something screwy here. 


**Recommend using only inputs 0/1; 2/3; 8/9; 10/11; 14/15**

<img width="590" alt="Screen Shot 2023-03-28 at 4 13 44 PM" src="https://user-images.githubusercontent.com/7266917/228359271-ba265b71-35d3-4c0a-8a51-ad27d485c422.png">



