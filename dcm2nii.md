DCM2NII attempts to convert images from the proprietary scanner format to the NIfTI format used by FSL, SPM5, MRIcron and many other brain imaging tools. NIfTI is a modern incarnation of the Analyze format, but includes important information like the orientation of the image. DCM2NII is a stand-alone program that is distributed with MRIcron. It is natively compiled for Windows, Linux x86, Mac OSX PPC and Mac OSX x86.


## 1. [[Create a project]]

## 2. [[Upload files]]

#### Select your input files

Please note the following prerequisites:
For this tutorial, we got DICOM input file collection from an Open data source [3dicomeviewer](https://3dicomviewer.com/dicom-library/)

<kbd><img width="2283" height="492" alt="image" src="https://github.com/user-attachments/assets/29340a50-3883-404b-b59a-70a6bd49dcf7" />
</kbd>

## 3. [[Launch Task]]

Process the Launch Task steps and select dcm2nii tool:
 
<kbd><img width="2280" height="492" alt="image" src="https://github.com/user-attachments/assets/794d398f-fe57-43ff-953a-0a79d3efe38e" /></kbd>

## 4. Task parameters

Set up the task parameters according to your analysis

<kbd><img width="2280" height="492" alt="image" src="https://github.com/user-attachments/assets/4932df93-7579-43c1-8a9c-f034afcbcf46" />
</kbd>

The task will be launched in the background and you can monitor the Current status:

<kbd><img width="1980" height="392" alt="image" src="https://github.com/user-attachments/assets/58760937-8c00-4e8c-8387-a2c319256b57" /></kbd>


## 5. Output (Derivatives)

When the task is completed, the output will be available in the files.

<kbd><img width="2280" height="492" alt="image" src="https://github.com/user-attachments/assets/b6475b86-e543-450e-bd6e-9c911c474a15" /></kbd>

## 6. [[Visualization]]

CBRAIN provides the [Visualization](https://github.com/aces/cbrain/wiki/Visualization) capability without the need of downloading the file, either input or output with a simple and fast click.

You can also compare multiple files side by side by using the *Quality Control* feature.

* Select the files of your interest,
* Go to More,
* Click on Quality Control. 

You will visualize the two first files. To compare to the other files, you can simply click on  *Next File*  or *Previous File* to navigate through your file selection.

<kbd><img width="2283" height="392" alt="image" src="https://github.com/user-attachments/assets/efc3d331-9ff5-44d0-a6ab-984a4c206636" /></kbd>

<kbd><img width="2283" height="492" alt="image" src="https://github.com/user-attachments/assets/b90e2812-29df-4679-abb1-6c4aec839b23" />
<kbd/>



