In the folder **"Evaluation-tools"**, you will find code to evaluate the performance of the trained network on the whole data set (train and test images).

*For steps that require CUDA, if you are using the Docker container https://github.com/MMathisLab/Docker4DeepLabCut, run steps that say "CUDA_VISIBLE_DEVICES.." inside the container. We run all the network analysis steps listed below in the container:

**NETWORK EVALUATION:** 

     $ CUDA_VISIBLE_DEVICES=0 python3 Step1_EvaluateModelonDataset.py #to evaluate your model [needs TensorFlow <1.2]

     $ python3 Step2_AnalysisofResults.py  #to compute test & train errors for your trained model 


**NOVEL VIDEO ANALYSIS:** 

After successfully training and finding low generalization error for the network, you can extract labeled points and poses from all videos and plot them above frames. Of course one can use the extracted poses in many other ways.

To run the trained network on other videos and label videos results, there are several options. 

To begin, first edit the **myconfig_analysis.py** file

   - TIP: if you have multiple videos, then leave the file path blank, and it will loop over all the folders (videos). 

For extracting posture from a folder with videos:

     $ CUDA_VISIBLE_DEVICES=0 python3 AnalyzeVideos.py [ this requires TensorFlow < 1.2]

 To make labeled videos:

     $ python3 MakingLabeledVideo.py #this makes pretty videos (you can change mark size, color maps, and alpha labels in this script as well) 

     

NOTE: if you are using the Docker container, and did not change the FFMEG binding, this will fail (i.e. it will label frames, but not make the video); you can either run outside the docker, or bind the download file correctly (see Docker4DeepLabCut for more info).

     $ python3 MakingLabeledVideo_fast.py #fast but less flexible 
