**Welcome to the DeepLabCut wiki!**

Here are some **Troubleshooting tips for DeepLabCut 2.0:** 
You can **search within the whole repository** by using the search box in the top left corner! (just be sure to click: `in this repository`)

TIPS: The Jupyter Notebooks provided are fully “run" so you can see expected outputs. They are also annotated with potential errors and considerations. Additionally, with testing of the Notebooks on Colaboratory (https://colab.research.google.com) the user can directly search for any error messages that arise, as typically they involve TensorFlow or other packages not managed by these authors. Please check the GitHub open/closed issues as well! 

You can also always get more info about any function with: 

### HELP:

In ipython/Jupyter notebook:

``deeplabcut.nameofthefunction?``

In Python:

``help(deeplabcut.nameofthefunction)``


**DeepLabCut Installation:**

**"import deeplabcut" fails in Jupyter Notebook** If you installed deeplabcut in a conda environment, you need to switch to that environment within Jupyter (go to Kernel > change Kernel). If this is not possible first run: `conda install nb_conda` then restart the terminal, and then in Jupyter now you can change the kernel to specific environments in Jupyter

**.bash: git: command not found.** Git is not installed on the computer. Install git using https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

**conda: command not found.** Anaconda is not installed on the computer. Install Anaconda using https://conda.io/docs/user-guide/install/index.htmlDuring labeling videos,OSError: [WinError 6] The handle is invalid.  This happens on some Windows installation if ffmeg is not installed correctly. Please install ffmeghttps://video.stackexchange.com/questions/20495

**Access Denied. Insufficient permission to create directories.** This error is specific to the users of Windows operating system. Open command prompt with administrative rights. Use `Run as administrator' while opening the command prompt.

**TensorFlow session or import errors.** TensorFlow, CUDA & Driver versions & When you install TensorFlow, you must have the correct CUDA library and driver for the GPU card. & Check the following guide: https://developer.nvidia.com/cuda-toolkit-archive.

**Windows:** one user reports an issue with **PyTables** (i.e. here) ``pd.read_hdf(path)``. The solution was to upgrade tables from 3.4.4 to 3.4.5.dev using: ``pip install git+https://github.com/PyTables/PyTables``

**MacOS:** Although we tested on Ubuntu 16.04 LTS and Windows 10, DeepLabCut *can* be installed on **MacOS**, but currently, the GUIs are not (well) supported. See more here: https://github.com/AlexEMG/DeepLabCut/issues/101#issuecomment-437628340, and here: https://github.com/AlexEMG/DeepLabCut/issues/141 (currently, MacOS does not work for the GUIs, but this is a WIP)

**Create New Project:**

**FilesExistsError.**  When creating a project, if you do not encase the video path with [ ], it will create a corrupt directory! Delete the corrupt directory and correct the error by placing the video/s inside brackets [ ].

The path must be a string that is passed for videos and for the working directory. If not, you will get errors!
 **i.e. in Windows enter paths by either:**

```r `C:\Users\computername\Videos\reachingvideo1.avi' ```

``` `C:\\Users\\computername\\Videos\\reachingvideo1.avi' ``` (i.e. double backslashes \ \ between C: and Users)

**GUI: Labeling**

GUIs across platforms and screen sizes can be challenging to accommodate (at least for us!), so there may be some troubleshooting involved to get the display size correct. Right now, the GUI first reads the size of your screen, **assuming 1 screen**, the loads the GUI as a scaled size of your screen (roughly ~80-90% of the screen should be filled). If you have two screens, both in landscape mode, you can set the variable ``Screens=2``. If you have a less traditional set up, i.e. on top, or portrait orientation, you need to change the ``displaysize`` variable yourself. To do so, open the code ``labeling_toolbox.py`` (it will be where you installed DeepLabCut, often in your site-packages) and at the top of the code, remove the ``#`` here:

``#mimic small screen: 
#displaysize = (720, 500) ``

And place a ``#`` in front of displaysize here: 

class MainFrame(wx.Frame):
    """Contains the main GUI and button boxes"""

    def __init__(self, parent, config,Screens,scale_w,scale_h):
        displaysize = wx.GetDisplaySize()

If on Windows, you may just need to move the screen up, and drag the lower corner down to see the bottom row of buttons. If you can't see all the buttons, you can pass the variable `winHack` (see more here: https://github.com/AlexEMG/DeepLabCut/blob/master/docs/functionDetails.md#d-label-frames, and how it works: https://youtu.be/quZGGLaittQ)


**Training the network (stopping training):**

**KeyboardInterrupt.** Stopping training causes (seemingly many) error messages. These are normal, as you've interrupted the process by hitting CTRL+C or it reached the end point (default 1.03 M iterations)


**Weights not downloaded.** If you get permission errors FileNotFound (or ValueError: The passed save_path is not a valid checkpoint: xxx\Deeplabcut\lib\site-packages\deeplabcut\pose_estimation_tensorflow\models\pretrained\resnet_v1_50.ckpt) when you run training, first check if the **RestNet weights downloaded**. 

This is an error more common in Windows, but some docker containers might not have privileges for this (it can be user specific). They should be under 'init_weights' (see path in the pose_cfg.yaml file).
For Windows, **also please install GITBASH** https://gitforwindows.org/ and OPEN ``cmd`` by right-clicking "run as ADIM"

see more here: https://github.com/MMathisLab/Docker4DeepLabCut2.0#using-the-docker-for-training-and-video-analysis

You can "cd" in the terminal to this location! i.e. copy and paste this in: "cd usr/local/lib/python3.6/dist-packages/deeplabcut/pose_estimation_tensorflow/models/pretrained/ "

And if you type "ls" to see the list of files, you should see the resnet: resnet_v1_50.ckpt

If it is not there, **run "sudo download.sh" then change the permissions: "sudo chown yourusername:yourusername resnet_v1_50.ckpt"**

Troubleshooting (2):
if it appears the training does not start (i.e. "Starting training..." does not print immediately), then you have another session running on your GPU. Go check "nvidia-smi" and look at the process names. You can only have 1 per GPU!)

**Evaluate the trained network:**

**Could not load matplotlib icon: ...** In Jupyter notebooks or in the terminal this is just a warning, but the plots are being made elsewhere. We do not suppress error messages by default.

**Video Analysis:**

**The videos are analyzed.** but there are videos that were not analyze... When using deeplabcut.analyze_videos make sure DeepLabCut looks for the right type of videos in the directory you passed. Perhaps change the videotype accordingly. For instance, use: ``videotype=`.mp4'``. By default it looks for videos that end with ".avi". 



**SyntaxError: (unicode error) 'unicodeescape' codec can't decode bytes in position 2-3: truncated \UXXXXXXXX escape**

**In windows enter paths by either:**

```r`C:\Users\computername\Videos\reachingvideo1.avi' ```

``` `C:\\Users\\computername\\Videos\\reachingvideo1.avi' ```

see also: https://stackoverflow.com/questions/1347791/

**Outlier Extraction** 

In Windows, you need to run most all the steps with ADMIN rights (i.e. when you open `cwd` you need to run as admin. You can get a [WinError 5] or [WinError 6] if not!  
