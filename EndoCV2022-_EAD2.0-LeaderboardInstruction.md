Welcome to the EndoCV2020 evaluation wiki!

**Features of Evaluation release-I of EAD2020:**

[1] Detection - `100` images in `.jpg` format

[2] Generalization - `50` images in `.jpg` format

[3] Detection_sequence - `50` images in `.jpg` format ( from a video clip)

[4] SemanticSegmentation - `80` images in `.jpg` format


**Rules and information:**

[1] You are not allowed to self-annotate or train your model using these images

[2] You have to save your results (bounding boxes and masks) and follow the following folder structure to successfully upload on the leaderboard:

	- EndoCV2020_testSubmission/detection_bbox
	- EndoCV2020_testSubmission/generalization_bbox
	- EndoCV2020_testSubmission/semantic_masks
	- EndoCV2020_testSubmission/sequence_bbox

`zip` EndoCV2020_testSubmission and submit it to the leaderboard. *Please note that you cannot put any empty folder or folder with less files than provided**. For example, for detection_bbox you need to have all 100 files (in .txt format, see 3) with corresponding filename (EAD2020_testD_0000.txt)... 
	

[3] `EndoCV2020_testSubmission/detection_bbox`: separate `.txt` files for each image and all bounding boxes should be in the VOC format [see here](https://github.com/sharibox/EAD2019/wiki/EAD2019-Challenge:-Information-regarding-submission-of-your-results)
	
		<class_name> <confidence> <x1> <y1> <x2> <y2>
		
[4] `EndoCV2020_testSubmission/generalization_bbox` and `EndoCV2020_testSubmission/sequence_bbox` follows above [see point 3]

[5] `EndoCV2020_testSubmission/semantic_masks`: please use a `.tif` format for each image with 5 image classes as [5, w, h]. [Related example](https://github.com/sharibox/EAD2019/blob/master/evaluation_semantic/semantic_mask_overlay.py)
		
	<channel 1: Instrument> 
	<channel 2: Specularity>
	<channel 3: Artefact> 
	<channel 4: Bubbles> 
	<channel 5: Saturation>

[6] You are allowed to have only one sub-folder or all sub-folders in [2]. These are options available:
         
          * all options (completes all sub-challenge)
          * detection_bbox, generalization_bbox, sequence_bbox (This completes your detection only sub-challenge)
          * semantic_masks only (This completes your semantic only sub-challenge)


**Features of Evaluation release-I of EDD2020:**

Total of 24 images released. 

[1] You are not allowed to self-annotate or train your model using these images

[2] You have to save your results (bounding boxes and masks) and follow the following folder structure to successfully upload on the leaderboard to EDD challenge website:

- EndoCV2020_testSubmission/detection_bbox
- EndoCV2020_testSubmission/semantic_masks

[3] You are allowed to have only one sub-folder or all sub-folders in [2]. There is no generalisation data for EDD2020 challenge!!!

[4]`EndoCV2020_testSubmission/semantic_masks`: please use a `.tif` format for each image with 5 image classes as [5, w, h]. [Related example](https://github.com/sharibox/EDD2020/blob/master/semanticSegmentationMetricEvaluation.py)

	<channel 1: BE> 
	<channel 2: suspicious>
	<channel 3: HGD> 
	<channel 4: cancer>
	<channel 5: polyp>
