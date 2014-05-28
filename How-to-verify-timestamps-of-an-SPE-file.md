Timestamps from .spe files from LightField include an absolute timestamp from the data acquisition computer and relative timestamps from the ProEM's internal timer-counter card. See [Princeton Instruments SPE 3.0 File Format Specification](ftp://ftp.princetoninstruments.com/Public/Manuals/Princeton%20Instruments/SPE%203.0%20File%20Format%20Specification.pdf) for details.

**Note:**
* The "exposure started" timestamp from the XML footer metadata is from the system clock of the data acquisition computer. The event corresponds to when "Run Infinite" or "Acquire" were first clicked. The system clock of the data acquisition computer is maintained to within 10 ms of UTC by [Domain Time II Client](https://www.greyware.com/software/domaintime/) and by [Trimble GPS Visual Timing Studio](http://www.trimble.com/timing/thunderbolt-e.aspx). Domain Time Client is software for maintaining Windows internet time servers. It trains the system clock to be synced with 5 external time servers as well as overwrites the system clock every 5 seconds. Trimble Visual Timing Studio is used to overwrite the system clock from the [Trimble GPS Thunderbolt E](http://www.trimble.com/timing/thunderbolt-e.aspx) once per minute.
* The "exposure started" timestamp that accompanies each data frame is from the ProEM internal timer-counter card. The card counts 1E6 ticks per second, starting from the XML footer metadata exposure started timestamp, i.e. when "Run Infinite" or "Acquire" were first clicked. The timer-counter card is an independent check for timings. The card has a drift of ~ -6 microseconds/second. The timestamps from the card is an independent check of timings.
* **When triggered with "Readout Per Frame", the effective timestamps are integer seconds.** For each frame, the effective "exposure started" timestamp is the nearest integer second of that frame's "exposure started" timestamp from the timer-counter card. (The nearest integer second will be within 0.05 seconds of the timestamp. The small < 0.05 second difference is due to delay in fetching the computer's system time for the XML footer metadata's "exposure started" timestamp.) The timestamp is the nearest integer second because the Trimble Thunderbolt E 1 pulse-per-second port is connected directly to the ProEM EXT-SYNC port. (You confirmed that the Trimble GPS was locked in your observing log, and even if the Trimble's time was not accurate - and thus the pulses not once per second on the second - then the times that the Trimble writes to the computer system clock once per minute will be different from the system time maintained by Domain Time Client. This discrepancy will be apparent in the Domain Time Client drift log.)
* The timer-counter card timestamps are validation of the pulses being received. Any missed pulses will be obvious in the timestamps from the timer-counter card. Because recording timestamps from the timer-counter card is independent of trigger behavior, missed triggers do not affect the accuracy of per-frame timestamps. See page 69, Ch 6, External Sync (Readout Per Trigger) in the [ProEM System Manual](ftp://ftp.princetoninstruments.com/public/Manuals/Princeton%20Instruments/ProEM%20System%20Manual.pdf).

Example script for formatting timestamps from .spe:
```
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot/'
C:\Users\admin\Documents\GitHub\tsphot

In [2]:
from __future__ import print_function
from __future__ import division
import read_spe
import datetime as dt
import dateutil.parser

In [3]:
file_path = 'D:/sync_to_White_Dwarf_Archive/20140524/QSVir/QSVir.spe'
spe = read_spe.File(file_path)

In [4]:
# TODO: use beautiful soup to pull from lxml. get:
# triggerResponse: readoutPerTrigger
# result = spe.footer_metadata.DataHistories.DataHistory.Origin.iterfind("Hardware")

In [5]:
ts_event = spe.footer_metadata.MetaFormat.MetaBlock.TimeStamp.attrib['event']
ts_begin = spe.footer_metadata.MetaFormat.MetaBlock.TimeStamp.attrib['absoluteTime']
print(ts_event, ts_begin)
dt_begin = dateutil.parser.parse(ts_begin)
ExposureStarted 2014-05-24T05:34:27.7733103Z

In [6]:
# need utc, diffs
ticks_per_second = int(spe.footer_metadata.MetaFormat.MetaBlock.TimeStamp.attrib['resolution'])
for idx in xrange(spe.get_num_frames()):
    (frame, metadata) = spe.get_frame(idx)
    if idx == 0:
        ts_new_rel = metadata['time_stamp_exposure_started'] / ticks_per_second
        dt_new_abs = dt_begin + dt.timedelta(seconds=ts_new_rel)
        print(metadata['frame_tracking_number'], dt_new_abs.isoformat())
        continue
    else:
        dt_old_abs = dt_new_abs
        ts_new_rel = metadata['time_stamp_exposure_started'] / ticks_per_second
        dt_new_abs = dt_begin + dt.timedelta(seconds=ts_new_rel)
        dt_diff = dt_new_abs - dt_old_abs
        print(metadata['frame_tracking_number'], dt_new_abs.isoformat(), dt_diff)
```