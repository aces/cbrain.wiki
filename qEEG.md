Quantitative Electroencephalography ([qEEG](https://qeegsupport.com/what-is-qeeg-or-brain-mapping/)) is a procedure that processes the recorded EEG activity from a multi-electrode recording using a computer. This multi-channel EEG data is processed with various algorithms, such as the “Fourier” classically, or in more modern applications “Wavelet” analysis). The digital data is statistically analyzed, sometimes comparing values with “normative” database reference values. The processed EEG is commonly converted into color maps of brain functioning called “Brain maps”.

You can learn more about [What is a qEEG and how does it work](https://www.neuronic.online/blog/the-role-of-the-qeeg-in-personalized-photobiomodulation-therapy)

## 1. [[Create a project]]

## 2. [[Upload files]]

#### Select your input files

Please note the following prerequisites:
The qEEG tool has more limited input than the EEG tool. One is the [Neuronic](https://www.neuronic.online/blog/the-role-of-the-qeeg-in-personalized-photobiomodulation-therapy) PLG files (these are the ones that require the .INF file), and another one is a formatted TXT file (the structure of this file is specified in this [video](https://www.youtube.com/watch?v=2ljoZQktLos)). There is a third structure, which is a MATLAB file.

For this tutorial, we got the input file from [HarMNqEEG Github](https://github.com/tperezdevelopment/HarMNqEEG/tree/master/example_data/raw_data/MC0000003) page.

2. BIDS format validation 

Any new dataset has to be BIDS-compliant (see specifications at http://bids-specification.readthedocs.io/) and should be validated with tools provided by BIDS, such as the BIDS-validator available in CBRAIN.

3. The FreeSurfer License

DeepPrep uses FreeSurfer tools and thus requires a valid license.
To obtain a FreeSurfer license, simply register for free at https://surfer.nmr.mgh.harvard.edu/registration.html.

Full information can be found [HERE](https://deepprep.readthedocs.io/en/latest/index.html)

Once your file(s) is uploaded, please select from the Files list:

<kbd>![image](https://github.com/user-attachments/assets/a9f391f0-2e26-4df1-8970-37eb80f78837)
</kbd>

## 3. [[Launch Task]]

Process the Launch Task steps and select deepPrep tool:
 
<kbd>![image](https://github.com/user-attachments/assets/d0cadd61-81d2-49a9-af48-98b7ace84ef5)
</kbd>

## 4. Task parameters

Set up the task parameters according to your analysis

<kbd>![image](https://github.com/user-attachments/assets/246a732c-5e95-4367-89e8-3a1726ee1d7e)</kbd>

## 5. Output (Derivatives)

The outputs of DeepPrep have three categories:

* Anatomical derivatives: The anatomical images are preprocessed through motion correction, tissue segmentation, cortical surface reconstruction, volume and cortical surface registration, and etc.

* Functional derivatives: The functional images are preprocessed through motion correction, slice timing correction, susceptibility distortion correction, confounds estimation, and registration to both standard and non-standard spaces.

* Visual reports: For better visualization and understanding of the entire process, DeepPrep generates a visual report for each subject.

You can navigate in the tree directory by expanding each folder and visualize files without the need to download them by simply clicking on the link.

<kbd>![image](https://github.com/user-attachments/assets/5a195a37-8c58-478f-95c0-c560f3f1891e)
)</kbd>

<kbd>![image](https://github.com/user-attachments/assets/c289a4c5-d9ed-470e-9b69-393f4872576c)</kbd>

<kbd>![image](https://github.com/user-attachments/assets/03b95ab6-4c24-402e-afd5-8901aea288f4)</kbd>

