The code installation can be verified by running an analysis which uses the ``general_standard.cfg`` config file found in the examples subdirectory of MULTI-F. In practice, it has been observed that some small and not-so-small differences in calculated stresses and temperatures may occur. Please contact us if you have worrying results that differ significantly from those below. For example, a MULTI-F installation on 2 different platforms yields numerical differences for temperatures in the 12th decimal place and numerical differences in some PN total stress values in the 6th significant figure.

## Verifying low-fidelity code

When calling ``python runModel.py -f general_standard.cfg -l 0``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 32.6905319853395540 
thrust                    |                      | 21478.2240056663285941
pn temp ratio             | LOAD_LAYER_INSIDE    | 0.4310764320878319  
pn failure criteria       | THERMAL_LAYER        | 0.4363653735736391  
pn failure criteria       | LOAD_LAYER_INSIDE    | 0.0775839857178532  
pn failure criteria       | LOAD_LAYER_MIDDLE    | 0.0019233980729317  
pn failure criteria       | LOAD_LAYER_OUTSIDE   | 0.0598190955919730  
pn failure criteria       | STRINGERS            | 0.0261206544413289  
pn failure criteria       | BAFFLE1              | 0.0015032865244089  
pn failure criteria       | BAFFLE2              | 0.0054229145167439  
pn failure criteria       | BAFFLE3              | 0.0039912586522420  
pn failure criteria       | BAFFLE4              | 0.0018006889049530  
pn failure criteria       | BAFFLE5              | 0.0015627043433095  
pn failure criteria       | BAFFLE6              | 0.0009351997776391  
-----------------------------------------------------------------
-----------------------------------------------------------------
```

## Verifying medium-fidelity code

When calling ``python runModel.py -f general_standard.cfg -l 1``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 32.6905319853395540 
thrust                    |                      | 24093.9392975030095840
pn temp ratio             | LOAD_LAYER_INSIDE    | 0.3883700564545672  
pn failure criteria       | THERMAL_LAYER        | 0.1070672143660538  
pn failure criteria       | LOAD_LAYER_INSIDE    | 0.0522508591667304  
pn failure criteria       | LOAD_LAYER_MIDDLE    | 0.1109869952277392  
pn failure criteria       | LOAD_LAYER_OUTSIDE   | 0.0390043494842159  
pn failure criteria       | STRINGERS            | 0.0223828990624028  
pn failure criteria       | BAFFLE1              | 0.0049677182523117  
pn failure criteria       | BAFFLE2              | 0.0076741568950448  
pn failure criteria       | BAFFLE3              | 0.0068413030397683  
pn failure criteria       | BAFFLE4              | 0.0046094371558109  
pn failure criteria       | BAFFLE5              | 0.0041867412003476  
pn failure criteria       | BAFFLE6              | 0.0036224228486903  
-----------------------------------------------------------------
```