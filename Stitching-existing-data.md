If your data have already been acquired and not pre-processed via `syncAndCrunch`, you
should handle them as follows. Each acquisition session should have its own directory [set up like this](https://github.com/BaselLaserMouse/StitchIt/wiki/The-experiment-directory-structure). 
i.e. It needs:

* A meta-data file ("mosaic" file for TissueVision data or "recipe" for BakingTray data).
* A sub-directory called `rawData` that houses the raw data directories. Move them here if they're not already here. 

With the above in place you can use `stitchAllChannels` (see `help stitchAllChannels`) to automate the process of conducting all the pre-stitching analyses and then stitching. e.g.

```
>> cd /mnt/myLocalData/SampleXYZ
>> ls -l
>> stitchAllChannels
```

If you look inside `stitchAllChannels` you'll see it really doesn't do very much. 
Instead of using `stitchAllChannels` you can run the required functions yourself one at a time like this:

```
>> cd /mnt/myLocalData/mySample
>> generateTileIndex %Indexes tiles, determining where each fits in the final volume
>> preProcessTiles(0,1:2,1:2) %Calculate coefficients for correcting artifacts
>> collateAverageImages %Calculate grand average tiles
>> stitchSection([],1) %Stitch all data from channel 1
```

That's it: those are the core commands in *StitchIt*.
So what was going on there?
`generateTileIndex` indexes the tiles to map their names on to their position in the final volume.
Then the `preProcessTiles` command calculates coefficients for the comb correction and average tiles for illumination correction.
The first input argument tells it to only work on directories that already haven’t been processed, the second and third arguments tell it to calculate bidirectional scanning coefficients and illumination correction on channels 1 and 2. 
Average image data for illumination correction are stored for each physical section within that
section’s raw data directory. 
If interupted, `preProcessTiles` can resume where it left off. 
`collateAverageImages` produces the grand average images used for illumination correction (data from the whole specimen contribute to the illumination correction). 
The above steps is most of what `syncAndCrunch` does too.

In case you're wondering what these various corrections are good for, here's an example of the same section before and after illumination correction by dividing out the average tile.
<img src="https://github.com/BaselLaserMouse/StitchIt/wiki/images/illumination_correction.jpg" /> 
As you can see, illumination correction is a big improvement but is not perfect. 
Want it perfect(ish)? [Post-processing steps to the rescue!](https://github.com/BaselLaserMouse/StitchIt/wiki/Post-processing)