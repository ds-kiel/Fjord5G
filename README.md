# Fjord5G: A Comprehensive 5G Dataset for Coastal Maritime Connectivity

The [paper](https://doi.org/10.1109/VTC2025-Spring65109.2025.11174898) was published at the 2025 IEEE 101st Vehicular Technology Conference: [VTC2025-Spring](https://events.vtsociety.org/vtc2025-spring).
The dataset is available at [Zenodo](https://doi.org/10.5281/zenodo.14627352). 

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14627352.svg)](https://doi.org/10.5281/zenodo.14627352)

<p align="center">
  <img src="figures/fjord5g-map.png" alt="Map of 5G signal quality in the Kiel Fjord" width="420">
</p>

*Measurement region in the Kiel Fjord: CQI coverage of 5G router #1. The color shows the mean Channel Quality Indicator (CQI, 0-15) per square.*

## Overview

The Fjord5G is a 5G dataset for coastal maritime connectivity research. We conduct an extensive measurement campaign aboard research and public ferries in the Kiel Fjord, Germany, collecting GPS-located cellular data along maritime routes. These measurements cover the network conditions encountered in coastal and near-shore regions and provide insights into metrics such as signal strength, modulation, and bandwidth. The resulting dataset includes cellular measurements at a sampling rate of 1 Hz from two mobile network operators, four 5G routers, and two ferries for up to 12 months per router.

## Repository Structure

| Path | Content |
|---|---|
| `data-analysis.ipynb` | General analysis of the dataset |
| `analysis-*.ipynb` | Correlations, ECDFs, coverage squares, and violin plots |
| `network_maps.py` | Map functions |
| `HTML-Maps/` | Interactive coverage maps |
| `plots/` | Plots created by the notebooks |

## Getting Started

1. Clone this Git repository to your local machine using the following command:

```
git clone https://github.com/ds-kiel/Fjord5G.git
cd Fjord5G
```

2. Create a virtual Python environment (e.g. using pyenv)

```
curl https://pyenv.run | bash
pyenv install 3.13
pyenv virtualenv 3.13 Fjord5G
```

3. Install the necessary Python packages by running:

```
pip install -r requirements.txt -U
```

4. Download the dataset from [Zenodo](https://doi.org/10.5281/zenodo.14627352) into the `data` folder

5. Analyze the data with the supplied Jupyter Notebooks

## Citation

B. Denizer, N. Dohse and O. Landsiedel, "Fjord5G: A Comprehensive 5G Dataset for Coastal Maritime Connectivity," 2025 IEEE 101st Vehicular Technology Conference (VTC2025-Spring), Oslo, Norway, 2025, pp. 1-5
```bibtex
@INPROCEEDINGS{11174898,
  author={Denizer, Birkan and Dohse, Nils and Landsiedel, Olaf},
  booktitle={2025 IEEE 101st Vehicular Technology Conference (VTC2025-Spring)}, 
  title={Fjord5G: A Comprehensive 5G Dataset for Coastal Maritime Connectivity}, 
  year={2025},
  volume={},
  number={},
  pages={1-5},
  keywords={Antenna measurements;Vehicular and wireless technologies;5G mobile communication;Transfer learning;Sea measurements;Interference;Bandwidth;Predictive models;Data models;Vehicle dynamics;Dataset;coastal;maritime;LTE;5G;machine learning;QoS prediction;remote control;autonomous ferry},
  doi={10.1109/VTC2025-Spring65109.2025.11174898}}
```

## License

- **Code** (Python files and Jupyter Notebooks): [MIT License](LICENSE)
- **Dataset, maps, and figures**: [Creative Commons Attribution 4.0 International License](LICENSE-DATA)

Third-party material keeps its own terms: Map data is from [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
