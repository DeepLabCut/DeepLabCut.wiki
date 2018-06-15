Welcome to the DeepLabCut wiki!

# Quick Training Guide: 
  After becoming familiar with the workflow, here is the list of commands to run in the terminal for training. You will need to adjust the **myconfig.py** file first (and you will need to adjust your folder names below accordingly):
  
 (A) Place your videos in the folder DeepLabCut-master/Generating_a_Training_Set, then select and label frames:
  
      $ python3 Step1_SelectRandomFrames_fromVideos.py
  (B) Then, in the folder Generating_a_Training_Set:
  
      $ python3 Step2_ConvertingLabels2DataFrame.py
  (C) Check labels, and prepare to run: 
  
      $ python3 Step3_CheckLabels.py  #go check the frames in the newly created folders, then if okay, run:
      $ python3 Step4_GenerateTrainingFileFromLabelledData.py
	
 (D) Transfer the folders just created:

       $ cp -R ~/DeepLabCut-master/Generating_a_Training_Set/YOURexperimentNameTheDate-trainset95shuffle1 ~/DeepLabCut-master/pose-tensorflow/models/

       $ cp -R ~/DeepLabCut-master/Generating_a_Training_Set/UnaugmentedDataSet_YOURexperimentNameTheDate/ ~/DeepLabCut-master/pose-tensorflow/models/
 
(E) Download the pre-trained weights (if not already done): 
  
      $ cd ..
      $ cd pose-tensorflow/models/pretrained
      $ ./download.sh
	 
(F) Train: 

      $ cd pose-tensorflow/models/YOURexperimentNameTheDate-trainset95shuffle1/train #change this to your folder name!
      $ TF_CUDNN_USE_AUTOTUNE=0 CUDA_VISIBLE_DEVICES=0 python3 ../../../train.py 
	 
(see Steps 7 & 8 on the README page for post-training analysis!)
