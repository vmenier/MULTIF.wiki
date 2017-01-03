The code installation can be verified by running an analysis which uses a the ``general.cfg`` config file found in the examples subdirectory of MULTI-F.

## Verifying low-fidelity code

When calling ``python runModel.py -f general.cfg -l 0``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 159.3994106907966000
thrust                    |                      | 21599.3157149523685803
max total stress          | THERMAL_LAYER        | 23058696.0000000000000000
max total stress          | AIR_GAP              | -1.0000000000000000 
max total stress          | LOAD_LAYER_INSIDE    | 33710829.0000000000000000
max total stress          | LOAD_LAYER_MIDDLE    | 8843450.6999999992549419
max total stress          | LOAD_LAYER_OUTSIDE   | 28593480.0000000000000000
max total stress          | STRINGERS            | 17957913.0000000000000000
max total stress          | BAFFLE1              | 7159314.5000000000000000
max total stress          | BAFFLE2              | 7787314.4000000003725290
max total stress          | BAFFLE3              | 8520868.8000000007450581
max total stress          | BAFFLE4              | 6170135.2000000001862645
max total stress          | BAFFLE5              | 6215142.0000000000000000
max total stress          | BAFFLE6              | 5603381.2000000001862645
ks total stress           | THERMAL_LAYER        | 23321661.8608761876821518
ks total stress           | AIR_GAP              | -1.0000000000000000 
ks total stress           | LOAD_LAYER_INSIDE    | 34166220.9620051980018616
ks total stress           | LOAD_LAYER_MIDDLE    | inf                 
ks total stress           | LOAD_LAYER_OUTSIDE   | 30142798.8880262970924377
ks total stress           | STRINGERS            | 18124141.6529013216495514
ks total stress           | BAFFLE1              | 7159314.7018153760582209
ks total stress           | BAFFLE2              | 7787319.9006798155605793
ks total stress           | BAFFLE3              | 8581076.2402709852904081
ks total stress           | BAFFLE4              | 6216374.4467423958703876
ks total stress           | BAFFLE5              | 6243744.9724182365462184
ks total stress           | BAFFLE6              | 5603384.5187027240172029
pn total stress           | THERMAL_LAYER        | 14747322.5716532953083515
pn total stress           | AIR_GAP              | -1.0000000000000000 
pn total stress           | LOAD_LAYER_INSIDE    | 22648227.4535784274339676
pn total stress           | LOAD_LAYER_MIDDLE    | 4654213.2213632799685001
pn total stress           | LOAD_LAYER_OUTSIDE   | 22391299.7066276855766773
pn total stress           | STRINGERS            | 11851019.6796628311276436
pn total stress           | BAFFLE1              | 4540296.8382000373676419
pn total stress           | BAFFLE2              | 5383507.9003756763413548
pn total stress           | BAFFLE3              | 5809956.9257356245070696
pn total stress           | BAFFLE4              | 4344219.9605469880625606
pn total stress           | BAFFLE5              | 4393302.0166770955547690
pn total stress           | BAFFLE6              | 3695482.3364972909912467
max temperature           | THERMAL_LAYER        | 944.7437798272266036
max temperature           | AIR_GAP              | -1.0000000000000000 
max temperature           | LOAD_LAYER_INSIDE    | 420.0684840994733804
max temperature           | LOAD_LAYER_MIDDLE    | 411.3637825782470827
max temperature           | LOAD_LAYER_OUTSIDE   | 402.7765276716506833
ks temperature            | THERMAL_LAYER        | 1073.6764156857964281
ks temperature            | AIR_GAP              | -1.0000000000000000 
ks temperature            | LOAD_LAYER_INSIDE    | 474.1342090540792924
ks temperature            | LOAD_LAYER_MIDDLE    | 463.6975712421912021
ks temperature            | LOAD_LAYER_OUTSIDE   | 453.5754418003505180
pn temperature            | THERMAL_LAYER        | 943.3367264297610291
pn temperature            | AIR_GAP              | -1.0000000000000000 
pn temperature            | LOAD_LAYER_INSIDE    | 404.0758234034292968
pn temperature            | LOAD_LAYER_MIDDLE    | 394.9970738593551687
pn temperature            | LOAD_LAYER_OUTSIDE   | 386.1936343817691863
max temperature           | LOAD_LAYER_INSIDE    | 420.0684840994733804
-----------------------------------------------------------------
```

## Verifying medium-fidelity code

When calling ``python runModel.py -f general.cfg -l 1``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 159.3994106907966000
thrust                    |                      | 24079.9235562163630675
max total stress          | THERMAL_LAYER        | 21606437.0000000000000000
max total stress          | AIR_GAP              | -1.0000000000000000 
max total stress          | LOAD_LAYER_INSIDE    | 24008239.0000000000000000
max total stress          | LOAD_LAYER_MIDDLE    | 7155551.4000000003725290
max total stress          | LOAD_LAYER_OUTSIDE   | 21380842.0000000000000000
max total stress          | STRINGERS            | 15256657.0000000000000000
max total stress          | BAFFLE1              | 6177328.2999999998137355
max total stress          | BAFFLE2              | 6588281.7999999998137355
max total stress          | BAFFLE3              | 6236163.7000000001862645
max total stress          | BAFFLE4              | 3108590.7000000001862645
max total stress          | BAFFLE5              | 3293221.6000000000931323
max total stress          | BAFFLE6              | 2870889.8999999999068677
ks total stress           | THERMAL_LAYER        | 21870927.1589377336204052
ks total stress           | AIR_GAP              | -1.0000000000000000 
ks total stress           | LOAD_LAYER_INSIDE    | 24300238.3244021348655224
ks total stress           | LOAD_LAYER_MIDDLE    | inf                 
ks total stress           | LOAD_LAYER_OUTSIDE   | 22378104.8432948291301727
ks total stress           | STRINGERS            | 15366663.0691398270428181
ks total stress           | BAFFLE1              | 6177328.6788975540548563
ks total stress           | BAFFLE2              | 6588284.2913628630340099
ks total stress           | BAFFLE3              | 6276017.2936581019312143
ks total stress           | BAFFLE4              | 3129956.7783658145926893
ks total stress           | BAFFLE5              | 3308947.9343425636179745
ks total stress           | BAFFLE6              | 2870902.8094179169274867
pn total stress           | THERMAL_LAYER        | 13809865.4590033665299416
pn total stress           | AIR_GAP              | -1.0000000000000000 
pn total stress           | LOAD_LAYER_INSIDE    | 15899422.7865497898310423
pn total stress           | LOAD_LAYER_MIDDLE    | 3700859.5557449827902019
pn total stress           | LOAD_LAYER_OUTSIDE   | 16204040.9630022048950195
pn total stress           | STRINGERS            | 9869072.9211593233048916
pn total stress           | BAFFLE1              | 3926619.9051410094834864
pn total stress           | BAFFLE2              | 4405755.7517406176775694
pn total stress           | BAFFLE3              | 4220175.6126795839518309
pn total stress           | BAFFLE4              | 2163643.2965965690091252
pn total stress           | BAFFLE5              | 2355007.7458986067213118
pn total stress           | BAFFLE6              | 1925974.3990070640575141
max temperature           | THERMAL_LAYER        | 944.0537030521630868
max temperature           | AIR_GAP              | -1.0000000000000000 
max temperature           | LOAD_LAYER_INSIDE    | 381.0585757033406935
max temperature           | LOAD_LAYER_MIDDLE    | 372.8149643035786198
max temperature           | LOAD_LAYER_OUTSIDE   | 364.8304357235996918
ks temperature            | THERMAL_LAYER        | 972.1471175920776204
ks temperature            | AIR_GAP              | -1.0000000000000000 
ks temperature            | LOAD_LAYER_INSIDE    | 424.2855066868833092
ks temperature            | LOAD_LAYER_MIDDLE    | 414.9117437736759939
ks temperature            | LOAD_LAYER_OUTSIDE   | 405.9242498321551693
pn temperature            | THERMAL_LAYER        | 834.9841276361593145
pn temperature            | AIR_GAP              | -1.0000000000000000 
pn temperature            | LOAD_LAYER_INSIDE    | 349.0613401386543160
pn temperature            | LOAD_LAYER_MIDDLE    | 341.2609735866105325
pn temperature            | LOAD_LAYER_OUTSIDE   | 333.7065394195976182
max temperature           | LOAD_LAYER_INSIDE    | 381.0585757033406935
-----------------------------------------------------------------
```