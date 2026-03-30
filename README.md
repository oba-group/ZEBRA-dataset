ZEBRA-Dataset
==================

This repository hosts the dataset that accompanies the ZEBRA-Prop property-prediction model. It contains non-magnetic crystalline materials filtered for thermodynamic and vibrational stability, along with accompanying CIFs, target-property tables, precomputed descriptors, and summary figures for machine-learning experiments.

Dataset at a Glance
-------------------
- 2,202 materials entries stored in [data/id_prop/id_prop.csv](data/id_prop/id_prop.csv) (one row per material).
- CIF for every entry in [data/cif/](data/cif/) named as `{row_id}_{formula}.cif` (row_id matches the `id` column).
- Target properties: direct band gap (`nsc_ddhybrid_direct_gap`, eV), formation energy (eV/atom), electronic and ionic dielectric constants, and their log10 values.
- Auxiliary per-target splits in [data/id_prop/](data/id_prop/) (e.g., `id_prop_band_gap.csv`, `id_prop_formation_energy.csv`) keyed by `id` for quick ML ingestion.
- Precomputed composition and structure descriptors generated with matminer are provided in [data/descriptor/](data/descriptor/).

Schema (id_prop.csv)
--------------------
- `file_name`: source JSON file identifier in the upstream database.
- `formula`: reduced chemical formula.
- `mp_id`: Materials Project identifier from the source record.
- `formation_energy`: formation energy (eV/atom).
- `nsc_ddhybrid_direct_gap`: hybrid-DFT direct band gap (eV).
- `epsilon_electronic_avg`, `epsilon_ionic_avg`: averaged dielectric constants.
- `log10_epsilon_electronic_avg`, `log10_epsilon_ionic_avg`: base-10 logs of the above.
- `id`: unique row key used for filenames.
- `cif_file`: relative path to the corresponding CIF in `data/cif/`.

Repository Layout
-----------------
- [data/id_prop/](data/id_prop/): master table (`id_prop.csv`) and per-target CSVs keyed by `id`.
- [data/cif/](data/cif/): CIFs with oxidation states embedded when available.
- [data/descriptor/](data/descriptor/): matminer-based feature tables for composition, symmetry, orbitals, packing, and oxidation-state-derived attributes.
- [data/histgrams/](data/histgrams/): histogram PDFs for quick distribution inspection.
- [data/dataset_composition.png](data/dataset_composition.png): summary figure of elemental coverage.

License
-------
This dataset is released under the [Creative Commons Attribution 4.0 International License](LICENSE) (`CC BY 4.0`). If you reuse or adapt the dataset, provide appropriate attribution to the paper and this repository.

Citation
--------
Please cite the ZEBRA-Prop paper and this repository when using this dataset. If you build on these files in derivative works, note the filtering rules above so results remain comparable.

```bibtex
@article{yamamoto2026zebraprop,
  title = {ZEBRA-Prop: A Zero-Shot Embedding-Based Rapid and Accessible Regression Model for Materials Properties},
  author = {Yamamoto, Ryoma and Takahashi, Akira and Terayama, Kei and Kumagai, Yu and Oba, Fumiyasu},
  journal = {arXiv preprint arXiv:2603.26060},
  year = {2026},
  doi = {10.48550/arXiv.2603.26060},
  url = {https://arxiv.org/abs/2603.26060}
}
```

The descriptors in [data/descriptor/](data/descriptor/) were generated with matminer. If you use these descriptor tables, please also cite:
```bibtex
@article{ward2018matminer,
  title = {Matminer: An open source toolkit for materials data mining},
  author = {Ward, Logan and Dunn, Alexander and Faghaninia, Alireza and Zimmermann, Nils E. R. and Bajaj, Sarbajit and Wang, Qi and Montoya, Joseph H. and Chen, Jiming and Bystrom, Kyle and Dylla, Maxwell and Chard, Kyle and Asta, Mark and Persson, Kristin and Snyder, G. Jeffrey and Foster, Ian and Jain, Anubhav},
  journal = {Computational Materials Science},
  volume = {152},
  pages = {60--69},
  year = {2018},
  doi = {10.1016/j.commatsci.2018.05.018}
}
```
