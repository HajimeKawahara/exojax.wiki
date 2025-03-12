
|  Abbreviation  |   |what it means|
| ---- | ---- | ---- |
|CIA|Collision Induced Absorption||
|DIT| Discrete Integral Transform | The method proposed by [van den Bekerom and Pannier (2020)](https://www.sciencedirect.com/science/article/abs/pii/S0022407320310049)  |
|MODIT|MOdified DIT|modified version of DIT for exojax (log and no Doppler grid)|
|Opart|Opa+Art| Layer-by-layer update of opacity and atmospheric radiative transfer|
|PreMODIT|Precomputation of line density + MODIT|as is|
|DGM|DIT Grid Matrix|Grids of INC/LSD, used in DIT/MODIT|
|ESLIN| Evenly Spaced in LINear space|wavenumber grid in linear space|
|ESLOG| Evenly Spaced in LOG space|wavenumber grid in log space|
|(Direct) LPF|(Direct) Line Profile Function|Analytic computation of the Voigt profile using [Algorithm 916](https://arxiv.org/abs/1106.0151) and an asymptotic representation. See [Paper I](https://arxiv.org/abs/2105.14782). |
|LBD|Line Basis Density|See [Paper II](https://arxiv.org/abs/2410.06900)|
|LSD|Lineshape Density|see [van den Bekerom and Pannier (2020)](https://www.sciencedirect.com/science/article/abs/pii/S0022407320310049)|
|INC|Integrate Neighbouring Contribution|INC for 3D is the lineshape distribution (LSD) matrix in [van den Bekerom and Pannier (2020)](https://www.sciencedirect.com/science/article/abs/pii/S0022407320310049). MODIT uses a 2D version of INC (wavenumber x normalized gammaL).|


|  Terms |what it means|related algorithm|
| ---- | ---- | ---- |
|contdb|continuous opacity database||
|numatrix| wavenumber matrix |Direct LPF|
|normalized sigmaD|sigmaD normalized by (line center/R)|MODIT|
|normalized gammaL|gammaL normalized by (line center/R)|MODIT|