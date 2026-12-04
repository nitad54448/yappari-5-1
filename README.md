# YAPPARI (Legacy Desktop — v5.1.86)

*Final desktop release: May 26, 2026 (v5.1.86)*

> [!IMPORTANT]
> **A newer, improved version of YAPPARI is now available in your browser!**
> This Windows/LabVIEW desktop version (`5.1.x`) is **no longer actively developed**. We strongly recommend using **Yappari JS**, which includes new improvements and runs directly in any modern browser on Windows, macOS, and Linux — **no installation or LabVIEW runtime required**:
> - **[Launch Yappari Web App directly](https://nitad54448.github.io/yappari_js/index.html)**
> - **[View the Yappari JS repository & documentation](https://github.com/nitad54448/yappari_js)**

---

**YAPPARI** stands for *Yet Another Program for Analysis and Research in Impedance*. If you use Yappari in academic work, please cite:

> N. Dragoe, *Materials Lab*, 2024, **3**, 230031 — <https://doi.org/10.54227/mlab.20230031>

<details>
  <summary>BibTeX citation</summary>

```bibtex
@article{Dragoe2024Yappari,
  author  = {Dragoe, Nita},
  title   = {YAPPARI: Yet Another Program for Analysis and Research in Impedance},
  journal = {Materials Lab},
  year    = {2024},
  volume  = {3},
  pages   = {230031},
  doi     = {10.54227/mlab.20230031}
}
```
</details>

The models, equations, and tutorials for this desktop release can be found in the [help](help) folder. Some screenshots in the PDF tutorials may differ slightly as the UI evolved over the years, but the underlying ideas and functions remain the same.

<details>
  <summary>About this program</summary>

## Program Overview

### Main functions
This program specializes in impedance spectroscopy analysis, offering:
- Non-linear parametric fitting (single/multiple datasets)
- Distribution of Relaxation Times (DRT) analysis
- Hilbert transform (Z-HIT) calculations
- Spectra simulations
- Additional mathematical operations such as spline interpolation, smoothing, upscaling, and averaging

### Version Information

| Version | Platform | Status | Recommendation |
| :--- | :--- | :--- | :--- |
| **[Yappari JS](https://github.com/nitad54448/yappari_js)** | Web Browser (Windows, macOS, Linux) | Actively developed & improved | **Recommended for all users** ([Launch web app](https://nitad54448.github.io/yappari_js/index.html)) |
| **Yappari 5.1.86** *(this repository)* | Windows 10/11 (LabVIEW 2023) | Maintenance ended (May 2026) | Legacy desktop workflows (handles thousands of datasets) |
| **Yappari 4.2** | Windows | Obsolete | No longer maintained or supported (single dataset only) |

### Technical Resources
- Theoretical background and circuit equations are available in [help/theory.md](help/theory.md).
- Full reference documentation for Yappari 5.1 is maintained on this page.

</details>

<details>
  <summary>Note to users</summary>

## Program Terms and Support Policy

### Disclaimer
This program is provided "as is" without any warranties or guarantees of any kind. It is released under the CC-BY-NC-ND 4.0 license.

### Support Policy
 Desktop version `5.1.86` is the final LabVIEW release and is no longer developed. For active development and improvements, please use **[Yappari JS](https://github.com/nitad54448/yappari_js)**.

#### Getting Help for Legacy 5.1.x
1. **Primary Resource:** Read this documentation and the files in [help](help) thoroughly first.
2. **Discussions Forum:**
   - Email inquiries about Yappari will not receive responses.
   - Any discussion or bug report must go through the repository's **Discussions** section (`Read documentation → Think → Post if necessary`).

### Alternative Solutions
Many commercial and free impedance analysis packages exist. You are encouraged to use the new **[browser version of Yappari](https://nitad54448.github.io/yappari_js/index.html)** or explore other tools if this legacy desktop version does not meet your requirements.

</details>

<details>
  <summary>Tutorials</summary>

![Quickstart](help/images/yappari_quick_start.gif)

- [A quick start](help/A_quick_start.pdf)
- [Basic introduction](help/tutorial_YAPPARI_5_1.pdf)
- [Fit multiple datasets](help/fit_multiple.pdf)
- [Simulate and DRT](help/Simulate_and_drt.pdf)
- [Another general tutorial](help/another_tutorial_yappari_24_jan_2024.pdf)
- [Tweak Nyquist plots](help/tutorial_tweak_Nyquist.pdf)

</details>

<details>
  <summary>Changes</summary>

## Changes
- **May 26, 2026:** Corrected an error in the estimation of the Standard Error calculations, reported by **tangriz**, see Discussions. Release 5.1.86.
- **May 09, 2026:** Corrected an error in the 3D plot that existed in the previous version. Release 5.1.85.
- **March 18, 2026:** Cosmetic changes to UI; the plots were not always properly redrawn. Release 5.1.84. If the UI is working fine in the 5.1.83 version, keep that one.
- **July 26, 2025:** Minor cosmetics in window size to fit common screens. Release 5.1.83.2.
- **July 1, 2025:** Minor cosmetics in `DRT_search` graphics. Release 5.1.83.1.
- **June 22, 2025:** A new UI with scalable graphics. Release 5.1.83.
- **March 14, 2025:** A new export function from the graphs is implemented. Release 5.1.82.5.
- **March 06, 2025:** Export function from the graphs does not work properly; disabled for now. Release 5.1.82.4.
- **November 20, 2024:** Cosmetics and some minor improvements in speed. Release 5.1.82.3.
- **November 7, 2024:** Cosmetics. Adapted the sizes of objects and fonts. The program can be used at resolutions from 1280x1080 to 3440x1440. Release 5.1.82.2.
- **Oct 27, 2024:** In the case of constrained fit, when editing the parameters, only values within limits will be accepted. Release 5.1.82.1 (updated Nov 3, 2024: changed some code to inlining with pre-allocation clones, fitting is now faster).
- **Oct 25, 2024:** When editing an electrical circuit, the values of the elements that are not affected are maintained. In former versions, when the circuit was edited, all parameters were initialized to default values. Release 5.1.82.
- **Oct 12, 2024:** For some screen resolutions the message boxes appeared strange. Now the size of the boxes can be changed. In case of problems (such as size too small) use release 5.1.81.3.
- **July 7, 2024:** Changed some routines to "clone in memory". Should be a little faster than previous version. Release 5.1.81.3.
- **May 7, 2024:** Cosmetics on message boxes. Release 5.1.81.2.
- **May 4, 2024:** Annotations on multiple plots at the same time. Release 5.1.81.1.
- **May 3, 2024:** Notes can be added to Nyquist plots. Changed the structure of `_yappari_configuration.xml` file. Release 5.1.81.
- **April 28, 2024:** Added `|Z|^2` as weighting scheme. The weighted and reduced chi^2 parameters are now reported. The structure of the XML project file has changed. Release 5.1.80.
- **April 28, 2024:** The reduced chi^2 parameter is now reported instead of chi^2. Release 5.1.79.3.
- **April 26, 2024:** The weight factor can be selected on the Parameters page. Release 5.1.79.2.
- **April 26, 2024:** Changed the auto-zoom behavior on Nyquist plot; it can be disabled. Release 5.1.79.1.
- **April 25, 2024:** Added a Nelder-Mead optimization method. Changed the weighting factor for the minimization process to `1/abs(Z)`. Configuration and XML project files have new entries, therefore old project files cannot be read with this version and later. Release 5.1.79.
- **April 6, 2024:** Dynamically enable or disable options in the menus. Release 5.1.78.
- **April 4, 2024:** More cosmetics. Release 5.1.77.
- **April 2, 2024:** Cosmetics. Release 5.1.76.
- **March 31, 2024:** Added a Global fit function. Grouped Advanced commands in a list. Release 5.1.75.
- **March 29, 2024:** Added a "Mask" function to disable plotting of spurious points (these points will not be used in the fit). Release 5.1.74.1. (**Major upgrade, corrected a bug in XML files**)
- **February 19, 2024:** Custom data format is now defined with XML files. Configuration file is saved and read from `/config`. Default parameters and limits of the circuits can be changed by editing the `/config/*.xml` files or by using an additional command. Release 5.1.71.1.
- **February 14, 2024:** Project files (all data, parameters, models) can be saved to or read from XML files. Release 5.1.71.
- **February 10, 2024:** Order of datasets can be changed by drag and drop. Release 5.1.70.6.
- **February 7, 2024:** Corrected an error in the "Report" function. Release 5.1.70.5.
- **February 4, 2024:** Changed the name of a function to `drt_explore`. Added a confirmation window to prevent accidental erase of datasets. Compiled on Windows 11 (also works on Windows 10). Release 5.1.70.4.
- **December 21, 2023:** Added a multiplication factor for converting Ohm to Ohm·cm or Ohm·cm^2. Release 5.1.70.2.
- **September 20, 2023:** Fisk algorithm improvement; stop fitting if the changes in the solution are less than 0.25% of the norm of the vector `u(k)`. Release 5.1.70.1.
- **September 19, 2023:** Changes in the Advanced commands (`drt_search`, `drt_explore`). Gold and Fisk DRT calculations are now included in the Action menu. Release 5.1.70.
- **September 14, 2023:** Minor changes in Advanced commands. Release 5.1.69.3.
- **September 13, 2023:** Added a Gold optimization algorithm for DRT calculations. Tikhonov regularization parameter can be optimized based on the mean square error between experimental and reconstructed impedance. Release 5.1.69.2.
- **September 12, 2023:** Calculating re-im cross-validation parameters. Release 5.1.69.1.
- **September 11, 2023:** Memory optimizations for large arrays. Release 5.1.69.
- **September 1, 2023:** Added the command `explore_lambda` (plots all DRT calculations for a range of lambda and allows saving all data).
- **August 30, 2023:** Added a config file; you can edit it to start with your own defaults. Removed HDF5 file reading due to DLL linking conflicts with Python HDF5 DLLs on some systems. Release 5.1.68.3.
- **August 29, 2023:** Existing parameters are copied to the new datasets for Smooth and Spline functions. Release 5.1.68.3.
- **August 28, 2023:** More efficient 3D Plots. Active datasets can be removed with the `Delete` key. Corrected an error in labeling Z-Hit datasets. Release tag 5.1.68.2.
- **August 26, 2023:** Changed the editing of parameters. Release tag 5.1.68.1.
- **August 25, 2023:** For simple RC circuits, values are estimated directly from the DRT plots (see Tips and Documentation in the DRT graph). Added a 2-Zarcs element. Release 5.1.68.
- **August 23, 2023:** Changed the way *Max plots* is used. Previously, the first *Max plots* datasets were plotted; now the active datasets are decimated to *Max plots*.
- **August 22, 2023:** Added the function `DRT search` lambda in the main Action menu.
- **August 21, 2023:** Added a cursor on the lambda graph; it can be dragged to modify the value proposed by the program (see `search_lambda` in Advanced commands).
- **August 20, 2023:** Show the criteria used in "Search lambda" procedure in a graph. Changed the way data are saved.
- **August 19, 2023:** Changed the Report procedure. Added a simulate spectrum function. Release 5.1.67.4.
- **August 18, 2023:** Updated the documentation and files.
- **August 17, 2023:** Added a spline interpolation function in "Developer commands", can upscale in log-spaced frequency. Moved to version 5-1-65 as a new release.
- **August 16, 2023:** Added a "Max plots" parameter on the Parameters panel.
- **August 15, 2023:** DRT: plot only the first active dataset.
- **August 14, 2023:** The NNLS method for DRT was changed to that of Altenbach. This version is much faster in DRT calculations.
- **August 12, 2023:** Implemented a full DRT calculation for one or more datasets (with a Tikhonov-type constrained non-negative least-squares procedure; see documentation for references). Added the possibility to change the X-scale in the DRT graph. Added a debug/developer command to test things.
- **August 10, 2023:** Cosmetics; DRT graph changed as a function of 1/&omega;.
- **August 9, 2023:** Added DRT (Distribution of Relaxation Times) calculation with unconstrained Tikhonov parameterization. The Help command now directs to this page. Corrected an error in naming Z-Hit transformed files. (**Major upgrade**)
- **August 7, 2023:** Change in error management in the fit process.
- **August 6, 2023:** Small cosmetic changes, main font is user system 15pt. Experimental points can now be removed from Nyquist, Zr, Zi, and ln R plots.
- **August 4, 2023:** Can copy parameters (clone) to active datasets. The number of iterations and stop limit are now adjustable parameters.
- **August 2, 2023:** Read impedance data from HDF5 data files. Points can now be deleted from the Nyquist plot (see the Action menu).
- **August 1, 2023:** Added an indication of the fitting progress.
- **July 31, 2023:** Increased the number of iterations to 10000 and decreased the limit step; fixed an error that appeared when plotting more than 20 datasets.
- **July 29, 2023:** Added the possibility to select which column to read if data files have more columns or if frequency is not in the first column.
- **July 28, 2023:** Added the possibility to read custom definition files.
- **July 16, 2023:** After loading a datafile, the first dataset is selected automatically.
- **July 15, 2023:** The user can select the separator used for MFLI CSV and 3-column files. The same separator (space, comma, or TAB) will be used for saving files.
- **July 14, 2023:** Added user-selected boundaries for TRDL and constrained LM fit.
- **June 12, 2023:** Added a fourth term in the Z-Hit calculations (the one with `pi^7 / 604800`).
- **June 10, 2023:** Added Z-Hit calculation.

</details>

<details>
  <summary>Author</summary>

## Author
This program can be used freely and distributed according to **CC-BY-NC-ND 4.0**.
It was written in LabVIEW 2023 (National Instruments) and includes the JKI toolkits for LabVIEW, © 2023, JKI and NI. All rights reserved.

For questions or comments see **Note to users** above.

**Nita DRAGOE**, Université Paris-Saclay, ICMMO/SP2M, 91400 Orsay, France

</details>

# やっぱり

<details>
  <summary>Index (Legacy v5.1 Manual)</summary>

<!-- TOC start -->
- [How to install](#how-to-install)
- [Get started](#get-started)
   * [Read data](#read-data)
      + [3 columns](#3-columns)
      + [MFLI, csv](#mfli-csv)
      + [MFLI, Zview txt](#mfli-zview-txt)
      + [Versa Studio par](#versa-studio-par)
      + [Z-MFLI](#z-mfli)
      + [Custom](#custom)
      + [Read project, xml](#read-project-xml)
   * [Action](#action)
      + [Mask points active datasets](#mask-points-active-datasets)
      + [Unmask active datasets](#unmask-active-datasets)
      + [Delete points active datasets](#delete-points-active-datasets)
      + [Delete active datasets](#delete-active-datasets)
      + [Apply correction to active](#apply-correction-to-active)
      + [Simulate spectrum](#simulate-spectrum)
      + [Z-Hit active datasets](#z-hit-active-datasets)
      + [DRT active datasets](#drt-active-datasets)
      + [DRT search](#drt-search)
      + [Clone the parameters to all](#clone-the-parameters-to-all)
      + [Clone the parameters to active](#clone-the-parameters-to-active)
      + [Report active datasets](#report-active-datasets)
      + [Save active parameters](#save-active-parameters)
      + [Save data](#save-data)
      + [Save project, xml](#save-project-xml)
      + [Help](#help)
      + [Exit](#exit)
   * [Advanced](#advanced)
   * [Panels](#panels)
      + [Zr, -Zi](#zr--zi)
      + [Zr, Zi, ln R, theta](#zr-zi-ln-r-theta)
      + [3D plot](#3d-plot)
      + [Model](#model)
      + [Elements](#elements)
      + [Create a model](#create-a-model)
   * [Parameters](#parameters)
      + [Datafile separator](#datafile-separator)
      + [Fit method](#fit-method)
      + [Weight](#weight)
      + [Fit termination](#fit-termination)
      + [Simulation limits](#simulation-limits)
      + [Decimate / Max plots](#decimate--max-plots)
      + [DRT](#drt)
   * [About](#about)
   * [Datasets](#datasets)
   * [Fit selected](#fit-selected)
<!-- TOC end -->

</details>

# How to install

> [!TIP]
> **Prefer zero installation?** Use the new **[Yappari JS Web App](https://nitad54448.github.io/yappari_js/index.html)** directly in your browser (see the **[yappari_js repository](https://github.com/nitad54448/yappari_js)**). Follow the instructions below only if you specifically need the legacy Windows LabVIEW desktop application.

## Quick Installation (Legacy Windows Desktop)
1. Download the latest `Volume.zip` from the [Releases](https://github.com/nitad54448/yappari-5-1/releases) section:
   - Do **not** download the archives labeled as *Source code*.
   - Select the most recent release (`5.1.86`).
   - If you encounter UI or runtime issues, check **Discussions** or try a previous release (`5.1.83`).

## Advanced Installation (Optional)
### Prerequisites
- LabVIEW 2023 Runtime Engine, obtained through one of:
  - A previous Yappari installer (`Volume.zip`)
  - Another LabVIEW 2023 program
  - Manual download from [ni.com](https://www.ni.com/fr/support/downloads/software-products/download.labview-runtime.html#484336)

### Advanced Installation Steps
1. Ensure the LabVIEW 2023 Runtime Engine is installed.
2. Click the green **Code** button on GitHub and select **Download ZIP** to get the standalone `.exe` and supporting folders.

## Directory Structure
### Required Directories (created at install — MUST KEEP)
- `/config` — Contains XML configuration and default parameter files.
- `/models` — Contains PNG circuit element images.

### Optional Directories (can be removed)
- `/drt` — Example DRT test datasets.
- `/files` — Example data files and custom XML definitions.
- `/help` — Documentation images and PDF tutorials.

## System Requirements
- **Operating System:** Windows 10 (64-bit) or Windows 11
- **Display:** Standard screen resolutions (tested from 1280×1080 up to 3440×1440)
- **Runtime:** LabVIEW 2023 Runtime Engine (installed automatically when using `Volume.zip` from Releases)

---

# Get started
To use this program, either load experimental impedance data or simulate a spectrum. Pay close attention to your operating system's decimal separator: in most locales it is a dot (`.`), while in others it is a comma (`,`); see **Read data** below. There are three main command menus in this program: **Read data**, **Action**, and **Advanced**.

## Read data
This command opens a menu with several options indicating the type of file to read.

> [!WARNING]
> **System Decimal Separator (`.` vs. `,`):** A decimal number can be represented as `1.25` or `1,25`. If your Windows regional decimal separator is set to `,`, LabVIEW expects numbers written as `1,25` rather than `1.25`. Because the example files in `/files` use `.`, they cannot be loaded directly on a system configured with `,` unless you either use your own `,`-formatted files, convert the example files with a simple text replacement, or change your Windows decimal symbol to `.`.

Reading a new file adds the new datasets at the beginning of the dataset list without erasing previously loaded ones. You must select one or more datasets to perform operations such as fitting, saving, or plotting. A selected dataset is highlighted in the list and is referred to throughout the program and this manual as **active**.

*Note: When reading or saving tabular files, a delimiter separates numerical columns (typically `TAB`). Set this in the [Parameters](#parameters) panel before loading or saving files.*

### 3 columns
This option reads a **single dataset** from a three-column ASCII file separated by the delimiter selected on the [Parameters](#parameters) page (`TAB`, `space`, `,`, or `;`), containing frequency (Hz), `Zr`, and `Zi`.
The file may contain a header description line as long as that line does not contain numbers that could be misinterpreted as data values. The safest format is strictly 3 numeric columns with no text or empty lines. If you want to keep header lines or read multiple datasets from a single custom file, use the **Custom** option with an **XML template file** (see below).

If reading succeeds, the dataset is inserted at the first position with a name derived from the filename (editable by the user). Only one dataset can be read with this command.

*Note: Select the proper separator on the Parameters page prior to using this function.*

### MFLI, csv
Reads a `;`- or `,`-separated CSV file obtained from a Zurich Instruments MFLI/MFIA impedance analyzer. Multiple datasets can be read from a single file. An example file containing 34 measurements of the same sample is provided in `/files`. Datasets are named after the filename with an index suffix (`0` for the first dataset, `1` for the second, and so on).

*Note: Select the proper separator on the Parameters page prior to using this function.*

### MFLI, Zview txt
Reads an ASCII MFLI text file that can hold multiple datasets. Yappari reads all datasets found in the file and inserts them into the dataset list, labeled with the filename and a numeric suffix (`0`, `1`, ...).

*Note: The data separator setting on the Parameters page is ignored for this format.*

### Versa Studio par
Reads files containing data delimited by `<Segments>` and `</Segments>`. An example is given in `/files`. If you encounter issues with specific files generated by VersaStudio, feel free to report them in Discussions with an example file.

*Note: The data separator setting on the Parameters page is ignored for this format.*

### Z-MFLI
Reads a custom multi-dataset text format generated by lab acquisition software. An example file and its matching Custom XML definition are provided in `/files` as a reference for building your own custom format definitions.

*Note: The data separator setting on the Parameters page is ignored for this format.*

### Custom
<details>
  <summary>Expand for details</summary>

If your text data file uses a non-standard layout, you can define a *Custom* format in an XML configuration file. The program will prompt you to select two files: first the datafile, then the XML definition file describing its layout.
Several examples are provided in `/files`. You can edit an XML definition manually or generate one via `Advanced` → `save_custom_definition_file`.

The XML parameters required in a definition file are:

- `header`: Text string separating datasets, required to split data blocks.
- `label length`: Number of characters immediately following `header` (on the same line) to keep for naming each dataset (can be `0`).
- `data_separator`: Column delimiter index (`0` = space, `1` = comma, `2` = semicolon, `3` = tab).
- `ignore first`: Number of lines to skip before the numeric data starts (can be `0`).
- `column_freq`: 1-based column index where frequency (Hz) is located.
- `column_Zr`: 1-based column index where `Zr` is located.
- `column_Zi`: 1-based column index where `Zi` is located.
- `ignore last`: Number of lines to skip after the numeric data ends (can be `0`).

For example, the Z-MFLI program saves a file like this:

```text
Temp /K before measurement : 449.810
measure started : 26/07/2023  18:33:58
T34B descente
temp /K  : 0.000
frequency /Hz, Real Z /Ohm, Im Z /Ohm 
1.000000E+6	9.414706E+5	-2.383074E+5
8.154407E+5	1.130474E+5	-6.121182E+4
.....
1.844263E-1	1.124571E+5	-5.840550E+2
1.503887E-1	1.129925E+5	-7.342464E+2
1.226330E-1	1.130371E+5	9.631194E+2
1.000000E-1	1.137720E+5	9.809898E+0

end of measure  : 26/07/2023  18:35:34
Temp /K after measurement : 449.670 K
----------
Temp /K before measurement : 449.660
measure started : 26/07/2023  18:36:07
T34B descente
temp /K  : 0.000
frequency /Hz, Real Z /Ohm, Im Z /Ohm 
1.000000E+6	9.664908E+5	-2.747448E+5
8.154407E+5	1.126409E+5	-6.080259E+4
6.649436E+5	9.169096E+4	-5.206284E+4
....
```

Here, datasets are separated by `Temp /K before measurement : `. The label is the 6-character temperature immediately after the header, followed by 4 lines to ignore before tab-separated data, and 4 trailing lines at the end:

```xml
<LVData xmlns="http://www.ni.com/LVData">
	<Version>23.1f276</Version>
	<Cluster>
		<Name>cluster</Name>
		<NumElts>8</NumElts>
		<String>
			<Name>header</Name>
			<Val>Temp /K before measurement : </Val>
		</String>
		<U8>
			<Name>label length</Name>
			<Val>6</Val>
		</U8>
		<EW>
			<Name>data_separator</Name>
			<Choice>space</Choice>
			<Choice>comma</Choice>
			<Choice>semicolon</Choice>
			<Choice>tab</Choice>
			<Val>3</Val>
		</EW>
		<U8>
			<Name>ignore first</Name>
			<Val>4</Val>
		</U8>
		<U8>
			<Name>column_freq</Name>
			<Val>1</Val>
		</U8>
		<U8>
			<Name>column_Zr</Name>
			<Val>2</Val>
		</U8>
		<U8>
			<Name>column_Zi</Name>
			<Val>3</Val>
		</U8>
		<U8>
			<Name>ignore last</Name>
			<Val>4</Val>
		</U8>
	</Cluster>
</LVData>
```

The program splits `/files/ZMFLI_datafile_example.dat` into all 446 measurements, labels each dataset with the temperature string, skips 4 lines, reads the 3 tab-separated columns (`Val` = `3`, 0-indexed), and skips the last 4 lines. Even if `label length` is `0`, each dataset receives a positional index (`0`, `1`, ...).

Custom definitions also allow selecting arbitrary columns. For instance, `example_custom_5_columns.dat` contains 4 datasets with experimental and fitted data:

```text
dev3221_imps_34, freq /Hz, Zr , Zi, Zr calc, Zi calc
5.000000E+6;2.308040E+3;-4.358320E+3;2.656137E+3;-6.062695E+3
4.304039E+6;2.506840E+3;-5.120760E+3;3.017911E+3;-6.767093E+3
...
dev3221_imps_33, freq /Hz, Zr , Zi, Zr calc, Zi calc
5.000000E+6;2.302790E+3;-4.372530E+3;2.825870E+3;-6.215076E+3
...
```

To read the calculated impedances in columns 4 and 5 (`example_custom_5_columns_template.xml`):

```xml
<LVData xmlns="http://www.ni.com/LVData">
	<Version>23.1f276</Version>
	<Cluster>
		<Name>cluster</Name>
		<NumElts>8</NumElts>
		<String>
			<Name>header</Name>
			<Val>dev3221_imps_</Val>
		</String>
		<U8>
			<Name>label length</Name>
			<Val>2</Val>
		</U8>
		<EW>
			<Name>data_separator</Name>
			<Choice>space</Choice>
			<Choice>comma</Choice>
			<Choice>semicolon</Choice>
			<Choice>tab</Choice>
			<Val>2</Val>
		</EW>
		<U8>
			<Name>ignore first</Name>
			<Val>0</Val>
		</U8>
		<U8>
			<Name>column_freq</Name>
			<Val>1</Val>
		</U8>
		<U8>
			<Name>column_Zr</Name>
			<Val>4</Val>
		</U8>
		<U8>
			<Name>column_Zi</Name>
			<Val>5</Val>
		</U8>
		<U8>
			<Name>ignore last</Name>
			<Val>0</Val>
		</U8>
	</Cluster>
</LVData>
```

Additional experimental/simulated files and XML templates can be found in `/files` and `/drt`. Note that the XML `data_separator` is used **only** when reading via **Custom**; other formats use the separator set on the **Parameters** page.

</details>

### Read project, xml
Reads a project XML file saved with Yappari, restoring all data, models, and parameters. Because all ASCII fields in the XML must be parsed, loading large projects can be slow.

---

## Action
This menu triggers common dataset, simulation, analysis, and export operations.

### Mask points active datasets
Hides all points from the active datasets that fall within the currently zoomed region of the graph (Nyquist, `Zr`, `Zi`, or `ln R`, excluding 3D). Zoom into the region you want to exclude before running this command. Masked points are neither plotted nor used in subsequent fits, which is useful for excluding outliers or fitting partial spectral regions. You can restore them at any time with **Unmask active datasets**.

*Note: This applies to **all** selected (active) datasets, even those not currently drawn when `Max plots` is smaller than the number of selected datasets.*

### Unmask active datasets
Clears the mask on all selected datasets, restoring all hidden points.

### Delete points active datasets
> [!CAUTION]
> **Irreversible action (no confirmation prompt):** Zoom into a region on the Nyquist, `Zr`, `Zi`, or `ln R` plot to isolate the points you want to delete, then run this command. Every point falling within the visible axis range is permanently removed from **all selected datasets**, regardless of whether a dataset is currently visible under `Max plots`. Prefer **Mask points active datasets** unless you want permanent deletion.

### Delete active datasets
Permanently removes one or more selected datasets and their associated parameters from memory (also triggered with the `Delete` key).

### Apply correction to active
Multiplies experimental `Zr` and `Zi` values of all selected datasets by a user-supplied geometric/surface factor. For bulk resistance measurements, multiplying by $S/L$ converts $\Omega$ into resistivity ($\Omega\cdot\text{cm}$ or $\Omega\cdot\text{m}$). For electrode reactions, multiplying by electrode area gives $\Omega\cdot\text{cm}^2$ or $\Omega\cdot\text{m}^2$. Previously calculated/simulated impedances are not affected.

### Simulate spectrum
Calculates an impedance spectrum from the active circuit model and parameter values across the frequency range specified on the **Parameters** page, creating a new dataset prefixed with `sim_` (renamable).

### Z-Hit active datasets
Computes a Z-HIT reconstruction (a Hilbert transform of the phase into the real/modulus impedance) for one or more datasets, using corrections up to the 5th derivative of the phase (see [Z-HIT on Wikipedia](https://en.wikipedia.org/wiki/Z-HIT)). Similar in purpose to the Kramers–Kronig test. Data are interpolated to a logarithmic frequency scale if needed, and duplicate frequencies are removed.

### DRT active datasets
Computes the Distribution of Relaxation Times (DRT) for one or more datasets assuming serial RC elements. Theoretical details are given in [help/theory.md](help/theory.md).

Data should be acquired with logarithmic frequency spacing and a sufficient number of points per decade (otherwise consider resampling first with `Advanced` → `spline`).
In Tikhonov regularization, if the regularization parameter $\lambda$ (`Lambda`) is too small, spurious peaks appear; if too large, peaks become overly broadened. You can estimate an optimal value with [DRT search](#drt-search) or inspect a full range with `drt_explore` in [Advanced](#advanced). (For specialized standalone DRT tools, see also [Ciucci et al. / DP-DRT](https://github.com/ciuccislab/DP-DRT) and related literature.)

No circuit model is required for DRT calculations, though results depend strongly on data quality—especially the highest- and lowest-frequency points. Three algorithms are available:
1. **Tikhonov regularization** (default)
2. **Fisk** (iterative variant of Tikhonov)
3. **Gold decomposition** (often helpful for RQ-like dispersions, controlled via iteration count)

On the DRT graph, experimental `Zr` and `Zi` are plotted alongside the reconstructed impedances and the relaxation distribution:

![DRT fit example](help/images/drt_calc_RCRC_1k_3_5microF_80_20p_simulated.PNG)

Red dots and line show experimental and reconstructed `Zr`; blue dots and line show experimental and reconstructed `Zi`; green spikes show the relaxation time distribution. Only the **first** selected dataset is displayed on the DRT graph. Hovering over the graph (or right-clicking → *Description and Tips*) displays estimated $R$ and $C$ values derived from $R_{\text{pol}}$ and peak areas, which serve as good initial guesses for circuit fitting.

### DRT search
Searches for an optimal regularization parameter on the first active dataset, plotting the mean squared error (MSE) between experimental and DRT-reconstructed `Zr` alongside the variance (based on [this method](https://chemistry-europe.onlinelibrary.wiley.com/doi/full/10.1002/celc.201901863)):

![DRT parameter search](help/images/params_drt_alten.PNG)

The proposed optimum sits at the minimum of the MSE (marked by a red cursor). You can zoom in or drag the red cursor to select a different `Lambda` (or iteration count when using Gold). See also `drt_explore` under **Advanced**.

### Clone the parameters to all
Copies the currently displayed parameters to **all** loaded datasets—useful before batch fitting to set good starting values across an entire series.

### Clone the parameters to active
Copies the parameters of the first selected dataset to all other currently selected datasets.

### Report active datasets
Generates an HTML report containing the circuit model, initial and fitted parameters, standard errors, and 5 fit plots per dataset. The report is written to your temporary directory and opened in a browser. A warning is shown if a large selection would generate an excessively huge report (e.g., thousands of datasets).

### Save active parameters
Exports fitted parameters for all selected datasets into a single tabular file. Datasets that have not been fitted will have empty parameter rows.

### Save data
Saves all selected datasets sequentially into a single multi-column file using the delimiter configured on the **Parameters** page.

### Save project, xml
Saves all loaded datasets, models, fitted parameters, and calculated/DRT curves into a Yappari XML project file.

> [!NOTE]
> Starting with release `5.1.79` (and `5.1.80`), the XML project structure changed; project files saved with older versions cannot be loaded in `5.1.79+`.

### Help
Opens this GitHub documentation page in your default browser.

### Exit
Closes the program.

---

## Advanced
Provides manual configuration and specialized mathematical commands kept separate from the main **Action** menu:

- `read_config` — Reloads default program settings (fit method, iterations, etc.) from `/config/_yappari_configuration.xml`.
- `save_config` — Saves the current **Parameters** page settings as defaults in `/config/_yappari_configuration.xml`.
- `read_project` — Reads a Yappari XML project file (`5.1.79+` compatible).
- `save_project` — Saves all data and parameters to an XML project file.
- `save_custom_definition_file` — Creates and saves an XML template for reading **Custom** data files.
- `change_parameters_default_values` — Edits default initial values and parameter bounds for circuit elements in `/config/*.xml` (requires administrator privileges if installed in a protected folder).
- `drt_search` — Scans a user-defined logarithmic interval of `Lambda` (or iterations for Gold) and displays the MSE curve to pick the optimal DRT parameter.
- `drt_explore` — Computes and plots a 3D surface of DRT curves across a range of `Lambda` (or iterations for Gold):

  ![Explore lambda 3D](help/images/explore_lambda.png)

- `fit_selected_datasets` — Equivalent to the **Fit selected** button.
- `global_fit_selected_datasets` — Fits a single shared set of circuit parameters simultaneously across all selected datasets, using the first selected dataset's parameters as initial guesses.
- `add noise to z` — Adds random noise (up to user-defined $X\%$) to `Z`, `Zr`, `Zi`, or frequency for testing and simulation.
- `negate_zi` — Flips the sign of `Zi` after loading files stored as `-Zi`.
- `spline` — Resamples each selected dataset onto a logarithmic frequency grid (creating new datasets), which is helpful before running DRT or Z-HIT. Avoid excessive upsampling or using spline interpolation on heavily noisy spectra.
- `smooth` — Applies Savitzky–Golay smoothing with user-defined parameters, creating new datasets prefixed with `sm_`.
- `average` — Computes the point-by-point mean of `Zr` and `Zi` across selected datasets measured at identical frequencies (for multi-dataset fitting, `global_fit_selected_datasets` is generally preferable).
- `tweak Nyquist plots` — Adds frequency markers/annotations to Nyquist plots (available since `5.1.81`; see [tutorial_tweak_Nyquist.pdf](help/tutorial_tweak_Nyquist.pdf) and [tutorial_YAPPARI_5_1.pdf](help/tutorial_YAPPARI_5_1.pdf)). Up to 24 datasets can be annotated simultaneously (e.g., for automatic frequency search), though editing style properties simultaneously applies to all selected plots:

  ![Nyquist frequency markers](help/images/markers.png)

---

## Panels
The interface is organized into visualization/modeling tabs on the left and dataset/parameter controls on the right:

![Main Yappari panel](help/images/panel77.png)

### Zr, -Zi
Displays the Nyquist plot with equal real and imaginary axis scaling by default. Right-click the graph to toggle auto-scaling or customize axis ranges, or use the top-left graph palette to zoom and pan. Clicking a legend entry lets you change line/marker colors and styles across plots (except DRT).
Only the first 24 datasets display interactive legend entries, while the total number of curves drawn is governed by `Max plots` on the **Parameters** page.

### Zr, Zi, ln R, theta
Displays Bode-style frequency dependencies (`Zr`, `Zi`, modulus, or phase vs. frequency) alongside fit residuals (differences between experimental and calculated values):

![Fit and residuals graph](help/images/fit_graph.PNG)

Masked points and their residuals are omitted from these plots.

### 3D plot
Displays a 3D view across multiple selected datasets (Nyquist, `Zr`, `Zi`, or fit residuals) to reveal temperature/time trends or systematic fit deviations. Right-click to open *3D Plot Properties*. To keep rendering responsive on large series (hundreds or thousands of datasets), adjust `Max plots` on the **Parameters** page so the plotted curves are evenly decimated:

![3D residuals plot](help/images/Zidiff_3D.PNG)

### Model
Allows building an equivalent circuit from up to 10 element slots (up to the first 18 parameters are displayed on the right panel):

![Circuit model editor](help/images/page_model.PNG)

Click any of the 10 slots to choose an element image. The PNG icons live in `/models` (150×100 px) and can be customized purely for aesthetics without affecting calculations.

### Elements
Supported elements include Resistor, Capacitor, Inductor, Constant Phase Element (CPE), Zarc, Randles (simple and with kinetic/diffusion terms), Warburg (semi-infinite linear, short, and long), Gerischer, Havriliak–Negami, and composite combinations:

![Available circuit elements](help/images/circuit.PNG)

Full mathematical expressions are documented in [help/theory.md](help/theory.md).

### Create a model
A circuit becomes active only when a complete, non-shorted current path exists between the terminals—indicated by the green **valid** LED on the Model panel. Parameters appear in the right-hand list only when the circuit is valid.

Modifying any parameter immediately updates the simulated curve on active datasets (you can also scroll the mouse wheel inside a parameter box to observe real-time sensitivity). When multiple datasets are selected, the parameters of the first selected dataset are shown, and manual edits apply to all selected datasets.

Parameter names begin with the slot index (`0`–`9`). For example, placing Zarcs in slots `4` and `5` (with closed contacts in slots `0` and `6`) produces `4ZARR`, `4ZARQ`, `4ZARN` and `5ZARR`, `5ZARQ`, `5ZARN`:

![Parameter list example](help/images/param_values.PNG)

Fixing `N = 1` in a Zarc (`RQ`) yields an ideal parallel `RC` element; for $n \approx 1$, the equivalent capacitance is $C = (RQ)^{1/n} / R$. Composite sub-circuits use internal labels such as `2MR1D`, `2MQ2D`, `2MW6D`, where `2` is the slot number and the letter after `M` denotes the component type (`R` = resistor, `Q`/`N` = CPE parameters, `W` = Warburg), numbered left-to-right and top-to-bottom.

---

## Parameters
Controls global file delimiters, optimization settings, weighting, and plotting limits. Startup defaults are read from `/config/_yappari_configuration.xml`, and element bounds from `/config/*.xml` (editable manually or via `Advanced` → `save_config` and `change_parameters_default_values`).

### Datafile separator
Sets the column delimiter (`TAB`, `space`, `,`, or `;`) used for **both reading and exporting** tabular files (`3 columns`, `MFLI, csv`, `Save data`). Ignored when a format uses its own fixed or XML-defined delimiter.

![Parameters panel](help/images/parameters77.png)

### Fit method
Four non-linear optimization algorithms are implemented:
1. **Trust-Region Dogleg (TRDL)** *(default, bounded, robust)*
2. **Nelder–Mead** *(derivative-free simplex)*
3. **Constrained Levenberg–Marquardt** *(bounded)*
4. **Levenberg–Marquardt (unconstrained)** *(computes relative Standard Errors in % from the diagonal of the covariance matrix)*

Default bounds are wide (e.g., resistors from $1\text{ m}\Omega$ to $1\text{ G}\Omega$, capacitors from $10^{-15}$ to $10^{-4}\text{ F}$) and can be narrowed on this panel for the current session or in `/config/*.xml`. Because EIS fitting is non-linear, always adjust starting parameters close to the spectrum before running the optimizer.

### Weight
Selects the least-squares weighting scheme:
- `|Z|` → applies weight $w = 1/|Z|$ *(recommended for wide impedance ranges)*
- `equal` → applies unweighted $w = 1$
- `|Z|^2` → applies modulus-squared weight $w = 1/|Z|^2$

While proportional error in EIS theoretically favors $1/|Z|^2$, large impedances (e.g., $1\text{–}2\text{ M}\Omega$) yield weights around $10^{-12}$, causing Jacobian ill-conditioning and `NaN` results in Levenberg–Marquardt. If `NaN` appears, switch weighting to `|Z|`.

### Fit termination
Sets maximum iterations (default `2500`) and convergence tolerance (default `1E-18`). The maximum iteration count here is also used by the Gold and Fisk DRT algorithms.

### Simulation limits
Defines the start/end frequencies and point count used by `Action` → `Simulate spectrum`.

### Decimate / Max plots
Caps the number of curves drawn simultaneously on 2D and 3D graphs (excluding DRT, which plots only the first active dataset). If 500 datasets are selected and `Max plots` is `100`, 100 evenly spaced datasets are plotted so trends remain clear without freezing the UI, while mathematical commands (**Fit**, **Mask**, **Delete points**, **Save**) still operate on **all 500** selected datasets.

### DRT
Selects the regularization/decomposition algorithm and input channel (`Zr`, `Zi`, or combined) for DRT calculations. See [help/theory.md](help/theory.md).

## About
Displays program version and license summary (default startup tab).

## Datasets
Lists all datasets currently in memory. Supports single click, `Ctrl`+click, `Shift`+click, `Ctrl+A`, inline renaming, drag-and-drop reordering, and `Delete`.

## Fit selected
Fits checked circuit parameters for all selected datasets when the model is valid. For large series sharing the same circuit:
1. Select a single representative dataset and tune parameters manually until the simulated curve is close.
2. Fit a few parameters first, then enable remaining free parameters and fit.
3. Run `Action` → `Clone the parameters to all` (see [fit_multiple.pdf](help/fit_multiple.pdf)).
4. Select all datasets (`Ctrl+A`) and click **Fit selected**.

Fit quality is reported via $R^2$ and reduced weighted chi-squared. (For caveats on $\chi^2$ in non-linear models, see Andrae et al., *"Dos and don'ts of reduced chi-squared"*, discussed in [help/theory.md](help/theory.md).) Yappari minimizes the weighted sum of squared errors:

$$\chi_w^2 = \sum w \cdot (Y_{\text{obs}} - Y_{\text{calc}})^2$$

and reports the reduced value:

$$\chi_{\nu}^2 = \frac{\chi_w^2}{\text{DOF}}$$

where $\text{DOF} = N_{\text{points}} - N_{\text{fitted parameters}}$, and $w$ is the user-selected weighting factor (`1`, `1/|Z|`, or `1/|Z|^2`).

---

**[Launch the new Yappari Web App (Yappari JS)](https://nitad54448.github.io/yappari_js/index.html)** · **[Yappari JS Repository](https://github.com/nitad54448/yappari_js)**
