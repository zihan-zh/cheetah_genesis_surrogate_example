# LCLS Cu linac: Cheetah optics → Genesis FEL surrogate

[`lcls_cheetah_fel_surrogate.ipynb`](lcls_cheetah_fel_surrogate.ipynb) converts the LCLS Cu HXR Bmad lattice to [Cheetah](https://github.com/desy-ml/cheetah), tracks the design optics from OTR2 to the undulator entrance (ENDLTUH), and feeds the Twiss parameters there to J. Morgan's Genesis FEL surrogate.

## Setup

```bash
conda env create -f environment.yml
conda activate lcls-cheetah-fel
python -m ipykernel install --user --name lcls-cheetah-fel  # optional: Jupyter kernel

export LCLS_LATTICE=/path/to/lcls-lattice  # clone of https://github.com/slaclab/lcls-lattice; on S3DF: /sdf/group/ad/sw/scm/repos/optics/lcls-lattice
jupyter lab lcls_cheetah_fel_surrogate.ipynb
```

## Notes

- **Cheetah:** released versions (≤ 0.8.4) cannot read the current lcls-lattice, so `environment.yml` installs Cheetah `master` (commit `73c4f86`). Switch to `cheetah-accelerator>=0.8.5` once it is released.
- **FEL surrogate:** `fel_surrogate/` is `lume_torch/model` from [JenFMorgan/FEL_lume_model](https://github.com/JenFMorgan/FEL_lume_model) (commit `9f60185`), loaded with [LUME-torch](https://github.com/lume-science/lume-torch). The notebook sets α, β and normalized emittance in x and y; chirp, taper, ustart and beam_length keep their defaults.
- **Changing magnet strengths:** each quadrupole is split into two halves (`<name>_split_0`, `<name>_split_1`); set `k1` [1/m²] on both, then track again, e.g. `segment.qem3_split_0.k1 = segment.qem3_split_1.k1 = torch.tensor(-0.6)`.
