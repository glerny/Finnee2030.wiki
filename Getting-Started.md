# Getting Started with Finnee 2024

Finnee 2030 is a Matlab toolbox designed for untargeted analysis of LC-HRMS datasets with MS1 scans acquired as continuous profile scans. This toolbox improves feature extraction accuracy by working on profile scan data as opposed to centroid scans, which often leads to lost information. Finnee 2030 is optimized to process large-scale metabolomics datasets efficiently and supports parallel processing.

Before starting your analysis, understand the required data format and how to convert your raw data accordingly.

## mzML File Format

### What is mzML?

The **mzML** file format is an open, XML-based standard format for MS (mass spectrometry) data developed by the Proteomics Standards Initiative. It stores raw spectral data along with detailed metadata describing the instrument, acquisition methods, and scan properties.

### Why mzML for Finnee 2030?

- mzML supports both **profile** and **centroid** spectral data; however, Finnee 2030 works best with **profile data** because it preserves the full high-resolution spectrum by recording multiple data points per ion peak.
- The format is vendor-neutral and widely supported by many MS software tools.
- Using mzML ensures your data can be easily shared and reproducibly analyzed.

### Key Features of mzML

- XML structure allowing extensibility and rich metadata annotation.
- Supports binary encoding for efficient storage of spectral data.
- Compatible with spectral processing tools and pipelines.

## Conversion to mzML Using msConvert

### Why Convert to mzML?

Most mass spectrometers output raw data in proprietary formats (`.raw`, `.wiff`, `.d`, etc.) that Finnee 2030 cannot read. Hence, converting these files into mzML is a required first step in the analysis workflow.

### About msConvert

**msConvert** is a free, open-source conversion tool from the ProteoWizard software suite that converts proprietary raw MS data files into open formats including mzML.

### Installation

- Download ProteoWizard from the official website: https://proteowizard.sourceforge.io/download.html
- Follow installation instructions based on your operating system.

### Using msConvert

You can run msConvert via:
- **Graphical User Interface (GUI):** Easy for beginners with menus to select files, choose output formats, and apply filters.
- **Command Line Interface (CLI):** Suitable for batch processing or scripting.

### Recommended Settings for Finnee 2030

- **Keep profile data:** Do not centroid scanning data during conversion to preserve raw profile information.
- **Apply peak picking** NONE; Finnee 2024 processes profile scans directly.
- Preserve full metadata for reproducibility.

### Additional Tips

- Validate converted mzML files with visualization tools such as MSConvert GUI or Skyline to ensure data integrity.
- Consistently name your mzML files for easy batch processing.

# Data Architecture of Finnee 2030

Finnee 2030 has been designed around key objectives of transparency, error analysis, and flexibility for untargeted analysis of LC-HRMS MS1 datasets acquired as profile scans. Its data architecture is optimized to process large-scale metabolomics datasets while preserving high-resolution profile information and enabling independent, parallel file processing.

## Core Data Structure Overview

For each raw mzML input file, Finnee creates a user-named folder with the extension `.fin`. Inside this folder, the main components include:

- `AcquisitionData.mat`: Contains all metadata from the original mzML acquisition file.
- `myFinnee.mat`: A MATLAB object that archives all transformations applied to the original data and stores processing parameters.

Within the `.fin` folder, a subfolder `Dataset0` holds the data related to the original MS scans as acquired by the instrument:

- `infoDataset.mat`: Contains dataset metadata (creation date, creation options, labels, units) and information needed to load binary spectral data.
- `Profiles.dat`: Binary file storing profile scan data of all MS scans with descriptors for each scan (total intensity, maximum intensity), enabling derivation of total ion profile (TIP) and base peak profile (BPP).
- `Scans/`: Subfolder containing individual binary files `ScanX.dat`, each representing an individual MS scan with size info stored in `Profiles.dat` for rapid access.

This modular structure allows efficient access and processing of profile scan data by files, minimizing memory needs and facilitating independent file operations.

## Key Data Transformations and Datasets

Finnee uses a series of datasets representing different stages of data processing. Each transformation step creates a new dataset folder (`Dataset1`, `Dataset3`, etc.) with the same internal file structure as `Dataset0`, allowing comparisons between stages and assessment of data loss.

### Dataset0: Raw MS Scans

- Contains unprocessed profile scan data as recorded by the instrument.
- Provides the starting point with scan metadata and intensity profiles.
While Finnee is targeting X-HRMS data files with profile MS scans recorded as continuous mode, 

### Dataset1 to Datasetx
NOT IMPLEMENTED YET; SEE FINNEE2024