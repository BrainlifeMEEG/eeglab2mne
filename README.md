<h1 align="center">EEGLAB to mne/raw</h1>

<p align="center">
  Converts EEG data in EEGLAB format (.set) to an MNE-Python Raw (.fif) file.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.633"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.633-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts EEG data in EEGLAB format (.set) to an MNE-Python Raw (.fif) file.**

Reads the EEGLAB `.set` file with `mne.io.read_raw_eeglab` (default options; if the samples are stored in a separate `.fdt` file, MNE looks for it next to the `.set` file) and saves the result as `raw.fif`, together with an HTML QC report built with `mne.Report` (raw data summary and the `raw.info` channel information). `product.json` summarises the recording (channel types, sampling frequency, duration, digitised head points, filters, projectors). Use it as the first step to bring EEGLAB recordings into MNE-based brainlife pipelines. It needs an EEGLAB `.set` file.

| | |
|---|---|
| **Inputs** | `neuro/eeg/eeglab` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.633](https://doi.org/10.25663/brainlife.app.633) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `set` | `neuro/eeg/eeglab` | yes | EEGLAB `.set` file to convert. A blank or missing `set` stops the App with an error message in `product.json`. Of the datatype's other files (`.fdt`, BIDS sidecars) the code reads only the `.set` path; MNE finds a separate `.fdt` next to it. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tags `eeg`, `eeglab`, `converted`) | Converted MNE Raw data (`raw.fif`). |
| `out_report` | `report/html` | HTML QC report with the raw data summary and the channel information (`report.html`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.633](https://doi.org/10.25663/brainlife.app.633), choose the `neuro/eeg/eeglab` dataset (`set`) from your project and press **Execute**. The converted data are saved to your project as `neuro/meeg/mne/raw` (`raw.fif`).

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/eeglab2mne.git
   cd eeglab2mne
   ```

2. Create `config.json` with the path to your input:

   ```json
   {
       "set": "/path/to/sub-01_task-example_eeg.set"
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The converted data are written to `out_dir/raw.fif`, the report to `out_report/report.html`, and `product.json` to the current directory.

## Configuration Parameters

The App has no processing parameters; its only config key is the input path `set`. `load_config()` converts a blank value to `None`, and the App then stops with an error message in `product.json` instead of converting anything. Any other key present in `config.json` (the brainlife.io registration also maps `fdt`, `channels`, `electrodes`, `coordsystem`, `events` and `events_json`) is not read.

| key | type | default | description |
|---|---|---|---|
| `set` | string | `required` | Path to the EEGLAB `.set` file to convert. |

## Technical Details

Conversion uses `mne.io.read_raw_eeglab` with its default arguments; no channel renaming, montage change, event extraction or filtering is applied by the App, so the output carries the channels, annotations and metadata that MNE reads from the EEGLAB file.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- EEGLAB to mne/raw. brainlife.io App. [doi:10.25663/brainlife.app.633](https://doi.org/10.25663/brainlife.app.633)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
