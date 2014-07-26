Prototype module for autoguiding.

**Note:** As of 2014-07-26, do not use this script as-is for exporting from SPE to FITS. Use the "Export Data..." button in LightField then modify the FITS headers after export. The absolute timestamp in the SPE metadata XML footer is required for absolute timings. This script uses the file creation time as a temporary substitute for the absolute timestamp.

TODO:
- Make a module config file using https://docs.python.org/2/library/configparser.html
- Log autoguiding events using https://docs.python.org/2/library/logging.html

In an IPython notebook:
```python
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot/'

In [2]:
from __future__ import print_function, division
import os
import sys
import time
import datetime as dt
import read_spe
from astropy.io import fits
import matplotlib.pyplot as plt
%matplotlib inline

In [3]:
fdir_spe   = 'D:/synced_to_White_Dwarf_Archive/20140629/SDSS_J160036.83+272117.8'
fname_spe  = 'SDSS_J160036.83+272117.8.spe'
fpath_spe  = os.path.join(fdir_spe, fname_spe)
fdir_fits  = fdir_spe
fname_fits = 'temp.fits'
fpath_fits = os.path.join(fdir_fits, fname_fits)
if not os.path.isfile(fpath_spe):
    raise IOError(("File does not exist: {fpath_spe}").format(fpath_spe=fpath_spe))
print(("INFO:\n"+
       " SPE file:\n"+
       " {fpath_spe}\n"+
       " FITS file:\n"+
       " {fpath_fits}").format(fpath_spe=fpath_spe, fpath_fits=fpath_fits))

In [4]:
def write_last_frame_to_fits(fpath_spe, fpath_fits):
    """
    Write the last frame of an SPE file to FITS format.

    NOTE:
    - (0,0) is in upper left for N up, E left (from default chip orientation).
      The default for DS9 is (0,0) in lower left.
    - If DS9 has temp.fits open, DS9 locks the file from being written to.
      This isn't a problem for other programs.
    - Do not use the file creation time for your final reducitons.
      Use the timestamp from the SPE metadata XML footer after clicking "Stop".
    """
    spe_ctime = os.path.getctime(fpath_spe)
    spe = read_spe.File(fpath_spe)
    (frame, metadata) = spe.get_frame(-1)
    if os.path.isfile(fpath_fits):
        os.remove(fpath_fits)
    hdu = fits.PrimaryHDU(frame)
    hdulist = fits.HDUList([hdu])
    prihdr = hdulist[0].header
    prihdr['FCTIME']   = (dt.datetime.utcfromtimestamp(spe_ctime).isoformat(),
                          'SPE file creation time (UTC, ISO 8601)')
    prihdr['FCTIMEUX'] = (spe_ctime,
                          'SPE file creation time (Unix time)')
    prihdr['FRAMENUM'] = (metadata['frame_tracking_number'],
                          'Frame tracking number. FRAMENUM >= 1')
    prihdr['EXPSTART'] = (metadata['time_stamp_exposure_started'],
                          'Time (us) from "Acquire"/"Run Inf" to exp start')
    prihdr['EXPEND']   = (metadata['time_stamp_exposure_ended'],
                          'Time (us) from "Acquire"/"Run Inf" to exp end')
    hdulist.writeto(fpath_fits)
    return None

In [5]:
sleep_time = 1 # seconds
stop_msg  = ("INFO: To stop program, hit Ctrl-C\n"+
             " If in IPython Notebook, click \'Interrupt Kernel\'.")
sleep_msg = ("INFO: Sleeping for {num} seconds between iterations.").format(num=sleep_time)
print(stop_msg)
print(sleep_msg)

In [6]:
# Note:
# - If DS9 has temp.fits open, DS9 locks the file from being written to.
#   This isn't a problem for other programs.
is_first_iter = True
while True:
    # Check the SPE file size for later comparison.
    fsize_spe_new = os.path.getsize(fpath_spe)
    # On the first iteration, always write out a new FITS file...
    if is_first_iter:
        bool_write_and_autoguide = True
    # ...otherwise check that a new FITS file should be written out.
    else:
        # If LightField wrote to the SPE file, write out a new FITS file...
        if fsize_spe_old < fsize_spe_new:
            bool_write_and_autoguide = True
        # ...otherwise do nothing.
        else:
            pass
    if bool_write_and_autoguide:
        try:
            write_last_frame_to_fits(fpath_spe=fpath_spe,
                                     fpath_fits=fpath_fits)
            print(("INFO: FITS file updated at {dt_now}.\n"+
                   " FITS file:\n"+
                   " {fpath_fits}").format(dt_now=dt.datetime.now(),
                                            fpath_fits=fpath_fits))
        except WindowsError as err:
            print(err, file=sys.stderr)
            print(("WARNING: A program has locked the FITS file.\n"+
                   " Close the program (e.g. DS9) to allow writing to the FITS file.\n"+
                   " FITS file was not updated:\n"+
                   " {fpath_fits}").format(fpath_fits=fpath_fits),
                  file=sys.stderr)
        ####################
        # TODO: INSERT CALL TO AUTOGUIDING ROUTINE HERE
        ####################
    # Set comparison varibles for next iteration then sleep.
    is_first_iter = False
    fsize_spe_old = fsize_spe_new
    bool_write_and_autoguide = False
    time.sleep(sleep_time)
```

For testing:
```python
In [7]:
# TEST:
# If test_hdulist is open, astropy probably has a lock on it.
try:
    test_hdulist.close()
except NameError:
    print("INFO: test_hdulist doesn't exist.")
test_hdulist = fits.open(fpath_fits)
print(test_hdulist.info())
print(test_hdulist[0].header)
test_data = test_hdulist[0].data
plt.imshow(test_data)
test_hdulist.close()
```