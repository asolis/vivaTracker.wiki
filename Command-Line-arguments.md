### Name
    vivaTracker   executes a tracking method using a video sequence and outputs the results
### Synopsis 
    vivaTracker [-h] [-m=value] [-o filename | -o folder] [-p] sequence
### Description
Execute the tracking method specified with the option -m over the video **sequence**. If no method is specified the default one will be the **skcf** algorithm. 
The sequence could be a video file, a folder containing images, a dataset sequence (e.g., vot2013/bolt) or url pointing to a video (e.g., http://urltoyourvideo.com/video.mov). If there is a file containing the ground truth under the same folder of the sequence (i.e., file with the filename "groundtruth.txt"), the **vivaTracker** executable will output the ground truth along the trackers output. The existing ground truth will be used to initialize the tracker for the first frame. If no ground truth is found the user will be able to select a rectangular region to track in the video with two clicks (i.e., first click defines the top left corner and second click the bottom right corner). The 'SPACE' key in your keyboard can be used to pause/play the current sequence, allowing a better selection of the target. Optional outputs can be specified to store the visual results in a video or image sequence. 

The following options are available:
```
Usage: vivaTracker [params] sequence 

	-h, --help (value:true)
		print this help message
	-m, --method (value:skcf)
		tracking methods: kcf, kcf2, skcf, ncc, tld, struck, ...
	-o, --output
		output video filename / folder for images output
	-p, --pause
		start sequence paused

	sequence
		url, file, folder, vot_sequence
```


### Displaying Individual Tracking Methods Options

To display individual tracking method options you need to specify the tracking method (i.e., -m=value) and the -? option. For example, to list the details and options the **skcf** algorithm 

```
$./vivaTracker -m=skcf -?

Andrés Solís Montero, Jochen Lang, Robert Laganiere (sKCF): 
Scalable Kernel Correlation Filter with Sparse Feature Integration. 2015

Usage: skcf [params] 

	-?, --usage (value:true)
		print this message
	-f, --feat (value:fhog)
		feature type: fhog, gray, rgb, hsv, hls
	-s, --scale
		turn on scale estimation
	-t, --type (value:g)
		correlation type: g(gaussian), p(polynomial), l(linear)
```

##### Using a video file (with tracking method kcf)
```
$./vivaTracker -m=kcf video.avi 
```

For a complete list of of available methods check the [here](https://github.com/asolis/vivaTracker/wiki/List-of-available-Algorithms-and-Datasets).

##### Using a folder containing a sequence of images (with tracking method kcf2) 
```
$./vivaTracker -m=kcf2 /path/to/img/folder/
```
For a complete list of of available methods check the [here](https://github.com/asolis/vivaTracker/wiki/List-of-available-Algorithms-and-Datasets).

##### Using a sequence from a dataset

If we would like to run the opentld method with the sequence **ball2** from dataset **vot2015**
```
$./vivaTracker -m=opentld vot2015/ball2
```
The dataset **vot2015** should be already downloaded into the **sequences** folder. Check how to build the project
for more details about the datasets. 

For a complete list of of available methods check the [here](https://github.com/asolis/vivaTracker/wiki/List-of-available-Algorithms-and-Datasets).