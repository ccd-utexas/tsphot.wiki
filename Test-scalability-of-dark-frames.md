# Summary

The IPython Notebook for this test and all source files and output is located at:
```
lonestar@tacc.utexas.edu:
/corral-repl/utexas/White_Dwarf_Archive/ProEM_1024B/instrument_testing/20141019_test_scaled_darks
```

Scaling the dark frames overestimates the dark current by ~45% (e.g. dark current is actually 50 ADU whereas scaling calculates a dark current of 73 ADU), except for the top ~30 rows (binned 4x4, top ~120 rows unbinned), where the dark current overestimate decreases incrementally until row 0, where the dark current is underestimated by ~10% (e.g. dark current is actually 50 ADU, but scaling calculates a dark current of 45 ADU).

Impact on data:
- For stars not in the top 30 binned rows: Structure of the dark frame is removed. Our usual methods of background subtraction remove offset from overestimating the dark current.
- For stars in the top 30 binned rows: Structure of the dark frame is removed, but there is now a gradient.
  - For time-series differential photometry
    - With autoguiding: autoguiding removes the systematic effect.
    - Without autoguiding: Using annuli around each star to subtract the background removes the effect. Subtracting the background using the image median does not remove the effect, but the effect will be on order of our use of dome flats, which have different structure than sky flats.
  - For non time-series photometry (e.g. when we spin the filter wheel by hand):
    - Ditto from "for time-series photometry, without autoguiding".

# Analysis

cd to tsphot parent directory since tsphot hasn't been made into a package

TODO:
- for tsphot follow https://packaging.python.org/en/latest/index.html then adapt to https://github.com/astropy/package-template

```python
In [1]:
cd "/Users/harrold/Documents/GitHub/ccd-utexas/tsphot"

In [2]:
# Standard libraries.
from __future__ import absolute_import, division, print_function
import os
# Installed packages.
import astroML.stats as astroML_stats
import astroML.plotting as astroML_plot
import astropy
import ccdproc
import numpy as np
import matplotlib.pyplot as plt
# Local modules.
import utils # from tsphot
# IPython notebook magic
%matplotlib inline

In [3]:
# TODO: use hdf5 instead of dict. using a dict keeps all data in RAM.
# TODO: define data structure programatically (for loop) instead of hard-coded.
fpath_parent = "/Users/harrold/Downloads/test_scaled_darks"
data_dict = {}
data_dict['set_1'] = {}
data_dict['set_1']['bias'] = {}
data_dict['set_1']['bias']['fpath'] = os.path.join(fpath_parent, "20141002/bias.spe")
data_dict['set_1']['bias']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_1']['bias']['fpath']))
data_dict['set_1']['dark_short'] = {}
data_dict['set_1']['dark_short']['fpath'] = os.path.join(fpath_parent, "20141002/dark_3s.spe")
data_dict['set_1']['dark_short']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_1']['dark_short']['fpath']))
data_dict['set_1']['dark_long'] = {}
data_dict['set_1']['dark_long']['fpath'] = os.path.join(fpath_parent, "20141002/dark_30s.spe")
data_dict['set_1']['dark_long']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_1']['dark_long']['fpath']))
data_dict['set_2'] = {}
data_dict['set_2']['bias'] = {}
data_dict['set_2']['bias']['fpath'] = os.path.join(fpath_parent, "20141003/bias.spe")
data_dict['set_2']['bias']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_2']['bias']['fpath']))
data_dict['set_2']['dark_short'] = {}
data_dict['set_2']['dark_short']['fpath'] = os.path.join(fpath_parent, "20141003/dark_3s.spe")
data_dict['set_2']['dark_short']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_2']['dark_short']['fpath']))
data_dict['set_2']['dark_long'] = {}
data_dict['set_2']['dark_long']['fpath'] = os.path.join(fpath_parent, "20141003/dark_30s.spe")
data_dict['set_2']['dark_long']['master'] = utils.create_master_calib(utils.spe_to_dict(data_dict['set_2']['dark_long']['fpath']))
data_dict

Out [3]:
{'set_1': {'bias': {'fpath': '/Users/harrold/Downloads/test_scaled_darks/20141002/bias.spe',
   'master': CCDData([[ 582.,  586.,  583., ...,  593.,  597.,  593.],
            [ 583.,  585.,  586., ...,  593.,  591.,  593.],
            [ 583.,  585.,  583., ...,  590.,  591.,  597.],
            ..., 
            [ 611.,  607.,  611., ...,  620.,  620.,  620.],
            [ 614.,  609.,  613., ...,  624.,  620.,  624.],
            [ 611.,  612.,  614., ...,  620.,  623.,  620.]])},
  'dark_long': {'fpath': '/Users/harrold/Downloads/test_scaled_darks/20141002/dark_30s.spe',
...

In [4]:
# Check programmed exptimes:
def print_exptimes(dobj, indent=0):
    for key in sorted(dobj):
        if isinstance(dobj[key], dict):
            print(' '*indent, "{key}:".format(key=key))
            print_exptimes(dobj=dobj[key], indent=indent+2)
        elif key == 'fpath':
            print(' '*indent, "{key}: {val}".format(key=key, val=dobj[key]))
        elif key == 'master':
            print(' '*indent, "{key}: exptime = {exp}".format(key=key, exp=utils.get_exptime_prog(dobj[key].meta['footer_xml'])))
    return None
print_exptimes(data_dict)

Out [4]:

 set_1:
   bias:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141002/bias.spe
     master: exptime = 0.0
   dark_long:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141002/dark_30s.spe
     master: exptime = 29.998
   dark_short:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141002/dark_3s.spe
     master: exptime = 2.998
 set_2:
   bias:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141003/bias.spe
     master: exptime = 0.0
   dark_long:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141003/dark_30s.spe
     master: exptime = 29.998
   dark_short:
     fpath: /Users/harrold/Downloads/test_scaled_darks/20141003/dark_3s.spe
     master: exptime = 2.998

In [5]:
```