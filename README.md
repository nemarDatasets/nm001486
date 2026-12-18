[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001486-blue)](https://doi.org/10.82901/nemar.nm001486)

# Real-Time State Estimation in a Flight Simulator Using fNIRS

NEMAR BIDS-NIRS copy of a public data release (PLOS ONE S1 Dataset, doi:10.1371/journal.pone.0121279.s001), converted to SNIRF. Please cite the original release and paper.

## Dataset type: raw

- Raw continuous-wave light intensities. The paper describes its S1 Dataset as: "Raw data from COBI Studio used in this study."


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0 (PLOS ONE explicitly applies CC BY 4.0 to its supporting data S1 Dataset, doi:10.1371/journal.pone.0121279.s001).
- Ethics approvals recorded in dataset_description.json: This work was approved by the Inserm Committee of Ethics Evaluation (Comité d'Evaluation Ethique de l'Inserm-CEEI/IRB00003888). (Gateau et al. 2015, PLOS ONE, doi:10.1371/journal.pone.0121279, Methods; Europe PMC PMC4376943).


## At a glance

- 19 participant(s); 19 SNIRF recording(s); task(s): cobi; device (sidecar): fNIR Devices fnirUSB COBI; sampling 2.00401 Hz (conversion is unmodified; details in Conversion below).

## Contents of this copy

- 19 recordings from 19 participants, one each, about 28 to 31 minutes at about 2 Hz.
- The BIDS task label `cobi` is the name of the acquisition software (COBI Studio), chosen by the converter; the experiment is the flight-simulator working-memory task described in the paper. events.tsv holds only the baseline period stored in the source files.
- A `source_time` auxiliary series keeps the time column of the source file.

## Channels, optodes and units

- Device and wavelengths, from the paper: "the functional near-infrared spectrometer fNIR100 (Biopac) equipped with 16 channels. On this continuous-wave system, the optode separation was about 25 mm and two wavelengths were used, 730 nm and 850 nm." and "Each channel of the device records hemodynamics at a frequency of 2Hz".
- The device is a forehead sensor pad that yields 16 measurement channels ('optodes' in the vendor's terms). The source files number them 1 to 16 and store no emitter-detector pairing; channel <k> is written as S<k>_D<k>, where S<k> and D<k> are placeholder labels, not physical optodes, and the optode counts in the sidecars (16/16) count placeholders.
- The assignment of the source columns to 730 nm, ambient light and 850 nm follows the vendor's .nir file layout as read by the converter; the release itself has no format description.
- optodes.tsv coordinates are n/a. Units: raw intensity in device units; channels.tsv units are n/a.


## Citation and contact

Thibault Gateau, Gautier Durantin, Francois Lancelot, Sebastien Scannella, Frederic Dehais. "Real-Time State Estimation in a Flight Simulator Using fNIRS". https://plos.figshare.com/articles/dataset/_Real_Time_State_Estimation_in_a_Flight_Simulator_Using_fNIRS_/1358810.

## Source and licence

- PLOS ONE supporting information S1 Dataset (figshare item 1358810, https://doi.org/10.1371/journal.pone.0121279.s001), CC BY 4.0
- Paper: Gateau T, Durantin G, Lancelot F, Scannella S, Dehais F (2015) Real-Time State Estimation in a Flight Simulator Using fNIRS. PLOS ONE 10(3):e0121279. doi:10.1371/journal.pone.0121279. Data statement: "All relevant data are within the paper and its Supporting Information files."

## Ethics

- "This work was approved by the Inserm Committee of Ethics Evaluation (Comité d'Evaluation Ethique de l'Inserm-CEEI/IRB00003888)." (paper, Methods)

## Conversion notes

- COBI Studio .nir text files were written to SNIRF as continuous-wave amplitude (dataType 1) without signal processing.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 19 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
