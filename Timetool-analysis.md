Functions for the time tool analysis can be found in the TTscripts branch, under 'sfx_utils/sfx_utils/timetool/TT_functions.py'.
Here, we'll give a short introduction into how to use these functions.

Generally, we should distinguish three cases:

1. We trust the calibration by the beamline scientists, and can directly use the psana output

2. Something was off in the automatic edge determination, we need to rerun TTanalysis to obtain good edge positions.

3. It's not possible to obtain the edge position from the TTanalysis, we need to go back to the camera images and determine the step function ourselves. Possible reasons are, wrong ROI, insufficient correction of the etalon, ....

The workflow for the different cases is described below:

1. You're pretty much ready to go, for the different runs, you can simply calculate the delay times:


`from TT_functions import *`

`get_delay(run_start, run_end, roi='30 50', expID, outDir, calib_model=[], diagnostics = False)`

This will create .txt files for each run in range [run_start run_end] of experiment 'expID', containing a stamp and the time delay in fs for each shot. If diagnostics == True, the files will also contain information of edge_pos(px), edge_fwhm and amplitude.

You can also always TT diagnostics for a run calling:

`edge_pos, edge_fwhm, edge_amp = get_diagnostics(run)`

2. You'll want to redo the TT analysis. Before doing so, you will need to perform the calibration first:

`from TT_functions import *`

`model = TTcalib(roi, calib_run, exp, make_plot=False, poly=2)`

When first doing the calibration first, maybe set 'make_plot=True' so you see what is happening. If the correlation is linear, set 'poly=1'.
This will fit edge_pos vs. set delay time, and return a model consisting of 2 or 3 parameters for poly=1 and poly=2, respectively.

When you've done the calibration, you can use the model as input for 'get_delay'

`get_delay(run_start, run_end, roi='30 50', expID, outDir, calib_model=model, diagnostics = False)`

Watch out! The ROI is just a guess, also calling different parameters will be different for different beamlines.

Again you can retrieve the TT diagnostics:

`edge_pos, edge_fwhm, edge_amp = get_diagnostics(run, direct=False, roi='30 50')`








I'd like to describe a few things:
- How to retrieve the timetool analysis done in psana, and where it comes from
- How to re-do it, with scripts ready to launch.
- How to post-process it (filter), with scripts ready to launch