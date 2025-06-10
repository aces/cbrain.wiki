Quantitative Electroencephalography ([qEEG](https://qeegsupport.com/what-is-qeeg-or-brain-mapping/)) is a procedure that processes the recorded EEG activity from a multi-electrode recording using a computer. This multi-channel EEG data is processed with various algorithms, such as the “Fourier” classically, or in more modern applications “Wavelet” analysis). The digital data is statistically analyzed, sometimes comparing values with “normative” database reference values. The processed EEG is commonly converted into colour maps of brain functioning called “Brain maps”.

## 1. [[Create a project]]

## 2. [[Upload files]]

#### Select your input files

Please note the following prerequisites:

* Upload a dataset in an accepted format by the qEEGt, which can be done via the web-based interface or through a secure FTP server. Data should be compressed as a tar.gz file.

* There are three input file formats currently available: 
  1. The newly defined extension of the Brain Imaging Data Structure to handle EEG data (BIDS-EEG), 
  2. A specific for the [Neuronic](https://www.neuronic.online/blog/the-role-of-the-qeeg-in-personalized-photobiomodulation-therapy) PLG format (they require the .INF file) created by the Cuban Neuroscience Center 
  3. The third one is for an ASCII file in a specific formatted TXT file 

For this tutorial, we got the input file from [HarMNqEEG Github](https://github.com/tperezdevelopment/HarMNqEEG/tree/master/example_data/raw_data/MC0000003) page.
You can also get data from the [QEEGT-Toolbox GitHub ](https://github.com/CCC-members/QEEGT-Toolbox/tree/master/EEGexample) page.

Note: The input file extensions on GitHub are in capital. You will have to change the extension to lowercase to provide a proper input format.

Once your file(s) is uploaded, please select from the Files list:

<kbd>![image](https://github.com/user-attachments/assets/467a4d0c-0c7e-4181-b1a2-0c8595aebcce)</kbd>

## 3. [[Launch Task]]

Process the Launch Task steps, select the execution server and version of your choice and launch qEEG tool:
 
<kbd>![image](https://github.com/user-attachments/assets/1f9cd985-e29b-48ea-8688-27ee06e8f09a)</kbd>

## 4. Task parameters

Set up the task parameters according to your analysis

<kbd>![image](https://github.com/user-attachments/assets/6f174505-dc8f-4300-aeac-4bf43cdc7b89)</kbd>

<kbd>![image](https://github.com/user-attachments/assets/0c4f298d-3eaf-4c9e-87b9-26e7339673ef)</kbd>

<kbd>![image](https://github.com/user-attachments/assets/fc79c378-de4d-4f6e-9a02-9ebc66c796a7)</kbd>

## 5. Output

Once the task is completed, click on the output link:

<kbd>![image](https://github.com/user-attachments/assets/8c9b5663-d148-46de-acd9-00917fafc9ae)</kbd>

CBRAIN generates a File Collection output, which you will have to change to MOD Collection.
Please go to edit and change the TYPE to MOD Collection:

<kbd>![image](https://github.com/user-attachments/assets/bfa25594-7083-427e-afd9-58c73e59ba00)</kbd>
<kbd>![image](https://github.com/user-attachments/assets/349fe7b6-41f7-4bba-8f2c-5fff13edaf56)</kbd>

The results will be loaded in a tabbed display and show the results as 2D topographic maps or 3D tomographic images, depending on the data type.

The CBRAIN visualization tool opens a graphical user interface, in which all qEEGt results can be visualized:
Either raw or Z spectra at the sensors' space at each frequency, synchronized with the corresponding 3D tomographic maps at the sources, for the narrow band model (high resolution spectral model).

<kbd>![image](https://github.com/user-attachments/assets/0b5c191b-33ed-49db-8ae1-058a8ba13bfc)</kbd>

<kbd></kbd>

<kbd></kbd>

Learn more about [A Quantitative EEG Toolbox for the MNI Neuroinformatics Ecosystem: Normative SPM of EEG Source Spectra](https://www.frontiersin.org/journals/neuroinformatics/articles/10.3389/fninf.2020.00033/full#supplementary-material) and the benefit of its integration in CBRAIN.

