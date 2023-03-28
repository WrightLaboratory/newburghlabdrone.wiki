## 2023-03-28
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
Recommend using only inputs 0/1; 2/3; 8/9; 10/11; 14/15

## 2023-02-03

Channel mapping for drone (at least in flights 533-535 in Aug 2021):

Epols = [0,3,4,7,9,10,12,14] corresponding to dish [0,1,2,3,4,5,6,7]

Npols = [1,2,5,6,8,11,13,15] corresponding to dish [0,1,2,3,4,5,6,7]

(channel indexes 7, 12, 13 bad)


