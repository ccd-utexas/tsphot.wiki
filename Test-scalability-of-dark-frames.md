# Source code

The code version that was used for this demo (2014-10-19, pipeline branch):
https://github.com/ccd-utexas/tsphot/tree/a954598ec8c86ead75bb69a2a9e68b9c7093c7b6

The IPython Notebook for this test and all source files and output is located at:
```
lonestar@tacc.utexas.edu:
/corral-repl/utexas/White_Dwarf_Archive/ProEM_1024B/instrument_testing/20141019_test_scaled_darks
```

# Summary

TODO: The gradient (below, a read noise offset?) can be completely removed by subtracting the row median from every row. This gradient in the data can be completely removed by subtracting the median of each row from every pixel in that row. This works as long as more than 50% of the pixel in each row are due to sky.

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
# Subtract bias from all master darks.
# Check that subtraction was done correctly: unbiased = master - bias ==> master = unbiased + bias
for set_i in sorted(data_dict.keys()):
    master_bias = data_dict[set_i]['bias']['master']
    for dark_type in ['dark_short', 'dark_long']:
        data_dict[set_i][dark_type]['master_unbiased'] = ccdproc.subtract_bias(ccd=data_dict[set_i][dark_type]['master'],
                                                                               master=master_bias)
        all_correct = np.all(data_dict[set_i][dark_type]['master'].data == \
                             data_dict[set_i][dark_type]['master_unbiased'].data + master_bias.data)
        if not all_correct:
            raise AssertionError(("Program error. master != master_unbiased + bias\n" + 
                                  "set_i = {si}\n" +
                                  "dark_type = {dt}").format(si=set_i, dt=dark_type))
        else:
            print(("Confirmed: master == master_unbiased + bias\n" + 
                   "set_i = {si}\n" +
                   "dark_type = {dt}").format(si=set_i, dt=dark_type))

Out [5]:
INFO: The uncertainty classes used do not support the propagation of correlated errors, so uncertainties will be propagated assuming they are uncorrelated [astropy.nddata.nddata]
Confirmed: master == master_unbiased + bias
set_i = set_1
dark_type = dark_short
Confirmed: master == master_unbiased + bias
set_i = set_1
dark_type = dark_long
Confirmed: master == master_unbiased + bias
set_i = set_2
dark_type = dark_short
set_i = set_2
dark_type = dark_long

In [6]:
# Scale long darks to that of short exptime.
# Check that scaling was done correctly: scale dark_short to own exposure time == dark_short
for set_i in sorted(data_dict.keys()):
    for dark_type in ['dark_short', 'dark_long']:
        image_shape = data_dict[set_i][dark_type]['master_unbiased'].data.shape
        zeros = ccdproc.CCDData(data=np.zeros(image_shape), unit=astropy.units.adu)
        master_unbiased_scaled = \
            -1.0 * ccdproc.subtract_dark(ccd=zeros,
                                         master=data_dict[set_i][dark_type]['master_unbiased'],
                                         dark_exposure=utils.get_exptime_prog(data_dict[set_i][dark_type]['master_unbiased'].meta['footer_xml']) * astropy.units.second,
                                         data_exposure=utils.get_exptime_prog(data_dict[set_i]['dark_short']['master_unbiased'].meta['footer_xml']) * astropy.units.second,
                                         scale=True).data
        data_dict[set_i][dark_type]['master_unbiased_scaled'] = ccdproc.CCDData(data=master_unbiased_scaled,
                                                                                unit=astropy.units.adu)
    all_correct = np.all(data_dict[set_i]['dark_short']['master_unbiased'].data == data_dict[set_i]['dark_short']['master_unbiased_scaled'].data)
    if not all_correct:
        raise AssertionError(("Program error. dark_short scaled to own exposure time != dark_short\n" + 
                              "set_i = {si}").format(si=set_i))
    else:
        print(("Confirmed: dark_short scaled to own exposure time == dark_short\n" + 
                "set_i = {si}").format(si=set_i))

Out[6]:
Confirmed: dark_short scaled to own exposure time == dark_short
set_i = set_1
Confirmed: dark_short scaled to own exposure time == dark_short
set_i = set_2

In [7]:
# Check rate of growth of dark current and compare to scaled dark current.
def describe_data(data_arr, data_str):
    print("{ds}: (median, sigmaG) = {tup}".format(ds=data_str,
                                                  tup=(np.median(data_arr), astroML_stats.sigmaG(data_arr))))
    plt.imshow(data_arr, interpolation='none')
    plt.colorbar()
    title = data_str
    plt.suptitle(title)
    plt.savefig(os.path.join(fpath_parent, title+'.pdf'), bbox_inches='tight')
    plt.show()
    astroML_plot.hist(np.ravel(data_arr), bins='scott', histtype='step')
    title = 'histogram_'+title
    plt.suptitle(title)
    plt.xlabel('ADU')
    plt.ylabel('number of pixels')
    plt.savefig(os.path.join(fpath_parent, title+'.pdf'), bbox_inches='tight')
    plt.show()
    return None


for set_i in sorted(data_dict.keys()):
    dark_short_unbiased = data_dict[set_i]['dark_short']['master_unbiased'].data
    dark_long_unbiased = data_dict[set_i]['dark_long']['master_unbiased'].data
    dark_long_unbiased_scaled = data_dict[set_i]['dark_long']['master_unbiased_scaled'].data
    difference = dark_long_unbiased_scaled - dark_short_unbiased
    print("set_i = {si}".format(si=set_i))
    print(("Scaling factor from data:\n" +
           "median(dark_short_unbiased / dark_long_unbiased) = {med}").format(med=np.median(dark_short_unbiased / \
                                                                                            dark_long_unbiased)))
    print(("Scaling factor from exptimes:\n" +
           "median(dark_long_unbiased_scaled / dark_long_unbiased) = {med}").format(med=np.median(dark_long_unbiased_scaled / \
                                                                                                  dark_long_unbiased)))
    describe_data(data_arr=dark_short_unbiased, data_str=set_i+'_dark_short_unbiased')
    describe_data(data_arr=dark_long_unbiased_scaled, data_str=set_i+'_dark_long_unbiased_scaled')
    describe_data(data_arr=difference, data_str=set_i+'_difference_long_unbiased_scaled')

Out [7]:
set_i = set_1
Scaling factor from data:
median(dark_short_unbiased / dark_long_unbiased) = 0.0685021748155
Scaling factor from exptimes:
median(dark_long_unbiased_scaled / dark_long_unbiased) = 0.0999399959997
set_1_dark_short_unbiased: (median, sigmaG) = (50.0, 5.9304088740224081)
```
![set_1_dark_short_unbiased.png](Test-scalability-of-dark-frames_images/set_1_dark_short_unbiased.png)
![histogram_set_1_dark_short_unbiased.png](Test-scalability-of-dark-frames_images/histogram_set_1_dark_short_unbiased.png)
```python
set_1_dark_long_unbiased_scaled: (median, sigmaG) = (72.956197079805307, 4.5192234234926927)
```
![set_1_dark_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/set_1_dark_long_unbiased_scaled.png)
![histogram_set_1_dark_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/histogram_set_1_dark_long_unbiased_scaled.png)
```python
set_1_difference_long_unbiased_scaled: (median, sigmaG) = (22.757517167811173, 3.7060607359444324)
```
![set_1_difference_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/set_1_difference_long_unbiased_scaled.png)
![histogram_set_1_difference_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/histogram_set_1_difference_long_unbiased_scaled.png)
```python
set_i = set_2
Scaling factor from data:
median(dark_short_unbiased / dark_long_unbiased) = 0.065085054543
Scaling factor from exptimes:
median(dark_long_unbiased_scaled / dark_long_unbiased) = 0.0999399959997
set_2_dark_short_unbiased: (median, sigmaG) = (47.0, 5.1891077647696076)
```
![set_2_dark_short_unbiased.png](Test-scalability-of-dark-frames_images/set_2_dark_short_unbiased.png)
![histogram_set_2_dark_short_unbiased.png](Test-scalability-of-dark-frames_images/histogram_set_2_dark_short_unbiased.png)
```python
set_2_dark_long_unbiased_scaled: (median, sigmaG) = (72.656377091806107, 4.4451377935993701)
```
![set_2_dark_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/set_2_dark_long_unbiased_scaled.png)
![histogram_set_2_dark_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/histogram_set_2_dark_long_unbiased_scaled.png)
```python
set_2_difference_long_unbiased_scaled: (median, sigmaG) = (25.155477031802107, 3.6301958647728187)
```
![set_2_difference_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/set_2_difference_long_unbiased_scaled.png)
![histogram_set_2_difference_long_unbiased_scaled.png](Test-scalability-of-dark-frames_images/histogram_set_2_difference_long_unbiased_scaled.png)
