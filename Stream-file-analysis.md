A `StreamInterface` class is provided to streamline extracting information .stream files, which contain the unmerged indexing output of _CrystFEL_. 

### Unit cell distributions
For the unit cell distributions of the imaged crystals (similar to _CrystFEL_'s Unit Cell Explorer): 
```
from sfx_utils.interfaces.stream_interface import StreamInterface

st = StreamInterface("example.stream", cell_only=True)
st.plot_cell_parameters()
```
will produce the following plot:
![download-3](https://user-images.githubusercontent.com/6363287/156474720-b6d2ce4b-82af-49df-a2be-bc1d0df27914.png)

### Peakogram and reflection intensity analysis
To produce a peakogram of the reflections' intensity distribution as a function of resolution and a few other useful intensity-analysis plots, use the following lines of code:
```
st = StreamInterface("example.stream") 
st.plot_peakogram()
```
By using the default `cell_only=False`, all the reflection information gets stored in the object under the class variable `st.stream_data`. The following plot is produced:
![download-2](https://user-images.githubusercontent.com/6363287/156474744-ea04e636-f78c-46f6-9c44-cc4706a84e67.png)
One could alternatively plot the 'Iogram', in which the integrated rather than max peak intensities are plotted as a function of resolution, by running `st.plot_peakogram(plot_Iogram=True)`.

### Stream editor
A new stream file can be generated from a subset of crystals recorded in the original file. For example, the following lines will select the crystals with a certain c-axis length:
```
cells = st.get_cell_parameters()
indices = np.where(cells[:,2]<86.5)[0]
st.write_stream(indices, "select_caxis.stream") 
```