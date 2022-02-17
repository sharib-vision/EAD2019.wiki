**Segmentation leaderboard:**

- Please follow below folder structure:
*make sure each of the folder contains the exact number of files as in provided for the inference and located in right folder*

> TeamName/segmentation/round1/#yourMasks (all masks should be in .tif format) --> **TeamName should be one we have record of**

> TeamName/segmentation/round2/#yourMasks (all masks should be in .tif format)--> **TeamName should be one we have record of**

- Zip your folder `test_1' folder and [Upload your **segmentation** submission](https://endocv2022.grand-challenge.org/evaluation/segmentation-task-for-round-i-ead20/submissions/create/)

- [See here how to save images](https://www.scivision.dev/writing-multipage-tiff-with-python/) --> you will get codec error if you so not save in proper format

``e.g. from tifffile import imsave 
       imsave(os.path.join(args.compositeImageDir,fileNameOnly+'.tif'), im_mask) 
``

- Note: all files in segmentation should be ``fileName.tif``

**Detection leaderboard:**

- Folder structure and files that need to be inside your submission:

- To convert all your predictions from VOC to json (single file), [please see here](https://github.com/sharibox/EndoCV2021-polyp_det_seg_gen/blob/main/voc2jsonCOCO_EAD2.py)

- [Other conversions like yolo2voc can be found here](https://github.com/sharibox/EAD2019)

> TeamName/detection/round1.json --> **TeamName should be one we have record of**

> TeamName/detection/round2.json --> **TeamName should be one we have record of**

- Zip your folder `test_1' folder [Upload your **detection** submission](https://endocv2022.grand-challenge.org/evaluation/detection-task-for-round-i-ead20/leaderboard/)

``Wait for the result to appear. Due to large amount of data, this might take a while (approximately 10 mins..., please do not send us any email before this!!!) ``

Please use a `.tif` format for each image with 5 image classes as [5, w, h]. [Related example](https://github.com/sharibox/EAD2019/blob/master/evaluation_semantic/semantic_mask_overlay.py)	
classes=['nonmucosa', 'artefact', 'saturation', 'specularity', 'bubbles']

	<channel 1: nonmucosa> 
	<channel 2: artefact>
	<channel 3: saturation> 
	<channel 4: specularity> 
	<channel 5: bubbles>