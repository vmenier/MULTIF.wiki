

## Options

### Definition of fidelity levels

A hierarchy of fidelity levels can be defined using the configuration using the following option:

```
FIDELITY_LEVELS_TAGS= (model1,model2,model3)
```

where ``model1``, ``model2`` etc. can be any keywords chosen by the user, and are identifiers for the fidelity levels ordered from the lowest to the highest.

Then, one must define each one of these fidelity levels using the following keyword:

```
DEF_{TAG} = {Parameters}
```

* NONIDEALNOZZLE
  ** Value of the tolerance
* EULER or RANS
  ** Dimension : 2D or 3D
  ** Mesh size : COARSE, MEDIUM, or FINE




