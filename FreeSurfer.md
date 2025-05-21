
[FreeSurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeSurferWiki) is a software package for the analysis and visualization of structural and functional neuroimaging data from cross-sectional or longitudinal studies. It is developed by the [Laboratory for Computational Neuroimaging](https://www.martinos.org/lab/lcn) at the [Athinoula A. Martinos Center for Biomedical Imaging.](http://martinos.org/) FreeSurfer is the structural MRI analysis software of choice for the [Human Connectome Project.](https://github.com/Washington-University/Pipelines/wiki/v3.4.0-Release-Notes,-Installation,-and-Usage)


To run your analysis in CBRAIN, please follow the steps: 

## 1. [[Create a project]]

## 2. [[Upload files]]

#### Select your input file(s)

Please note the following prerequisites:
1. FreeSurfer licence file

To use the FreeSurfer tool and make it operational, you must first obtain a licence key. Obtaining the licence is free and comes in the form of a license.txt file. Once you have obtained the license.txt file, please upload it to CBRAIN and put the file in your system project.

Make sure the file is set to the type "FreeSurfer License". You only need to do this once.

Then you can launch Free Surfer 7.2.0 by selecting the tool 'FreeSurferReconAll' and your NII input file, it will automatically use your license file too. Freesurfer (v7.4.1 most recent version) is available to all users.

You can download the licence key by clicking on this link [[https://surfer.nmr.mgh.harvard.edu/fswiki/License]]

2. Input format: **Single NIfTI file**. 

FreeSurfer tool can only take one NIfTi file input at a time to run it successfully.
If you want to select multiple NIfTI files and run FreeSurfer, then you will have to create a CBRAIN file list.

To create a CBRAIN File list, please:
- select the NIfTI files you want to run,
- click on the icon "More" in the right corner of the window,
- select "Create a file list"
The file list will be created in your current project.

<kbd>![image](https://github.com/user-attachments/assets/4547039a-c20b-485f-a6c6-1f30cfa3366c)</kbd>

## 3. [[Launch Task]]

Process the Launch Task steps and select the FreeSurferReconAll tool, the server where you want to launch and the version:

<kbd>![image](https://github.com/user-attachments/assets/a2f81373-d213-4ab1-8493-081c86aa3670)</kbd>
 
## 4. Task parameters

* Select where you want to _Save results to_ and to which _Project_
* Set up the task parameters according to your analysis.

**Note**: 
* Any field marked with an * is mandatory, like _Input folder_. 
* Remember, the FreeSurfer licence you saved in your system project will be automatically selected from there.

<kbd>![image](https://github.com/user-attachments/assets/339496e5-9907-4091-8a71-080e12414777)</kbd>

* Study parameters are available and optional: you can specify sessions name, sessions options.

<kbd>![image](https://github.com/aces/cbrain/assets/115739667/df39bffe-5a28-4a67-8847-9d0c2d286f10)</kbd>

## 5. Output 

All the outputs are BIDS conform and stored under their correspondent directory (e.g. anat, func dwi..). 

You can navigate in the tree directory by expanding each folder and visualize files without the need to download them by simply clicking on the link. Once the image is loaded, you will be able to change the settings such as the color map or the threshold for examples.

<kbd>![image](https://github.com/aces/cbrain/assets/115739667/4dfa5f29-df19-463a-9da8-02b10e5a4934)</kbd>

<kbd>![image](https://github.com/aces/cbrain/assets/115739667/5aa0e58d-d758-47cd-a0c2-57b0fb587116)</kbd>

## <img src= "https://user-images.githubusercontent.com/115739667/223515025-f546da2a-831c-4478-abec-4ae7f2db6942.png" width="50">WARMING NOTE:

The status of your task might be `Completed`, however you might not have any results. It is usually caused by the input file.

For example of an ouput file that actually was `not Completed`:

<kbd>![image](https://github.com/aces/cbrain/assets/115739667/b021d0fe-1f66-4a9e-90c5-efa414a0de34)</kbd>

If you have any issue or questions,  please don't hesitate to contact us @support@neurohub.ca

