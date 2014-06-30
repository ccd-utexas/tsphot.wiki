Timestamps from .spe files from LightField include an absolute timestamp from the data acquisition computer and relative timestamps from the ProEM's internal timer-counter card. See [Princeton Instruments SPE 3.0 File Format Specification](ftp://ftp.princetoninstruments.com/Public/Manuals/Princeton%20Instruments/SPE%203.0%20File%20Format%20Specification.pdf) for details.

**Note:**
* The "exposure started" timestamp from the XML footer metadata is from the system clock of the data acquisition computer. The event corresponds to when "Run Infinite" or "Acquire" were first clicked. The system clock of the data acquisition computer is maintained to within 10 ms of UTC by [Domain Time II Client](https://www.greyware.com/software/domaintime/) and by [Trimble GPS Visual Timing Studio](http://www.trimble.com/timing/thunderbolt-e.aspx). Domain Time Client is software for maintaining Windows internet time servers. It trains the system clock to be synced with 5 external time servers as well as overwrites the system clock every 5 seconds. Trimble Visual Timing Studio is used to overwrite the system clock from the [Trimble GPS Thunderbolt E](http://www.trimble.com/timing/thunderbolt-e.aspx) once per minute.
* The "exposure started" timestamp that accompanies each data frame is from the ProEM internal timer-counter card. The card counts 1E6 ticks per second, starting from the XML footer metadata exposure started timestamp, i.e. when "Run Infinite" or "Acquire" were first clicked. There may be a ~0.01 second offset of the counter/timer timestamps, which is due to delay in fetching the system time. The card has a drift of ~ -6 microseconds/second. The timestamps from the counter/timer card are an independent check of timings. 
* **When triggered with "Readout Per Frame", the effective timestamps are integer seconds, and all exposures begin on an integer second.** For each frame, the effective "exposure started" timestamp is the nearest integer second of that frame's "exposure started" timestamp from the timer-counter card. (The nearest integer second will be within 0.05 seconds of the timestamp. The small < 0.05 second difference is due to delay in fetching the computer's system time for the XML footer metadata's "exposure started" timestamp.) The timestamp is the nearest integer second because the Trimble Thunderbolt E 1 pulse-per-second port is connected directly to the ProEM EXT-SYNC port. (You confirmed that the Trimble GPS was locked in your observing log, and even if the Trimble's time was not accurate - and thus the pulses not once per second on the second - then the times that the Trimble writes to the computer system clock once per minute will be different from the system time maintained by Domain Time Client. This discrepancy will be apparent in the Domain Time Client drift log.)
* The timer-counter card timestamps are validation of the pulses being received. Any missed pulses will be obvious in the timestamps from the timer-counter card. Because recording timestamps from the timer-counter card is independent of trigger behavior, missed triggers do not affect the accuracy of per-frame timestamps. See page 69, Ch 6, External Sync (Readout Per Trigger) in the [ProEM System Manual](ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/ProEM%20System%20Manual.pdf).

Example script for formatting timestamps from .spe:
```
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot/'

In [2]:
from __future__ import print_function
from __future__ import division
from bs4 import BeautifulSoup
import read_spe
import datetime as dt
import dateutil.parser
import os
import csv

In [3]:
file_path = 'D:/synced_to_White_Dwarf_Archive/20140629/SDSS_J160036.83+272117.8'
file_name = 'SDSS_J160036.83+272117.8.spe'
file_full = os.path.join(file_path, file_name)
spe = read_spe.File(file_full)

In [4]:
soup = BeautifulSoup(spe.footer_metadata, "xml")
trigger_response = soup.find(name='TriggerResponse').text
ts_begin = soup.find(name='TimeStamp', event='ExposureStarted').attrs['absoluteTime']
dt_begin = dateutil.parser.parse(ts_begin)
print(trigger_response)
print(dt_begin)

In [5]:
# need utc, diffs
# consider using pandas dataframe
ticks_per_second = int(soup.find(name='TimeStamp', event='ExposureStarted').attrs['resolution'])
file_out = os.path.join(file_path, 'timestamps.csv')
with open(file_out, 'w') as fcsv:
    csvwriter = csv.writer(fcsv, quoting=csv.QUOTE_NONNUMERIC)
    for idx in xrange(spe.get_num_frames()):
        (frame, metadata) = spe.get_frame(idx)
        if idx == 0:
            ts_new_rel = metadata['time_stamp_exposure_started'] / ticks_per_second
            dt_new_abs = dt_begin + dt.timedelta(seconds=ts_new_rel)
            csvwriter.writerow([metadata['frame_tracking_number'], dt_new_abs.isoformat(), ''])
            continue
        else:
            dt_old_abs = dt_new_abs
            ts_new_rel = metadata['time_stamp_exposure_started'] / ticks_per_second
            dt_new_abs = dt_begin + dt.timedelta(seconds=ts_new_rel)
            dt_diff = dt_new_abs - dt_old_abs
            csvwriter.writerow([metadata['frame_tracking_number'], dt_new_abs.isoformat(), dt_diff])  
```