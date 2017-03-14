
This is detailed developer documentation on the process of generating the tile index files. 
It concerns mainly data from the TissueCyte 1000, where tile position does not map obviously on to the file names. 


The first step is to locate the position of each tile in the stack (x,y,z,channel). 
All data from the same physical section (all depth and all channels) are saved in the same direc-
tory. 
One 16 bit monochrome TIFF per tile. 
Each image has a unique file name, for example: `11192014-1927-78469_01.tif`. The format of the file name is:
`MMDDYYY-HHMM-[TILEINDEX]-[CHANNEL].tif`. 
The `TILEINDEX` value does not quite indicate the order in which the tiles were acquired. 
Say the system is imaging a 10 by 10 tile array with 3 optical sections this will produce 300 images per channel. 
Based on the TILEINDEX numbers, the first hundred images will comprise the first optical section, second hundred the second optical section and so forth. 
This is despite the fact that, say, the first three images will be three depths at the same X/Y
position.
The file names do not directly define the position of the tile in the stack. 
We must therefore calculate this using the meta-data file (the so-called "Mosaic" file) and the
file’s index number. 
There are two classes of Mosaic file. 
There is the ‘master’ Mosaic file in the experiment’s root directory and there are are also
section-specific Mosaic files in each physical section directory. 
These latter repeat the information contained in the Master file and also include the X/Y stage position of each tile in units of μm multiplied by 10.
The `generateTileIndex` function writes a binary file index in each physical section directory. 
This, in turn, can be read by `readTileIndex`. 
We deliberately do not use .MAT files in order to make the pipeline more friendly to open-source MATLAB alternatives such as Python. 
Luckily, determining the position of each tile is quick. 
We simply use the Mosaic files and the index of each file.
No need to even look at the TIFF meta-data.
Thus it takes about 1 second to do each physical section and the process can be done in parallel if needed. 
On rare occasions a tile may be skipped during acquisition and if this happens the tile numbering will be disrupted. 
This issue is addressed by `identifyMissingTiles`.
Once this step has been completed it is immediately possible to look at a stitched section. 
Use the `peekSection` command to do this. 
This command produces a rough and ready impression of what the data look like. 
This should be quick: under 10 seconds for a typical brain slice at 1μm per pixel.

Note that along with the tile index, a `tileStats.mat` file is produced that logs the mean intensity of each tile. 