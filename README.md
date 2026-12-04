# YAPPARI (Legacy Desktop — v5.1.86)

*Last desktop release: May 26, 2026 (`5.1.86`)*

> [!IMPORTANT]
> **A newer, improved version of YAPPARI is now available in your browser!**
> This Windows/LabVIEW desktop program (`5.1.x`) is **no longer actively developed**. It has been improved and ported to the web as **Yappari JS**, which runs directly in any modern browser on Windows, macOS, and Linux — **with no installation or LabVIEW runtime required**:
> - **[Launch Yappari Web App directly](https://nitad54448.github.io/yappari_js/index.html)**
> - **[View the Yappari JS repository & documentation](https://github.com/nitad54448/yappari_js)**

---

**YAPPARI** stands for *Yet Another Program for Analysis and Research in Impedance*. If you use Yappari in academic publications, please cite:

> N. Dragoe, *Materials Lab*, 2024, **3**, 230031 — https://doi.org/10.54227/mlab.20230031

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

The models and equations used in this program, along with tutorials, can be found in the [help](help) folder. Some screenshots in the PDF tutorials may differ slightly as the UI evolved over the last 3 years, though the core concepts and functions remain the same.

<details>
  <summary>About this program</summary>

## Program Overview

### Main Functions
This program specializes in electrochemical impedance spectroscopy (EIS) analysis, offering:
- Non-linear parametric fitting (single and multiple datasets)
- Distribution of Relaxation Times (DRT) analysis
- Hilbert transform (Z-HIT) calculations
- Spectra simulations
- Additional mathematical operations (spline interpolation, smoothing, upscaling, etc.)

### Version Information

| Version | Platform | Status | Recommendation |
| :--- | :--- | :--- | :--- |
| **[Yappari JS](https://github.com/nitad54448/yappari_js)** | Web Browser (Windows, macOS, Linux) | Actively developed & improved | **Recommended for all users** ([Launch app](https://nitad54448.github.io/yappari_js/index.html)) |
| **Yappari 5.1.86** *(this repo)* | Windows 10/11 (LabVIEW 2023) | Maintenance ended (May 2026) | Legacy desktop workflows (handles thousands of datasets) |
| **Yappari 4.2** | Windows | Obsolete | No longer maintained or supported (single dataset only) |

### Technical Resources
- Theoretical background and element equations are given in [help/theory.md](help/theory.md).
- Legacy desktop documentation for version `5.1.x` is archived on this page.
- For new features, updates, and browser-based analysis, please use **[Yappari JS](https://github.com/nitad54448/yappari_js)**.

</details>

<details>
  <summary>Note to users</summary>

## Program Terms and Support Policy

### Disclaimer
This program is provided "as is" without any warranties or guarantees of any kind. It is released under the **CC-BY-NC-ND 4.0** license.

### Support Policy
 Desktop version `5.1.x` is no longer actively developed. Before reporting an issue, we strongly encourage testing your workflow in the **[new browser version (Yappari JS)](https://nitad54448.github.io/yappari_js/index.html)**.

#### Getting Help
1. **Primary Resource:** This documentation — please read it thoroughly first, as it answers most questions.
2. **Bug Reporting:** If you encounter reproducible issues:
   - Visit the **Releases / Discussions** forum.
   - Post detailed steps to reproduce the issue.
   - Support is provided only for confirmed, undocumented bugs.

#### Important Notes
- Email inquiries about Yappari will not receive responses.
- Support is exclusively provided through the **Discussions** forum.
- Read documentation → Check [Yappari JS](https://github.com/nitad54448/yappari_js) → Then post if necessary.

### Alternative Solutions
Many commercial and free EIS analysis tools exist. If this program does not meet your requirements, you are encouraged to explore other options (or try [Yappari JS](https://nitad54448.github.io/yappari_js/index.html)).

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
- **May 26, 2026:** Corrected an error in the estimation of the Standard Error calculations, reported by **tangriz** (see Discussions). Release `5.1.86`.
- **May 09, 2026:** Corrected an error in the 3D plot that existed in the previous version. Release `5.1.85`.
- **March 18, 2026:** Cosmetic changes to UI; the plots were not always properly redrawn. Release `5.1.84`. If the UI is working fine in the `5.1.83` version, keep that one.
- **July 26, 2025:** Minor cosmetics in window size to fit common screens. Release `5.1.83.2`.
- **July 1, 2025:** Minor cosmetics in `DRT_search` graphics. Release `5.1.83.1`.
- **June 22, 2025:** A new UI with scalable graphics. Release `5.1.83`.
- **March 14, 2025:** A new export function from the graphs is implemented. Release `5.1.82.5`.
- **March 06, 2025:** Export function from the graphs does not work properly; disabled for now. Release `5.1.82.4`.
- **November 20, 2024:** Cosmetics and minor improvements in speed. Release `5.1.82.3`.
- **November 7, 2024:** Cosmetics. Adapted sizes of objects and fonts. Usable at resolutions from 1280×1080 to 3440×1440. Release `5.1.82.2`.
- **Oct 27, 2024:** In constrained fits, when editing parameters, only values within limits are accepted. Release `5.1.82.1` (updated Nov 3, 2024: changed code to inlining with pre-allocation clones; fitting is faster).
- **Oct 25, 2024:** When editing an electrical circuit, values of unaffected elements are preserved (previously reset to defaults). Release `5.1.82`.
- **Oct 12, 2024:** Resizable message boxes for high/unusual screen resolutions. In case of problems, use release `5.1.81.3`.
- **July 7, 2024:** Changed routines to "clone in memory" for slightly faster execution. Release `5.1.81.3`.
- **May 7, 2024:** Cosmetics on message boxes. Release `5.1.81.2`.
- **May 4, 2024:** Annotations on multiple plots at the same time. Release `5.1.81.1`.
- **May 3, 2024:** Notes can be added to Nyquist plots. Changed structure of `_yappari_configuration.xml`. Release `5.1.81`.
- **April 28, 2024:** Added `|Z|^2` weighting scheme. Weighted and reduced chi-squared parameters are now reported. XML project file structure changed. Release `5.1.80`.
- **April 28, 2024:** Reduced chi-squared parameter reported instead of chi-squared. Release `5.1.79.3`.
- **April 26, 2024:** Weight factor selectable on the Parameters page. Release `5.1.79.2`.
- **April 26, 2024:** Auto-zoom behavior on Nyquist plot can now be disabled. Release `5.1.79.1`.
- **April 25, 2024:** Added Nelder-Mead optimization method. Changed minimization weighting factor to `1/abs(Z)`. Configuration and XML project files have new entries (older project files cannot be read with this version and later). Release `5.1.79`.
- **April 6, 2024:** Dynamically enable or disable options in menus. Release `5.1.78`.
- **April 4, 2024:** More cosmetics. Release `5.1.77`.
- **April 2, 2024:** Cosmetics. Release `5.1.76`.
- **March 31, 2024:** Added Global fit function. Grouped Advanced commands in a list. Release `5.1.75`.
- **March 29, 2024:** Added "Mask" function to hide spurious points from plots and fits. Release `5.1.74.1` (**Major upgrade, corrected a bug in XML files**).
- **February 19, 2024:** Custom data format defined via XML files. Configuration saved/read from `/config`. Default circuit parameters and limits editable via `/config/*.xml` or Advanced command. Release `5.1.71.1`.
- **February 14, 2024:** Project files (all data, parameters, models) can be saved to or read from XML. Release `5.1.71`.
- **February 10, 2024:** Dataset order can be changed by drag and drop. Release `5.1.70.6`.
- **February 7, 2024:** Corrected an error in the "Report" function. Release `5.1.70.5`.
- **February 4, 2024:** Renamed function to `drt_explore`. Added confirmation window before erasing datasets. Compiled on Windows 11 (compatible with Windows 10). Release `5.1.70.4`.
- **December 21, 2023:** Added multiplication factor for converting Ohm to Ohm·cm or Ohm·cm². Release `5.1.70.2`.
- **September 20, 2023:** Fisk algorithm improvement; stop fitting if solution changes are less than 0.25% of the norm of vector `u(k)`. Release `5.1.70.1`.
- **September 19, 2023:** Changes in Advanced commands (`drt_search`, `drt_explore`). Gold and Fisk DRT calculations included in Action menu. Release `5.1.70`.
- **September 14, 2023:** Minor changes in Advanced commands. Release `5.1.69.3`.
- **September 13, 2023:** Added Gold optimization algorithm for DRT calculations. Tikhonov regularization parameter optimized via MSE between experimental and reconstructed impedance. Release `5.1.69.2`.
- **September 12, 2023:** Calculating Re–Im cross-validation parameters. Release `5.1.69.1`.
- **September 11, 2023:** Memory optimizations for large arrays. Release `5.1.69`.
- **September 1, 2023:** Added `explore_lambda` command to plot and save DRT calculations across a range of lambda values.
- **August 30, 2023:** Added editable config file for startup defaults. Removed HDF5 file reader due to DLL linking conflicts with Python HDF5 DLLs on some systems. Release `5.1.68.3`.
- **August 29, 2023:** Existing parameters are copied to new datasets for Smooth and Spline functions. Release `5.1.68.3`.
- **August 28, 2023:** More efficient 3D plots. Active datasets removable with `Delete` key. Corrected labeling error on Z-HIT datasets. Release `5.1.68.2`.
- **August 26, 2023:** Improved parameter editing. Release `5.1.68.1`.
- **August 25, 2023:** Simple RC circuit values estimated directly from DRT plots (see Tips and Description in DRT graph). Added 2-Zarcs element. Release `5.1.68`.
- **August 23, 2023:** Changed *Max plots* behavior: active datasets are now decimated evenly to *Max plots* rather than plotting only the first *Max plots* datasets.
- **August 22, 2023:** Added *DRT search* lambda function in the main Action menu.
- **August 21, 2023:** Added draggable cursor on the lambda graph to adjust the proposed value.
- **August 20, 2023:** Plotted selection criteria in "Search lambda" procedure and updated data saving format.
- **August 19, 2023:** Updated Report procedure and added simulate spectrum function. Release `5.1.67.4`.
- **August 18, 2023:** Updated documentation and example files.
- **August 17, 2023:** Added spline interpolation in Developer commands (log-spaced frequency upscaling). Release `5.1.65`.
- **August 16, 2023:** Added *Max plots* parameter on the Parameters panel.
- **August 15, 2023:** DRT plots only the first active dataset.
- **August 14, 2023:** Switched NNLS method for DRT to Altenbach's algorithm (significantly faster).
- **August 12, 2023:** Implemented full DRT calculation for one or more datasets (Tikhonov-constrained NNLS), selectable X-scale in DRT graph, and developer test commands.
- **August 10, 2023:** Cosmetics; DRT graph plotted as a function of $1/\omega$.
- **August 9, 2023:** Added unconstrained Tikhonov DRT calculation, pointed Help command to this page, and fixed Z-HIT naming bug (**Major upgrade**).
- **August 7, 2023:** Improved error management in the fitting process.
- **August 6, 2023:** Cosmetic changes (15 pt system font); experimental points can be removed from Nyquist, Zr, Zi, and ln R plots.
- **August 4, 2023:** Added parameter cloning to active datasets; adjustable iteration count and stop limit.
- **August 2, 2023:** Added HDF5 impedance reader and point deletion from Nyquist plot.
- **August 1, 2023:** Added fitting progress indicator.
- **July 31, 2023:** Increased default iterations to 10,000, lowered step limit, and fixed error when plotting >20 datasets.
- **July 29, 2023:** Added custom column selection for multi-column data files.
- **July 28, 2023:** Added custom XML definition file support.
- **July 16, 2023:** Automatically select the first dataset after loading a file.
- **July 15, 2023:** Selectable separator (space, comma, semicolon, or TAB) for MFLI CSV, 3-column files, and exported files.
- **July 14, 2023:** Added user-selectable parameter boundaries for TRDL and constrained LM fits.
- **June 12, 2023:** Added fourth derivative/correction term ($\pi^7 / 604800$) in Z-HIT calculations.
- **June 10, 2023:** Added Z-HIT calculation.

</details>

<details>
  <summary>Author</summary>

## Author
This program can be used freely and distributed according to **CC-BY-NC-ND 4.0**.
It was written in LabVIEW 2023 (National Instruments) and includes the JKI toolkits for LabVIEW, © 2023 JKI and NI. All rights reserved.

For questions or comments, please see **Note to users** above.

**Nita DRAGOE**, Université Paris-Saclay, ICMMO/SP2M, 91400 Orsay, France

</details>

---

## やっぱり — Legacy Desktop Manual (`5.1.x`)

<details>
  <summary>Index</summary>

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
> **Prefer zero installation?** Use **[Yappari JS in your browser](https://nitad54448.github.io/yappari_js/index.html)** ([repository](https://github.com/nitad54448/yappari_js)) instead — it includes the latest improvements, works on Windows, macOS, and Linux, and does not require downloading the LabVIEW runtime.

If you specifically need the legacy Windows desktop version (`5.1.86`), follow the steps below:

## Quick Installation (Legacy Windows Desktop)
1. Download the latest `Volume.zip` from the [Releases](https://github.com/nitad54448/yappari-5-1/releases) section:
   - Do **NOT** download the automatically generated "Source code" archives.
   - Select the most recent release (`5.1.86`).
   - If you encounter an issue with a specific build, report it in Discussions or use a previous release.

## Advanced Installation (Optional)
### Prerequisites
- **LabVIEW 2023 Runtime Engine**, obtained through:
  - A previous Yappari installer (`Volume.zip`)
  - Other LabVIEW 2023 applications
  - Manual download from [ni.com](https://www.ni.com/fr/support/downloads/software-products/download.labview-runtime.html#484336)

### Steps
1. Ensure the LabVIEW 2023 Runtime Engine is installed.
2. Click the green **Code** button on GitHub and select **Download ZIP** to obtain the standalone `.exe` and required folders.

## Directory Structure
### Required Directories (created at install — MUST KEEP)
- `/config` — XML configuration and default element parameter files
- `/models` — PNG circuit images

### Optional Directories (can be removed)
- `/drt` — Example DRT test data
- `/files` — Example data files and custom XML definitions
- `/help` — Documentation images and PDF tutorials

## System Requirements
- **Operating System:** Windows 10 (64-bit) or Windows 11
- **Display:** Standard screen resolutions (tested from 1280×1080 up to 3440×1440)
- **Runtime:** LabVIEW 2023 Runtime Engine (installed automatically when using `Volume.zip` from Releases)

---

# Get started
To use Yappari, either load experimental impedance data or simulate a spectrum. Pay close attention to your operating system's decimal separator — in most regions it is a dot (`.`), while in others it is a comma (`,`); see **Read data** below. The interface centers on three main command menus: **Read data**, **Action**, and **Advanced**.

## Read data
This menu selects the input file format to load.

> [!WARNING]
> **Decimal Separator (`.` vs. `,`):** If your Windows regional decimal symbol is set to `,` (comma), LabVIEW expects numbers written as `1,25` rather than `1.25`. All example files in `/files` use `.` (dot). If your system uses `,`, convert the decimal symbol in those example files first (or use **[Yappari JS](https://nitad54448.github.io/yappari_js/index.html)**).

Reading a new file adds datasets at the top of the dataset list without overwriting previously loaded ones. Select one or more datasets to make them *active* (highlighted) before plotting, fitting, or saving.

> [!NOTE]
> When reading or saving delimited text files, make sure the column delimiter (typically `TAB`, `,`, `;`, or `space`) matches the setting on the **[Parameters](#parameters)** page.

### 3 columns
Reads a **single dataset** from a three-column ASCII file separated by the delimiter selected on the [Parameters](#parameters) page, containing frequency (Hz), `Zr`, and `Zi`.
The file may contain a header/description line only if that line contains no numbers that could be parsed as data. Ideally, keep strictly 3 numeric columns with no text or blank lines. If your file has multi-line headers or multiple datasets in a single file (other than `Z-MFLI` or `MFLI, Zview txt`), use the **Custom** option with an **XML template file**.

When loaded, the dataset is inserted at the top of the list using the filename as its label (which you can rename).

*Note: Set the proper delimiter on the Parameters page before reading.*

### MFLI, csv
Reads `;`- or `,`-separated files exported from a Zurich Instruments MFLI/MFIA impedance analyzer. Multiple datasets can be loaded from a single file (for example, `/files` includes a sample file with 34 sequential measurements). Datasets are named after the file with a numeric suffix (`0`, `1`, `2`, …).

*Note: Set the proper delimiter (`,` or `;`) on the Parameters page before reading.*

### MFLI, Zview txt
Reads ASCII ZView-formatted MFLI text files containing one or more datasets, naming them after the file with sequential suffixes (`0`, `1`, …).

*Note: The delimiter setting on the Parameters page is ignored for this format.*

### Versa Studio par
Reads VersaStudio `.par` files containing data blocks delimited by `<Segments>` and `</Segments>`. An example is included in `/files`.

*Note: The delimiter setting on the Parameters page is ignored for this format.*

### Z-MFLI
Reads multi-dataset text files produced by custom lab acquisition software. An example file and its matching Custom XML definition are provided in `/files` to illustrate how multi-block custom formats work.

*Note: The delimiter setting on the Parameters page is ignored for this format.*

### Custom
<details>
  <summary>Expand for details</summary>

If your text data file uses a non-standard layout, you can define a *Custom* format in an XML configuration file. The program prompts you to select two files: first the data file, then the XML definition file describing its layout.
Several examples are provided in `/files`. You can edit an XML definition manually or generate one via `Advanced` → `save_custom_definition_file`.

The required XML fields are:
- `header`: Text string that separates dataset blocks.
- `label length`: Number of characters immediately following `header` (on the same line) to keep as the dataset name (`0` if unused).
- `data_separator`: Column delimiter (`space` = 0, `comma` = 1, `semicolon` = 2, `tab` = 3).
- `ignore first`: Number of lines to skip after the header line before numeric data begins (`0` or more).
- `column_freq`: 1-based column index for frequency (Hz).
- `column_Zr`: 1-based column index for `Zr`.
- `column_Zi`: 1-based column index for `Zi`.
- `ignore last`: Number of trailing lines to skip at the end of each block (`0` or more).

For example, the Z-MFLI program saves blocks like this:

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

Datasets are separated by `Temp /K before measurement : `, followed by a 6-character temperature label, 4 header lines to skip, tab-delimited columns (`Val` = `3`), and 4 trailing lines:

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

Applying this template to `/files/ZMFLI_datafile_example.dat` splits all 446 measurements automatically. Even when `label length` is `0`, each dataset receives its block index (`0`, `1`, …).

Custom templates also let you pick arbitrary columns. For instance, `example_custom_5_columns.dat` contains 4 datasets with both experimental and calculated impedances:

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

Additional experimental/simulated data files and XML templates are available in `/files` and `/drt`. Remember that `Custom` reads use the delimiter specified inside the XML template, whereas standard reads use the delimiter selected on the **Parameters** page.

</details>

### Read project, xml
Reads a project XML file previously saved with Yappari (version `5.1.79` or later), restoring all datasets, models, and fitted parameters. Because it parses human-readable XML ASCII fields, loading very large project files can be slow.

---

## Action
Provides operations on the currently selected (*active*) datasets.

### Mask points active datasets
Hides all points within the currently zoomed graph region across **all selected datasets** (works on Nyquist, `Zr`, `Zi`, or `ln R` plots, not 3D). Zoom in to isolate outlier points or a sub-region first, then trigger this command. Masked points are excluded from plots and fitting calculations, and can be restored anytime using **Unmask active datasets**.
Note that this applies to *all selected datasets*, even those temporarily hidden from the plot by the **Max plots** decimation limit.

### Unmask active datasets
Restores all masked points on the selected datasets.

### Delete points active datasets
> [!CAUTION]
> **Irreversible action (no confirmation dialog):** Zoom into a region on the Nyquist, `Zr`, `Zi`, or `ln R` plot to show only the points you want to remove, then run this command. Every point falling within the visible axis range is permanently deleted from **all selected datasets**, regardless of whether a dataset is currently drawn on screen (see **Max plots**). Prefer **Mask points active datasets** if you may want those points back.

### Delete active datasets
Removes all selected datasets and their parameters from memory (can also be triggered with the `Delete` key).

### Apply correction to active
Multiplies experimental `Zr` and `Zi` values of all selected datasets by a user-supplied geometric factor:
- Multiply resistance by $S/L$ to obtain resistivity ($\Omega\cdot\text{cm}$ or $\Omega\cdot\text{m}$).
- Multiply electrode impedance by surface area $S$ to obtain area-specific impedance ($\Omega\cdot\text{cm}^2$ or $\Omega\cdot\text{m}^2$).

Previously calculated/fitted impedance curves are not rescaled automatically; re-fit or recalculate after applying the factor.

### Simulate spectrum
Calculates a synthetic impedance spectrum from the active circuit model and parameter values over the frequency range configured on the **Parameters** page, adding a new dataset prefixed with `sim_`.

### Z-Hit active datasets
Computes a [Z-HIT](https://en.wikipedia.org/wiki/Z-HIT) reconstruction (Hilbert transform of phase into impedance modulus/real part, including terms up to the 5th derivative of phase), analogous to a Kramers–Kronig validation test. Data are interpolated to a logarithmic frequency grid if necessary, and duplicate frequencies are removed.

### DRT active datasets
Computes the Distribution of Relaxation Times (DRT) for one or more active datasets assuming serial RC relaxations (no circuit model required). Full mathematical details are provided in [help/theory.md](help/theory.md).

- Data should be logarithmically spaced in frequency with sufficient points per decade (use `Advanced` → `spline` if needed).
- Three algorithms are implemented:
  1. **Tikhonov regularization** (default, fast Altenbach NNLS solver)
  2. **Fisk** iterative Tikhonov variant
  3. **Gold** decomposition (often helpful for RQ-like distributions, controlled by iteration count)
- Choosing the regularization parameter $\lambda$ (*Lambda*): too small produces spurious oscillations, while too large over-smooths peaks. Use **[DRT search](#drt-search)** or `Advanced` → `drt_explore` to choose $\lambda$. (For specialized Bayesian/hierarchical DRT tools, see also [Ciucci et al., DP-DRT](https://github.com/ciuccislab/DP-DRT).)

Example DRT fit (experimental `Zr`/`Zi` as red/blue dots, reconstructed `Zr`/`Zi` as solid lines, and relaxation times in green):

![DRT calculation example](help/images/drt_calc_RCRC_1k_3_5microF_80_20p_simulated.PNG)

Only the first selected dataset is displayed on the DRT graph. Hovering over the graph (or right-clicking → *Description and Tip*) displays estimated RC values derived from $R_{\text{pol}}$ and peak areas, which serve as convenient starting guesses for circuit fitting.

### DRT search
Searches for an optimal regularization parameter $\lambda$ on the first active dataset, plotting the mean squared error (MSE) between experimental and DRT-reconstructed `Zr` alongside variance (following [Boukamp / Žic et al.](https://chemistry-europe.onlinelibrary.wiley.com/doi/full/10.1002/celc.201901863)):

![DRT parameter search](help/images/params_drt_alten.PNG)

The red cursor highlights the proposed optimum at the MSE minimum; drag the cursor to choose a different $\lambda$ (or iteration count when using Gold). See also `drt_explore` under **Advanced**.

### Clone the parameters to all
Copies the displayed circuit parameters to **all** loaded datasets (useful for setting starting guesses before batch fitting).

### Clone the parameters to active
Copies the parameters of the first selected dataset to all currently selected datasets.

### Report active datasets
Generates an HTML report (saved in your temporary folder and opened in your browser) containing the circuit model, initial and fitted parameters, standard errors, and 5 plot images per dataset. A warning is shown before generating huge reports (e.g., thousands of datasets).

### Save active parameters
Exports fitted parameter values for all selected datasets to a delimited table file. Datasets that have not been fitted produce blank parameter rows.

### Save data
Exports all active datasets sequentially into a single multi-column text file using the delimiter selected on the **Parameters** page.

### Save project, xml
Saves all loaded datasets, models, fitted parameters, and DRT results into an XML project file.
*Note: Project XML files created prior to `5.1.79` use an older schema and cannot be loaded in `5.1.79+`.*

### Help
Opens this GitHub documentation page in your default browser.

### Exit
Closes Yappari.

---

## Advanced
Additional utilities and batch controls kept separate from the main **Action** menu:

- `read_config`: Reloads startup defaults (fit method, iterations, etc.) from `/config/_yappari_configuration.xml`.
- `save_config`: Saves current **Parameters** page settings as defaults in `/config/_yappari_configuration.xml`.
- `read_project`: Same as `Read data` → `Read project, xml`.
- `save_project`: Same as `Action` → `Save project, xml`.
- `save_custom_definition_file`: Interactive helper to create and save a Custom XML data-format template.
- `change_parameters_default_values`: Modifies default initial values and lower/upper bounds for circuit elements in `/config/*.xml` (requires administrator privileges if installed in a protected folder).
- `drt_search`: Scans $\lambda$ (log-spaced) or Gold iterations across a user-defined interval and shows the MSE optimization window.
- `drt_explore`: Computes and plots a 3D surface of DRT curves across a range of $\lambda$ (or Gold iterations):

  ![DRT explore lambda 3D](help/images/explore_lambda.png)

- `fit_selected_datasets`: Equivalent to the **Fit selected** button.
- `global_fit_selected_datasets`: Fits a **single shared set of circuit parameters** simultaneously across all selected datasets, starting from the first selected dataset's parameters.
- `add noise to z`: Adds up to $X\%$ uniform random noise to `Z`, `Zr`, `Zi`, or frequency for testing/benchmarking.
- `negate_zi`: Flips the sign of `Zi` after importing files that store $-\text{Im}(Z)$ instead of $+\text{Im}(Z)$.
- `spline`: Resamples active datasets onto a logarithmically spaced frequency grid (creates new datasets; helpful before DRT or Z-HIT, though avoid heavy upscaling on noisy data).
- `smooth`: Applies Savitzky–Golay smoothing with user-defined window/polynomial parameters, creating new datasets prefixed with `sm_`.
- `average`: Averages `Zr` and `Zi` across selected datasets measured at identical frequencies (for multi-dataset modeling, **Global fit** is generally preferable).
- `tweak Nyquist plots`: Adds frequency markers and annotations on Nyquist plots (introduced in `5.1.81`; see [help/tutorial_tweak_Nyquist.pdf](help/tutorial_tweak_Nyquist.pdf)). Supports up to 24 datasets simultaneously:

  ![Nyquist frequency markers](help/images/markers.png)

---

## Panels
The main workspace provides tabbed visualization/modeling panels on the left and dataset/parameter controls on the right:

![Main Yappari panel](help/images/panel77.png)

### Zr, -Zi
Displays the Nyquist plot with equal aspect scaling on both axes by default (right-click the graph to toggle Auto-axis or set manual ranges; use the top-left graph palette to zoom/pan). Clicking a legend entry customizes line/marker color and style across all 2D plots.
Up to 24 legend entries are displayed, though any number of datasets can be plotted (bounded by **Max plots** on the **Parameters** page).

### Zr, Zi, ln R, theta
Displays Bode-style frequency dependencies (real part, imaginary part, log modulus, or phase) together with fit residuals:

![Fit and residuals graph](help/images/fit_graph.PNG)

Masked points and their residuals are hidden automatically.

### 3D plot
Displays a 3D waterfall/scatter view (`Nyquist`, `Zr`, `Zi`, or fit residuals) across multiple active datasets — helpful for spotting temperature/time trends or systematic fit deviations across tens or hundreds of spectra. Right-click to open *3D Plot Properties*. To keep rendering responsive on large batches (>200–300 datasets), adjust **Max plots** on the **[Parameters](#parameters)** page to decimate the plotted subset:

![3D Zi residuals plot](help/images/Zidiff_3D.PNG)

### Model
Build an equivalent circuit by clicking any of the 10 slots in the circuit grid (up to 18 total model parameters are displayed on the right panel):

![Circuit model editor](help/images/page_model.PNG)

Element icons are stored as 150×100 PNG images in `/models` and can be customized cosmetically without affecting calculations.

### Elements
Supported elements include Resistor, Capacitor, Inductor, Constant Phase Element (CPE), Zarc (RQ), simple Randles, Randles with kinetics and diffusion, Warburg (semi-infinite linear, short, and long), Gerischer, Havriliak–Negami, and composite sub-circuits:

![Available circuit elements](help/images/circuit.PNG)

Exact impedance equations for every element are listed in [help/theory.md](help/theory.md).

### Create a model
A circuit becomes active once a complete, non-shorted current path exists between its terminals, illuminating the **valid** LED indicator and populating its parameters on the right side.

- Modifying a parameter updates the simulated curve immediately (you can also scroll the mouse wheel inside a parameter box to tune values interactively).
- If multiple datasets are selected, the parameters of the first selected dataset are shown, and manual edits apply to all selected datasets.
- Parameter names begin with the slot index (`0`–`9`). For example, two Zarcs placed in slots `4` and `5` (with jumper contacts closing the path in slots `0` and `6`) expose `4ZARR`, `4ZARQ`, `4ZARN` and `5ZARR`, `5ZARQ`, `5ZARN`:

![Model parameter values](help/images/param_values.PNG)

Fixing `N = 1` on a Zarc reduces it to an ideal parallel RC element; for $n \approx 1$, the equivalent capacitance is $C = (R \cdot Q)^{1/n} / R$. Composite elements use internal prefixes such as `2MR1D`, `2MQ2D`, `2MW6D` (slot `2`, followed by `R` = resistor, `Q` = CPE, `W` = Warburg, numbered left-to-right, top-to-bottom).

---

## Parameters
Controls global import/export delimiters, optimization methods, weighting, and plotting limits. Startup values are read from `/config/_yappari_configuration.xml`, while default element bounds live in `/config/*.xml` (editable manually or via `Advanced` → `change_parameters_default_values`).

![Parameters panel](help/images/parameters77.png)

### Datafile separator
Sets the field delimiter (`TAB`, `space`, `,`, or `;`) used when importing **3 columns** / **MFLI, csv** files and when exporting data via **Save data**. Ignored for formats with built-in or Custom XML definitions.

### Fit method
Four non-linear optimization algorithms are available:
1. **Trust-Region Dogleg (TRDL)** *(default — robust with box constraints)*
2. **Nelder–Mead**
3. **Constrained Levenberg–Marquardt**
4. **Unconstrained Levenberg–Marquardt** *(computes relative Standard Errors in % from the diagonal of the covariance matrix)*

Parameter bounds for constrained solvers can be adjusted per session on this panel or permanently via `/config/*.xml` (`Advanced` → `change_parameters_default_values`). Because EIS fitting is non-linear, tune starting values close to the spectrum before running the optimizer.

### Weight
Selects the least-squares weighting factor $w$:
- `equal`: $w = 1$ (unweighted)
- `|Z|`: $w = 1 / |Z|$ *(recommended for wide impedance dynamic ranges)*
- `|Z|^2`: $w = 1 / |Z|^2$ *(proportional weighting; theoretically optimal for constant relative error, but if $|Z|$ exceeds $1\text{–}2\text{ M}\Omega$, $w \le 10^{-12}$ can ill-condition the Jacobian and yield `NaN` — switch to `|Z|` in that case)*

### Fit termination
Sets maximum iterations (default `2500`, also used by Fisk and Gold DRT solvers) and convergence stop tolerance (default `1E-18`).

### Simulation limits
Defines the start/stop frequencies and point count used by `Action` → `Simulate spectrum`.

### Decimate / Max plots
Caps the number of datasets drawn simultaneously on 2D and 3D graphs (excluding DRT, which always shows only the first active dataset). If 500 datasets are selected and **Max plots** is `100`, Yappari plots 100 evenly spaced datasets so trends remain clear without freezing the UI, while mathematical operations (**Fit selected**, **Mask**, **Delete points**, etc.) still process **all 500 selected datasets**.

### DRT
Selects the DRT solver (`Tikhonov`, `Fisk`, or `Gold`) and input impedance component (`Re`, `Im`, or combined). See [help/theory.md](help/theory.md) for details.

---

## About
Displays version metadata and serves as the startup landing tab.

## Datasets
Lists all datasets currently in memory. Supports single click, `Ctrl`+click, `Shift`+click, `Ctrl+A` (select all), `Delete` (remove selected), inline renaming, and drag-and-drop reordering.

## Fit selected
Fits the checked circuit parameters across all selected datasets (requires a **valid** circuit and loaded data).
For batch series sharing the same equivalent circuit (see [help/fit_multiple.pdf](help/fit_multiple.pdf)):
1. Select a single representative dataset, adjust starting guesses manually, and fit a few parameters first before freeing the rest.
2. Run **Action** → **Clone the parameters to all**.
3. Press `Ctrl+A` and click **Fit selected** to fit the entire series.

Fit quality is reported via $R^2$ and reduced weighted chi-squared (for nuances on $\chi^2$ in non-linear models, see Andrae et al., *"Dos and don'ts of reduced chi-squared"*, referenced in [help/theory.md](help/theory.md)). Yappari minimizes the weighted sum of squared errors:

$$\chi_w^2 = \sum w \cdot (Y_{\text{obs}} - Y_{\text{calc}})^2$$

where $w$ is the user-selected weight (`1`, `1/|Z|`, or `1/|Z|^2`). The reported reduced chi-squared is:

$$\chi_{\nu}^2 = \frac{\chi_w^2}{\text{DOF}}$$

with degrees of freedom $\text{DOF} = N_{\text{points}} - N_{\text{fitted parameters}}$.

---

**[Launch the new browser version — Yappari JS](https://nitad54448.github.io/yappari_js/index.html)** · **[Yappari JS Repository](https://github.com/nitad54448/yappari_js)** · **[Legacy 5.1 Repository](https://github.com/nitad54448/yappari-5-1)**
