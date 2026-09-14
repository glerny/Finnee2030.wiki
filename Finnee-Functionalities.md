# Finnee functionalities

Finnee2030 provides a range of capabilities for detailed, untargeted analysis of LC‑HRMS datasets acquired as continuous profile scans. It combines advanced data transformation methods, noise‑reduction strategies, and machine‑learning‑based feature filtering to generate reliable feature lists for downstream interpretation. Like most MATLAB toolboxes, Finnee2030 is organised as a collection of functions, each performing a specific task on MS<sup>1</sup> data.

In this section, the focus is on “global” functions that act on all MS scans from a complete experiment. In Finnee, MS scans from a single run are organised into datasets, each representing all spectra after a given transformation. A global function reads all MS scans from one dataset and writes the transformed scans to a new dataset, enabling a multi‑step processing pipeline that improves data quality and facilitates parallelism and quality control at each stage ([1](#References)).

---

## 1. Finnee constructor method

To start using Finnee in MATLAB, create the main Finnee object:

> myFinnee = Finnee;


A dialog will prompt you to select an mzML file, and then to choose the name and location of the folder where all data will be stored. This folder will have the `.fin` extension, and the Finnee object will be saved in it as `myFinnee.mat`. The file `AcquisitionData.mat` in this folder contains metadata extracted from the mzML file, while `Dataset1` contains the original MS<sup>1</sup> profile scans, saved as binary files in the `Scans` subfolder, with only minimal preprocessing (e.g. basic despiking if enabled).

For more information and additional options, see [Finnee constructor method](Finnee-constructor-method).

---

## 2. Interpolation to new axes

### Interpolate2D

---

## 3. Pseudo‑enhanced peak efficiency

---

## References

1. Erny G. Finnee 2024 – a Matlab toolbox for untargeted analysis of LC-HRMS datasets with MS1 scans acquired as continuous scans. [ChemRxiv. 2024; doi:10.26434/chemrxiv-2024-1zk33](https://chemrxiv.org/engage/chemrxiv/article-details/662bd5fb21291e5d1dcc6568). This content is a preprint and has not been peer-reviewed.

2. Erny G., Acunha T., Simó C., Cifuentes A., Alves A Background correction in separation techniques hyphenated to high-resolution mass spectrometry – Thorough correction with mass spectrometry scans recorded as profile spectra. Journal of Chromatography A, 2017; [doi:10.1016/j.chroma.2017.02.052](https://www.sciencedirect.com/science/article/pii/S0021967317303114).