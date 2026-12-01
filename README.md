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
- **Tested** with lcls-lattice `91cffb3` and the S3DF copy (PyTorch 2.15): the Twiss parameters at the undulator entrance agree with Bmad/Tao within 0.3 % in β and 0.01 in α.
- **Lattice:** converted from the Bmad files, because the pre-converted `cheetah/nc_hxr.json` in lcls-lattice is outdated (2024 quad strengths).
- **FEL surrogate:** `fel_surrogate/` is `lume_torch/model` from [JenFMorgan/FEL_lume_model](https://github.com/JenFMorgan/FEL_lume_model) (commit `9f60185`), loaded with [LUME-torch](https://github.com/lume-science/lume-torch).
  - The notebook sets α, β and normalized emittance (assumed, as in Genesis 4) in x and y; chirp, taper, ustart and beam_length keep their defaults.
  - Inputs are not range-checked. Her training data covers taper ≤ 0.04 and mostly chirp −5 to 0 MeV/m, but the defaults are 0.1 and −10 MeV/m: confirm these settings with her.
  - Pulse energy and peak intensity are predicted well (R² 0.73–0.99 on her test data); bandwidth and photon energy less so (R² < 0 on her broader test set).
- **Warnings:** the first cell hides ~3,400 harmless warnings from the Bmad import (features Cheetah does not model) and PyTorch deprecation notices.
- **Changing magnets:** quads with a superimposed BPM are split in two (e.g. `qem3_split_0`, `qem3_split_1`): set both halves. Assign each attribute at most once between `track()` calls, as Cheetah ≥ 0.8 can otherwise reuse a stale transfer map.
