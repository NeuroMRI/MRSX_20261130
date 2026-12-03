# MRSX Manual V1\.0

# 1\. Development Background and Purpose

## 1\.1 Why this software was developed

Functional magnetic resonance spectroscopy \(fMRS\) is a unique tool for exploring dynamic neurochemical changes in the brain, enabling non\-invasive monitoring of fluctuations in metabolites such as γ\-aminobutyric acid \(GABA\) and glutamate \(Glu\) during cognitive or motor tasks\. Although MRS analysis software and platforms have been widely developed, and MRI manufacturers generally provide basic functions such as spectral visualization and metabolite quantification, there remains a lack of user\-friendly platforms for fMRS that can deeply integrate with task experimental paradigms, limiting the broader adoption of fMRS research\. To address this issue, we developed MRSX, a quantitative analysis platform for functional magnetic resonance spectroscopy\. It is a lightweight Python\-based tool that mainly integrates the core functions of LCModel, unifies the data file architecture, and supports batch preprocessing, quantification, and visualization of both MRS and fMRS data\. In addition, the platform simplifies user input parameters and allows users to directly specify task paradigm information, such as block design and sliding window design, while displaying their dynamic change results, thereby lowering the barrier to fMRS analysis for research users\.

## 1\.2 Key Features

- **Integrates MRS/fMRS data organization, LCModel analysis, result reading, and visualization into a closed\-loop workflow**
The traditional LCModel workflow is typically fragmented: data conversion, control file preparation, running fitting, reading table/coord files, organizing results, and plotting analysis often require multiple scripts or manual steps\. The innovation of MRSX lies in platformizing and interfacing these steps, lowering the barrier to use\.

- **Unified file architecture and one\-click data organization, more friendly for batch studies**
MRS/fMRS data often suffers from messy paths, inconsistent output formats, and difficulties in subsequent statistics\. MRSX can automatically organize input, output, and intermediate results, and form a standard directory structure, which is a valuable engineering innovation for multi\-subject, multi\-session, and multi\-condition analysis\.

- **Simultaneously supports conventional MRS and single\-voxel fMRS, with comprehensive fMRS mode coverage**
MRSX supports three fMRS analysis modes: block, event, and dynamic sliding window, unifying fMRS analysis under different experimental designs into a single interface, primarily targeting fMRS application scenarios\.

- **Visualization of dynamic metabolite changes is an important application feature**
The core of fMRS is not just obtaining a single concentration value, but observing changes in metabolites with task states, events, or time windows\. MRSX can directly display changes in metabolite content under different states/windows, significantly improving the efficiency of result interpretation\.

- **Improved readability of LCModel results**
As the "gold standard" platform for MRS analysis, LCModel itself is reliable but its output is not user\-friendly\. MRSX reorganizes and displays core results, including fitted spectra, metabolite spectra, concentrations, FWHM, S/N, shift, etc\., through a GUI, enhancing its usability\.

# 2\. Input Data and Processing Workflow

## 2\.1 Input Structure

<p align="center"><img src="figs/Fig1.png" alt="Fig1.png" style="width: 66.67%; height: auto;" /></p>


**Notes on the input structure**

1. If fMRS analysis is required, raw files must be present in the **MRS\_Raw** directory\.

2. If there is only one run or session, the session\-level directory \("SN"\) is omitted\. A session is defined as multiple scans of the same MRS sequence, or scans of multiple MRS sequences, acquired from the same subject during a single experiment\.

3. Structural images \(3D T1W or 2D T2\) are used for anatomical localization\. Currently, only axially acquired structural scans can be recognized\. If T1 data are available, T1W will be used by default\. If T2 is used for localization instead, remove all T1\-related data\.

4. Data archived from United Imaging \(UIH\) scanners can be converted to this format using the software's Sort function\. Refer to Section 3\.2\.1 below for detailed instructions\.

# 3\. Interface and Functional Components

> For each component, describe the corresponding interface area together with its functionality: layout overview, what it does, how to operate it and its inputs
> 
> 

## 3\.1 Main Interface Design

<p align="center"><img src="figs/image%2020.png" alt="image 20.png" style="width: 66.67%; height: auto;" /></p>

## 3\.2 Data Input and Parameter Control Panel \(Left Sidebar\)

**Layout:** Vertically arranged, divided into four areas from top to bottom — folder path input area, analysis parameter area, sliding window and Block information area, and execution button \& log area\.

**Function:** Serves as the user's "cockpit", responsible for specifying all input data paths, selecting analysis types and nuclei, setting time window parameters, and triggering the analysis workflow\.

### 3\.2\.1 Data Path Configuration and One\-Click Standard Data Format Organization \(Sort\)

- **Data path configuration:** Use the `Browse` buttons to specify the DICOM Folder, Raw Data Folder, Project Folder, and Basis file paths respectively, or directly enter the corresponding absolute paths into the text boxes\. Among them, the Project Folder is required\. If the data already meets the standard input format, the DICOM Folder and Raw Data Folder can be left empty\.

The Basis file is optional\. If the user does not specify a basis file, the platform will find the corresponding default basis file based on the read Echo time, B0, and sequence type\.

- **One\-click standard data format organization \(****`Sort`****\):** If the data is in archive format, you can use the DICOM Folder and Raw Data Folder inputs and then run **Sort**\. A folder named "MRS\_Sort" will be generated in the same level as the DICOM Folder and Raw Data Folder, and its internal file structure will be the software's standard input data structure\. At the same time, the complete path after Sort will be automatically filled into the Project Folder text box\.

- **Sort input data examples**

    - **Example of DICOM archive data directory structure \(expanded layer by layer from top level to scan sequences\):**

<div style="display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-start;">
  <img src="figs/image%2011.png" alt="image 11.png" style="width: calc((100% - 24px) / 3); height: auto;" />
  <img src="figs/image%2012.png" alt="image 12.png" style="width: calc((100% - 24px) / 3); height: auto;" />
  <img src="figs/image%209.png" alt="image 9.png" style="width: calc((100% - 24px) / 3); height: auto;" />
</div>

- **Raw Data directory structure example:**

<p align="center"><img src="figs/image%203.png" alt="image 3.png" style="width: 66.67%; height: auto;" /></p>


- **Key points of Sort operation:** After running, the newly generated folder path will appear in the Project Folder field on the interface, as shown below:

    - Enter Dcm and Rawdata paths:

<p align="center"><img src="figs/image%2015.png" alt="image 15.png" style="width: 66.67%; height: auto;" /></p>

- After confirming the paths, click the **Sort** button

<p align="center"><img src="figs/image%2027.png" alt="image 27.png" style="width: 66.67%; height: auto;" /></p>

- **Sort output data example:**

<p align="center"><img src="figs/image%208.png" alt="image 8.png" style="width: 66.67%; height: auto;" /></p>

Among them, `Subject_Session_Map.csv` records the mapping relationship between the current data structure and the archived data, making it easy for users to check whether the data organization results are correct\. The specific content is shown in the example below:

<p align="center"><img src="figs/image%203.jpg" alt="image 3.jpg" style="width: 66.67%; height: auto;" /></p>

### 3\.2\.2 Analysis Parameter Selection

- **Analysis Type:** Select the analysis mode through the drop\-down menu, such as fMRS or MRS\. fMRS is used to analyze dynamically changing metabolite concentrations, while MRS only analyzes metabolite concentrations in the current acquisition, which is static — that is, conventional MRS analysis, directly based on Dcm data analysis\.

- **Nucleus\-X:** Select the type of nucleus through the drop\-down menu, such as ¹H or ³¹P\. Currently only ¹H is supported, and ³¹P analysis will be included later\.

- **Subject:** This is automatically obtained by traversing the input data path\. By default, it will be the first session of the first subject \(if sessions exist\)\. All subjects will be processed, and this option is only used to display which subject and which session's results on the right side after processing\.

<div style="display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-start;">
  <img src="figs/image%2033.png" alt="image 33.png" style="width: calc((100% - 24px) / 3); height: auto;" />
  <img src="figs/image%202.png" alt="image 2.png" style="width: calc((100% - 24px) / 3); height: auto;" />
  <img src="figs/image%2022.png" alt="image 22.png" style="width: calc((100% - 24px) / 3); height: auto;" />
</div>

### 3\.2\.3 Sliding Window Parameter Settings


- **Sliding Window:** Set three time parameters Del\(s\) / Len\(s\) / Step\(s\), in seconds, used for fixed\-time\-length and step block design and dynamic sliding window parameters\. Among them, Del\(s\) is the number of seconds to delete from the beginning, Len\(s\) is the window length time, and Step\(s\) is the step time\. These times are all integer multiples of TR\.

<p align="center"><img src="figs/image%2016.png" alt="image 16.png" style="width: 66.67%; height: auto;" /></p>

- **User\-defined experimental paradigm input:** Select different paradigm definition files through the drop\-down menu, such as `BlockInfo` or `TrialLabel`, and enter the absolute path of the corresponding file in the text box behind\. You can use the blue button `...` to select the file\. Currently supported file formats are xlsx, csv, and txt\.

<p align="center"><img src="figs/image%2032.png" alt="image 32.png" style="width: 66.67%; height: auto;" /></p>

- `BlockInfo`: Refer to the template in the table below\. The headers are State and Duration\. State represents the stimulation type or state, and Duration represents the duration of the corresponding stimulation type, in seconds\.

|**State**|**Duration**|
|---|---|
|STIM1|8|
|STIM2|8|
|REST|8|
|\.\.\.|\.\.\.|

- `TrialLabel`: Refer to the template in the table below\. The headers are Index and State\. Index represents the time point sequence number, and State represents the stimulation type or state corresponding to each trial\. If you need to delete certain time points or bad points, you can leave the State of the corresponding time point empty\.

|**Index**|**State**|
|---|---|
|1|STIM1|
|2|STIM1|
|3|STIM1|
|4|STIM1|
|7|STIM2|
|8|STIM2|
|9|STIM2|
|10|STIM2|
|13|REST|
|14|REST|
|15|REST|
|16|REST|
|\.\.\.|\.\.\.|

**Mutual exclusion between sliding window parameter settings and analysis modes**

1. If the analysis mode is MRS, the entire **sliding window parameter settings** section will be grayed out and cannot be entered\.

2. If the custom input experimental paradigm information table BlockInfo is selected, Len\(s\) / Step\(s\) are unavailable; Del\(s\) can still be entered, and user customization takes first priority\.

3. If TrialLabel input is selected, Del\(s\) / Len\(s\) / Step\(s\) are all grayed out and cannot be entered, and user customization takes first priority\.

### 3\.2\.4 Historical Data Review and Current Data Analysis Execution

- **Review:** Click `Review` to view existing analysis results under the current Project folder\.

- **Run:** Click `Run` to analyze the current data\.

*Note: Both operations require the Project folder to be non\-empty; otherwise, a warning will pop up\.*

### 3\.2\.5 Run Log Viewing

- The Log area at the bottom displays real\-time running status and error messages\.



## 3\.3 Image and Spectrum Visualization Panel \(Middle Panel\)

**Layout:** Two areas — the upper area contains three anatomical structural images \(axial/sagittal/coronal\), each with a slice slider below; the lower area is the Spectral Display region, containing Fitted Spectrum and Metabolite Spectra plots\.

**Function:** Provides anatomical localization visualization of the MRS voxel, as well as interactive viewing of fitted spectra, individual metabolite spectra, and dynamic concentration changes\. Supports image export\.

### 3\.3\.1 Anatomical Localization Area Navigation

- The three **MRI for anatomical localization** views at the top allow switching between axial, coronal, and sagittal slices through sliders or by modifying the slice index values\. The upper and lower values of the vertical colorbar on the right can adjust the contrast of the slices\.

- By default, the center position of the MRS localization box is displayed\.

<p align="center"><img src="figs/image%2024.png" alt="image 24.png" style="width: 66.67%; height: auto;" /></p>

*Note: This image cannot be exported and is for display only\. The specific mask file is generated as a dcm file in the results folder and can be obtained there\.*

### 3\.3\.2 Spectrum Display

<p align="center"><img src="figs/image%2026.png" alt="image 26.png" style="width: 66.67%; height: auto;" /></p>

- There are two drop\-down boxes on the right side of **Spectral Display**\. The Window drop\-down switches the displayed window, stimulation type, or state; the Type drop\-down switches to display different data types\. For example, MEGA\-PRESS acquisition has both DIFF and OFF spectra, while SVS\-PRESS has only one DATA spectrum\.

<div style="display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-start;">
  <img src="figs/image%207.png" alt="image 7.png" style="width: calc((100% - 12px) / 2); height: auto;" />
  <img src="figs/image.png" alt="image.png" style="width: calc((100% - 12px) / 2); height: auto;" />
</div>

### 3\.3\.3 Fitted Spectrum Viewing and Export

- The **Fitted Spectrum** plot displays the fitting results, with FWHM, S/N, and Shift quality indicators labeled in the upper right corner\. You can click **Export Image** to export\.

<p align="center"><img src="figs/image%204.png" alt="image 4.png" style="width: 66.67%; height: auto;" /></p>

### 3\.3\.4 Metabolite Spectrum Viewing and Export

- The **Metabolite Spectra** plot allows selecting specific metabolites for viewing and dynamic changes in metabolite concentrations\. **Sync Y** determines whether the metabolite spectrum shares the same y\-axis coordinates as the fitted spectrum; **Sync Y is enabled by default**\. **Export Image** supports exporting the current image\.

- **Switch Display Mode:** Click the drop\-down to select the display mode, and select the metabolite type on the right\.

<div style="display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-start;">
  <img src="figs/image%2019.png" alt="image 19.png" style="width: calc((100% - 12px) / 2); height: auto;" />
  <img src="figs/image%206.png" alt="image 6.png" style="width: calc((100% - 12px) / 2); height: auto;" />
</div>

**Metabolite Spectra**

<p align="center"><img src="figs/image%2029.png" alt="image 29.png" style="width: 66.67%; height: auto;" /></p>

**Residuals:** The difference between the fitted spectrum and the actual spectrum\.

<p align="center"><img src="figs/image%2023.png" alt="image 23.png" style="width: 66.67%; height: auto;" /></p>

**Dynamic quantification:** Dynamic changes in absolute metabolite concentrations across different windows\.

<p align="center"><img src="figs/image%2031.png" alt="image 31.png" style="width: 66.67%; height: auto;" /></p>

**Dynamic ratio:** Dynamic changes in relative metabolite concentrations across different windows\.

<p align="center"><img src="figs/image%2013.png" alt="image 13.png" style="width: 66.67%; height: auto;" /></p>

**Dynamic quantification \(Multi\-sessions\):** Concatenates results from multiple sessions\.

<p align="center"><img src="figs/image%2017.png" alt="image 17.png" style="width: 66.67%; height: auto;" /></p>

**Dynamic ratio \(Multi\-sessions\):**

<p align="center"><img src="figs/image%2018.png" alt="image 18.png" style="width: 66.67%; height: auto;" /></p>

## 3\.4 Quantitative Results Output Panel \(Right Sidebar\)

**Layout:** Two areas — the upper area is the Quantification Results table, and the lower area is the Correlation Matrix heatmap\.

**Function:** Displays quantitative concentrations and relative ratios of each metabolite in table form, and shows correlation relationships between metabolites in a correlation matrix\. Both support export\.

<p align="center"><img src="figs/image%2014.png" alt="image 14.png" style="width: 66.67%; height: auto;" /></p>

<p align="center"><img src="figs/image%2010.png" alt="image 10.png" style="width: 66.67%; height: auto;" /></p>

### 3\.4\.1 Quantitative Results Table

- The **Quantification Results** table contains four columns: Metabolite \(metabolite name\), Conc\. \(mM\) \(absolute concentration\), /Cr\+PCr \(ratio relative to creatine\+PCr\), and %SD \(standard deviation percentage\)\. All data correspond to LCModel output, but metabolites with %SD of 999 have been removed\. Among them, clicking the /Cr\+PCr relative ratio column allows the user to freely select the reference metabolite\.

<p align="center"><img src="figs/image%2030.png" alt="image 30.png" style="width: 66.67%; height: auto;" /></p>

### 3\.4\.2 Correlation Matrix Viewing and Export

- The **Correlation Matrix** area can switch between absolute value/original value display through the **Abs** button, and click **Export Image** to export the matrix plot\. This data comes from the dump file generated by LCModel, representing the correlation between the spectral peaks of each metabolite\. For specific meanings, please refer to the LCModel manual\.

# 4\. Result Output Description

## 4\.1 Output types and formats

- After the run is completed, a new Result folder will be generated inside the Project Folder, containing the results\. The main purpose is to parse LCModel output results and store them in more user\-readable tables, making it convenient for users to obtain result data\.

<p align="center"><img src="figs/image%2028.png" alt="image 28.png" style="width: 66.67%; height: auto;" /></p>

- **Output result file structure**

```Markdown
Result 
    │
    ├── Sub_1/                    
    │   ├── S1/                      
    │   │   ├── STIM1/                       
    │   │   │   └── DataType_Spectrum_STIM1.xlsx
    │   │   │   └── DataType_MetaboliteSpectra_STIM1.xlsx
    │   │   │   └── DataType_Quantification_STIM1.xlsx
    │   │   │   └── DataType_CorrelationMatrix_STIM1.xlsx        
    │   │   ├── REST/
    │   │   │   └── DataType_Spectrum_REST.xlsx
    │   │   │   └── DataType_MetaboliteSpectra_REST.xlsx
    │   │   │   └── DataType_Quantification_REST.xlsx
    │   │   │   └── DataType_CorrelationMatrix_REST.xlsx 
    │   │   ├── mask/
    │   │   │   └── 000000001.dcm
    │   │   │   └── 000000002.dcm
    │   │   │   └── ...
    │   │   └── ...
    │   ├── S2/                    
    │   │   ├── STIM1/                       
    │   │   │   └── DataType_Spectrum_STIM1.xlsx
    │   │   │   └── DataType_MetaboliteSpectra_STIM1.xlsx
    │   │   │   └── DataType_Quantification_STIM1.xlsx
    │   │   │   └── DataType_CorrelationMatrix_STIM1.xlsx        
    │   │   ├── REST/
    │   │   │   └── DataType_Spectrum_REST.xlsx
    │   │   │   └── DataType_MetaboliteSpectra_REST.xlsx
    │   │   │   └── DataType_Quantification_REST.xlsx
    │   │   │   └── DataType_CorrelationMatrix_REST.xlsx 
    │   │   ├── mask/
    │   │   │   └── 000000001.dcm
    │   │   │   └── 000000002.dcm
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    │
    ├── Sub_2/                    
    │   ├── S1/                      
    │   │   ├── STIM1/                   
    │   │   └── ...
    │   └── ...
    └── ...
    ...    

```

- **DataType\_Spectrum\_XXX\.xlsx:** Raw data of fitted spectrum coordinates output by LCModel, which users can use for other subsequent analysis or visualization\. The data has four columns, each representing different meanings, as shown below:

    - ppm: x\-axis coordinate

    - raw: y\-axis coordinate of the raw data spectrum

    - fitted: y\-axis coordinate of the fitted spectrum

    - baseline: y\-axis coordinate of the baseline

<p align="center"><img src="figs/image%2021.png" alt="image 21.png" style="width: 66.67%; height: auto;" /></p>

- **DataType\_MetaboliteSpectra\_XXX\.xlsx:** Spectrum coordinates corresponding to each metabolite\. If there are N metabolites, the table has N\+1 columns, as shown below:

    - First column ppm: x\-axis coordinate

    - Columns 2 to N\+1: y\-axis coordinates of spectra corresponding to different metabolites

<p align="center"><img src="figs/image%205.png" alt="image 5.png" style="width: 66.67%; height: auto;" /></p>

- **DataType\_Quantification\_XXX\.xlsx:** Stores the metabolite quantitative analysis result table, corresponding to the **Quantification Results** table on the UI interface\.

<p align="center"><img src="figs/image%2025.png" alt="image 25.png" style="width: 66.67%; height: auto;" /></p>

- **DataType\_CorrelationMatrix\_XXX\.xlsx:** Saves the correlation matrix, corresponding to the **Correlation Matrix** on the UI interface\.

<p align="center"><img src="figs/image%201.png" alt="image 1.png" style="width: 66.67%; height: auto;" /></p>

**Additional Notes**

1. The output result structure is consistent with the input data structure at the subject level and session level\.

2. If it is MRS analysis mode, there will be no STIM level, and all results will be generated directly under the subject/session level\.

3. If it is fMRS analysis mode, calculated through window length and step, the STIM level will be arranged as Win\_1, Win\_2, \.\.\. according to the number of windows\.

4. mask is used to store the mask data of the localization box relative to the anatomical image\. It can be converted from dcm to nii for subsequent calculations such as brain tissue volume mapping\.

5. "DataType" represents different data types, such as OFF, DIFF, DATA, etc\.

6. "\_XXX" generally represents different stimulation types or state types, corresponding to the content of the input BlockInfo or TrialLabel files, or the numbers of different windows\.

7. Other results: In addition to the above four tables, considering code reusability, the original LCModel result files are also stored, which can be used for quick reading for the `Review` function\.

