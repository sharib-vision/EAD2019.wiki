## EAD2019 Leaderboard 
@ead2019 team

### Submission Styles

- ead2019_testSubmission

		- detection_bbox
		- generalization_bbox
		- semantic_masks

- Zip the "ead2019_testSubmission" folder as ead2019_testSubmission.zip and upload to [EAD2019 submission page](https://ead2019.grand-challenge.org/evaluation/submissions/)

*Please note that you should not put any empty folder inside. So, if you are aiming at detection only then please put only "detection_bbox" inside your zipped folder.*
  
- detection bbox/generalization bbox  - VOC format in  **.txt**
  
  	`` <class_name> <confidence> <x1> <y1> <x2> <y2> ``
  		
  	example1: specularity	0.92 268 414 292 438
  	example2: artifact	0.98 219 182 243 207
  		
  	Tips:
  		
  	- If you have a YOLO format (.txt) please convert to VOC format
  		- check our "scripts/run_yolo2voc.py"
  
- semantic masks
  	- **filename_mask.tif** file with 5 channels
  		
	``<channel 1: Instrument> <channel 2: Specularity> <channel 3 Artefact> <channel 4: Bubbles> <channel 5: Saturation>``
  		
  	- <span style="color:red"> semantic bbox detection criteria has been removed. Now, the participants will be scored only on their semantic segmentation </span>

#### Allowed Submissions

- **Case 1:** only semantic is allowed
- **Case 2:** Only detection is allowed
- **Case 3:** All detection, generalization and semantic allowed
- **Case 4:** Detection and semantic allowed *Note: there is no detection for semantic now!*
- **Case 5:** Generalization only allowed with detection 
	 *Note: Generalization alone is not accepted as we need to compute the score deviation)*

### Evaluation Scoring

1. **Endoscopic Artefact Detection**
	- Final score: 0.6 * mAP + 0.4 * IoU

*Please note that your IoU should be in proportion to mAP, if you pass this check criteria, you will see IoU-mAP ration check to appear 1 otherwise this will be 0. Please make sure that you have value 1.0 else your score will not be considered while picking the winner of detection sub-task.*

2. **Generalization of Artefact Detection**
	- Deviation score per class above or below tolerance (+/-5%) will be reported

   **Lowest deviation score with the highest mAP will be decided as winner of this sub-task.**

	*For example: Lets say tolerance is 10%, then if your algorithm in detection gives an mAP/class of 30% then your generalization should be with in the tolerance range, i.e., 27%<=mAP/class<=33%, in this scenario your deviation will be zero. However, anything below or above will be penalized. Lets say if your algorithm scores 25% on generalization data then your deviation will be 2% which will be reported.*
	
3. **Semantic Segmentation**
	- Final score: 0.75 * overlap + 0.25 * F2-score (Type-II error)

**Please note that the leaderboard ranking based on your detection method. This does reflect the final evaluation for generalisation/segmentation/overall. However, you can compare your scores with others by just looking up. Unfortunately we were not able to set-up leaderboard for individual tasks. Also, we think it is interesting to compare different metrics from each other to see how well we perform and where we need improvement**