The code installation can be verified by running an analysis which uses the ``general_standard.cfg`` config file found in the examples subdirectory of MULTI-F. In practice, it has been observed that some small and not-so-small differences in calculated stresses and temperatures may occur. Please contact us if you have worrying results that differ significantly from those below. For example, a MULTI-F installation on 2 different platforms yields numerical differences for temperatures in the 12th decimal place and numerical differences in some PN total stress values in the 6th significant figure.

## Verifying low-fidelity code

When calling ``python runModel.py -f general_standard.cfg -l 0``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 31.7141661400078441 
thrust                    |                      | 16859.5106392316156416
pn temp ratio             | LOAD_LAYER_INSIDE    | 0.4952104534143177  
pn failure criteria       | THERMAL_LAYER        | 0.4264586236248747  
pn failure criteria       | LOAD_LAYER_INSIDE    | 0.0780071023394266  
pn failure criteria       | LOAD_LAYER_MIDDLE    | 0.0021311634030318  
pn failure criteria       | LOAD_LAYER_OUTSIDE   | 0.0818481968429789  
pn failure criteria       | STRINGERS            | 0.0208345876120597  
pn failure criteria       | BAFFLE1              | 0.0031538107248940  
pn failure criteria       | BAFFLE2              | 0.0049792756577705  
pn failure criteria       | BAFFLE3              | 0.0051747189973916  
pn failure criteria       | BAFFLE4              | 0.0034316540238273  
pn failure criteria       | BAFFLE5              | 0.0030205086025493  
pn failure criteria       | BAFFLE6              | 0.0026600879182073  
-----------------------------------------------------------------
```

## Verifying medium-fidelity code

When calling ``python runModel.py -f general_standard.cfg -l 1``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 31.7141661400078441 
thrust                    |                      | 21144.3272424070637499
pn temp ratio             | LOAD_LAYER_INSIDE    | 0.4593764310668330  
pn failure criteria       | THERMAL_LAYER        | 0.4187552617751427  
pn failure criteria       | LOAD_LAYER_INSIDE    | 0.0795359528668934  
pn failure criteria       | LOAD_LAYER_MIDDLE    | 0.0017191643101694  
pn failure criteria       | LOAD_LAYER_OUTSIDE   | 0.0725610182457924  
pn failure criteria       | STRINGERS            | 0.0339420336122747  
pn failure criteria       | BAFFLE1              | 0.0029735121215195  
pn failure criteria       | BAFFLE2              | 0.0050338518143656  
pn failure criteria       | BAFFLE3              | 0.0047251113478976  
pn failure criteria       | BAFFLE4              | 0.0017531464437780  
pn failure criteria       | BAFFLE5              | 0.0019734398611393  
pn failure criteria       | BAFFLE6              | 0.0014759049087168  
-----------------------------------------------------------------
```