## Using data labeled elsewhere

Some users may have data in other formats, yet want to use the DLC pipeline. Here, you need to place your data into our common format. Simply, you can format your data in an excel sheet (.csv file) or pandas array (.h5 file).

Here is a guide to do this. 

**Step 1**: create a project as describe in the user guide: https://github.com/AlexEMG/DeepLabCut/blob/master/docs/UseOverviewGuide.md#create-a-new-project

**Step 2**: edit the ``config.yaml`` file to include your body part names, please take care that spelling, spacing, and capitalization must be IDENTICAL to your labeled data body part names. 

**Step 3**: Please download the excel formated sheet (.csv) from our [demo project](https://github.com/AlexEMG/DeepLabCut/tree/master/examples/Reaching-Mackenzie-2018-08-30/labeled-data/reachingvideo1)
- i.e. this file: https://github.com/AlexEMG/DeepLabCut/blob/master/examples/Reaching-Mackenzie-2018-08-30/labeled-data/reachingvideo1/CollectedData_Mackenzie.csv

**Step 4**: Edit the .csv file such that the X, Y pixel coordinates and the body part names match fully to the config.yaml file list! 

**Step 5**: When you are done, run ``deeplabcut.convertcsv2h5('path_to_config.yaml', scorer= 'experimenter')``

 - The scorer name must be identical to the input name for experimenter that you used when you created the project. This will automatically update "Mackenzie" to your name in the example demo notebook. 
