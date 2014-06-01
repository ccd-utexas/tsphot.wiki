In an IPython Notebook:
```
In [ ]:
from __future__ import print_function
import os
import read_spe
import matplotlib.pyplot as plt
%matplotlib inline

In [ ]:
# Until the tsphot is a package, cd to the script directory
script_path = "/Users/harrold/Documents/GitHub/ccd-utexas/tsphot/"
file_path = "/Users/harrold/Downloads/test_tsphot/lightfield/"
file_name = "test_lightbox_10s 2014-05-20 21_56_08.spe"
fpath = os.path.join(file_path, file_name)

In [ ]:
cd "$script_path"

In [ ]:
spe = read_spe.File(fpath)

In [ ]:
(frame, metadata) = spe.get_frame(-1)
print(metadata)
plt.imshow(frame)
```