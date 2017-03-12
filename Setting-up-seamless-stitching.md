
 but the algorithm is relatively time consuming.
The GIST algorithm will need to be run on a machine with many cores if it is to complete in a reasonable time.  Although the algorithm is multi-threaded, it doesn’t seem to speed up a great deal as more threads are added. 
On an 8 core i7, the best way to get speed is run each image on perhaps 2 to 4 cores and run about 12 images
simultaneously. 
You will end up running about 100 threads this way, which seems crazy but it works. 
Unfortunately, the implementation of the algorithm does have a tendency to hang from time to time.
`applyGIST2section_BATCH` attempts to catch these occurrences, kill processes associated with a stalled section and restart them. As of this writing, this approach works well but isn’t perfect. 
Please check, therefore, whether all sections have been produced before conducting further analyses. 
You can re-run `applyGIST2section_BATCH` with the overwrite flag disabled in order to generate any images that were missed the first time.
