The code installation can be verified by running an analysis which uses the ``general.cfg`` config file found in the examples subdirectory of MULTI-F. In practice, it has been observed that some small and not-so-small differences in calculated stresses and temperatures may occur. Please contact us if you have worrying results that differ significantly from those below. For example, a MULTI-F installation on 2 different platforms yields numerical differences for temperatures in the 12th decimal place and numerical differences in some PN total stress values in the 6th significant figure.

## Verifying low-fidelity code

When calling ``python runModel.py -f general.cfg -l 0``, the following output should be obtained:

```
-----------------------------------------------------------------
Item                      | Component            | Value               
-----------------------------------------------------------------
mass                      |                      | 159.3994106907966000
thrust                    |                      | 21598.6124717058919487
max total stress          | THERMAL_LAYER        | 23058786.0000000000000000
max total stress          | AIR_GAP              | -1.0000000000000000 
max total stress          | LOAD_LAYER_INSIDE    | 33591887.0000000000000000
max total stress          | LOAD_LAYER_MIDDLE    | 8848390.4000000003725290
max total stress          | LOAD_LAYER_OUTSIDE   | 28570449.0000000000000000
max total stress          | STRINGERS            | 17941167.0000000000000000
max total stress          | BAFFLE1              | 7153658.7000000001862645
max total stress          | BAFFLE2              | 7775627.7999999998137355
max total stress          | BAFFLE3              | 8517456.8000000007450581
max total stress          | BAFFLE4              | 6167415.5000000000000000
max total stress          | BAFFLE5              | 6215041.5000000000000000
max total stress          | BAFFLE6              | 5603724.2000000001862645
ks total stress           | THERMAL_LAYER        | 23321736.7752074673771858
ks total stress           | AIR_GAP              | -1.0000000000000000 
ks total stress           | LOAD_LAYER_INSIDE    | 34046813.0410523712635040
ks total stress           | LOAD_LAYER_MIDDLE    | inf                 
ks total stress           | LOAD_LAYER_OUTSIDE   | 30118010.4692072011530399
ks total stress           | STRINGERS            | 18107300.5842150710523129
ks total stress           | BAFFLE1              | 7153658.9035818791016936
ks total stress           | BAFFLE2              | 7775633.2241816632449627
ks total stress           | BAFFLE3              | 8577510.8631302472203970
ks total stress           | BAFFLE4              | 6213662.9966567093506455
ks total stress           | BAFFLE5              | 6243529.1362749310210347
ks total stress           | BAFFLE6              | 5603727.4675157237797976
pn total stress           | THERMAL_LAYER        | 14747343.4058819059282541
pn total stress           | AIR_GAP              | -1.0000000000000000 
pn total stress           | LOAD_LAYER_INSIDE    | 22580381.8820417113602161
pn total stress           | LOAD_LAYER_MIDDLE    | 4654438.5777609879150987
pn total stress           | LOAD_LAYER_OUTSIDE   | 22371466.7254532352089882
pn total stress           | STRINGERS            | 11842392.0648059286177158
pn total stress           | BAFFLE1              | 4536781.8522003004327416
pn total stress           | BAFFLE2              | 5374798.0611114148050547
pn total stress           | BAFFLE3              | 5807657.2479330794885755
pn total stress           | BAFFLE4              | 4342689.5631873980164528
pn total stress           | BAFFLE5              | 4392724.6258687674999237
pn total stress           | BAFFLE6              | 3695228.2594601646997035
max temperature           | THERMAL_LAYER        | 944.7416063613779897
max temperature           | AIR_GAP              | -1.0000000000000000 
max temperature           | LOAD_LAYER_INSIDE    | 419.7261188956322258
max temperature           | LOAD_LAYER_MIDDLE    | 410.9951648191707250
max temperature           | LOAD_LAYER_OUTSIDE   | 402.4296954838118836
ks temperature            | THERMAL_LAYER        | 1073.6742702299745815
ks temperature            | AIR_GAP              | -1.0000000000000000 
ks temperature            | LOAD_LAYER_INSIDE    | 473.8928677403011420
ks temperature            | LOAD_LAYER_MIDDLE    | 463.4770405812163858
ks temperature            | LOAD_LAYER_OUTSIDE   | 453.3610619913084747
pn temperature            | THERMAL_LAYER        | 943.3348879453977816
pn temperature            | AIR_GAP              | -1.0000000000000000 
pn temperature            | LOAD_LAYER_INSIDE    | 403.9266228790241371
pn temperature            | LOAD_LAYER_MIDDLE    | 394.8645251731553003
pn temperature            | LOAD_LAYER_OUTSIDE   | 386.0657366541020679
max temperature           | LOAD_LAYER_INSIDE    | 419.7261188956322258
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
ks total stress           | LOAD_LAYER_INSIDE    | 24300237.4999581836163998
ks total stress           | LOAD_LAYER_MIDDLE    | inf                 
ks total stress           | LOAD_LAYER_OUTSIDE   | 22378107.5234281942248344
ks total stress           | STRINGERS            | 15366663.0691398270428181
ks total stress           | BAFFLE1              | 6177328.6788975540548563
ks total stress           | BAFFLE2              | 6588284.2913628630340099
ks total stress           | BAFFLE3              | 6276017.2936581019312143
ks total stress           | BAFFLE4              | 3129956.7783658145926893
ks total stress           | BAFFLE5              | 3308947.9343425636179745
ks total stress           | BAFFLE6              | 2870902.8094179169274867
pn total stress           | THERMAL_LAYER        | 13809865.4590033665299416
pn total stress           | AIR_GAP              | -1.0000000000000000 
pn total stress           | LOAD_LAYER_INSIDE    | 15899402.8307418879121542
pn total stress           | LOAD_LAYER_MIDDLE    | 3700859.5557449827902019
pn total stress           | LOAD_LAYER_OUTSIDE   | 16204054.4484332390129566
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