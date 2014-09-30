Timestamps from .spe files from LightField include an absolute timestamp from the data acquisition computer and relative timestamps from the ProEM's internal timer-counter card. See [Princeton Instruments SPE 3.0 File Format Specification](ftp://ftp.princetoninstruments.com/Public/Manuals/Princeton%20Instruments/SPE%203.0%20File%20Format%20Specification.pdf) for details.

**Note:**
* The "exposure started" timestamp from the XML footer metadata is from the system clock of the data acquisition computer. The event corresponds to when "Run Infinite" or "Acquire" were first clicked. The system clock of the data acquisition computer is maintained to within 10 ms of UTC by [Domain Time II Client](https://www.greyware.com/software/domaintime/) and by [Trimble GPS Visual Timing Studio](http://www.trimble.com/timing/thunderbolt-e.aspx). Domain Time Client is software for maintaining Windows internet time servers. It trains the system clock to be synced with 5 external time servers as well as overwrites the system clock every 5 seconds. Trimble Visual Timing Studio is used to overwrite the system clock from the [Trimble GPS Thunderbolt E](http://www.trimble.com/timing/thunderbolt-e.aspx) once per minute.
* The "exposure started" timestamp that accompanies each data frame is from the ProEM internal timer-counter card. The card counts 1E6 ticks per second, starting from the XML footer metadata exposure started timestamp, i.e. when "Run Infinite" or "Acquire" were first clicked. There may be a ~0.01 second offset of the counter/timer timestamps, which is due to delay in fetching the system time. The card has a drift of ~ -6 microseconds/second. The timestamps from the counter/timer card are an independent check of timings. 
* **When triggered with "Readout Per Frame", the effective timestamps are integer seconds, and all exposures begin on an integer second.** For each frame, the effective "exposure started" timestamp is the nearest integer second of that frame's "exposure started" timestamp from the timer-counter card. (The nearest integer second will be within 0.05 seconds of the timestamp. The small < 0.05 second difference is due to delay in fetching the computer's system time for the XML footer metadata's "absolute exposure started" timestamp.) The timestamp is the nearest integer second because the Trimble Thunderbolt E 1 pulse-per-second port is connected directly to the ProEM EXT-SYNC port. (You confirmed that the Trimble GPS was locked in your observing log, and even if the Trimble's time was not accurate - and thus the pulses not once per second on the second - then the times that the Trimble writes to the computer system clock once per minute will be different from the system time maintained by Domain Time Client. This discrepancy will be apparent in the Domain Time Client drift log.)
* The timer-counter card timestamps are validation of the pulses being received. Any missed pulses will be obvious in the timestamps from the timer-counter card. Because recording timestamps from the timer-counter card is independent of trigger behavior, missed triggers do not affect the accuracy of per-frame timestamps. See page 69, Ch 6, External Sync (Readout Per Trigger) in the [ProEM System Manual](ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/ProEM%20System%20Manual.pdf).

TODO:
- When read_spe is a package, there's no need to cd to GitHub/tsphot in order to import read_spe.
- When tsphot is a package, there's no need to cd to GitHub/tsphot at all.
- Make this into a top-level script within read_spe.

Example script for formatting timestamps from .spe:

```python
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot/'

In [2]:
from __future__ import print_function, division
import os
from bs4 import BeautifulSoup
import read_spe
import datetime as dt
import dateutil.parser
import pandas as pd
import csv

In [3]:
file_path = 'D:/synced_to_White_Dwarf_Archive/20140629/SDSS_J160036.83+272117.8'
file_name = 'SDSS_J160036.83+272117.8.spe'
file_full = os.path.join(file_path, file_name)
spe = read_spe.File(file_full)
footer_metadata = BeautifulSoup(spe.footer_metadata, "xml")

In [4]:
trigger_response = footer_metadata.find(name='TriggerResponse').text
ts_begin = footer_metadata.find(name='TimeStamp', event='ExposureStarted').attrs['absoluteTime']
dt_begin = dateutil.parser.parse(ts_begin)
ticks_per_second = int(footer_metadata.find(name='TimeStamp', event='ExposureStarted').attrs['resolution'])
# Check the trigger type, timestamp for beginning data acquisition, and ticks per second.
print(trigger_response)
print(dt_begin)
print(ticks_per_second)

In [5]:
idx_metadata_map = {}
for idx in xrange(spe.get_num_frames()):
    (frame, metadata) = spe.get_frame(idx)
    idx_metadata_map[idx] = metadata

In [6]:
df_metadata = pd.DataFrame.from_dict(idx_metadata_map, orient='index')
df_metadata = df_metadata.set_index(keys='frame_tracking_number')
df_metadata = df_metadata[['time_stamp_exposure_started', 'time_stamp_exposure_ended']].applymap(lambda x: x / ticks_per_second)
df_metadata = df_metadata[['time_stamp_exposure_started', 'time_stamp_exposure_ended']].applymap(lambda x: dt_begin + dt.timedelta(seconds=x))
df_metadata[['diff_time_stamp_exposure_started', 'diff_time_stamp_exposure_ended']] = df_metadata - df_metadata.shift()
df_metadata['diff_time_stamp_exposure_ended-started'] = df_metadata['time_stamp_exposure_ended'] - df_metadata['time_stamp_exposure_started']
# View the dataframe.
print(df_metadata[:10])

In [7]:
# Write out as csv to data location.
csv_name = 'timestamps.csv'
csv_full = os.path.join(file_path, csv_name)
df_metadata.to_csv(csv_full, quoting=csv.QUOTE_NONNUMERIC)
```