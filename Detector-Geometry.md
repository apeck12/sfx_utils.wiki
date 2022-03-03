Where to find the latest geometry, and how to optimize it.

#### Optimizing detector distance from silver behenate data

The `GeomOpt` class estimates the detector distance based on the fact that rings in a silver behenate powder should be equidistant. The following snippet of code:
```
from sfx_utils.diagnostics.geom_opt import GeomOpt

geom_opt = GeomOpt(exp='mfxp19619', run=19, det_type='epix10k2M')
geom_opt.opt_distance(plot=True)
```
yields the following information:
```
Detector distance inferred from powder rings: 83.77 mm
```
![download-6](https://user-images.githubusercontent.com/6363287/156485754-0841346c-1786-4fd6-8fdd-220e1137f1e8.png)

