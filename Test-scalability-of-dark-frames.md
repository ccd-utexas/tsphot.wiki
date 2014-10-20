# Summary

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

