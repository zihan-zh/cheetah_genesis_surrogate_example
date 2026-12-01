# LCLS Cu linac: Cheetah optics → Genesis FEL surrogate

The notebook [`lcls_cheetah_fel_surrogate.ipynb`](lcls_cheetah_fel_surrogate.ipynb)

1. converts the LCLS normal-conducting (Cu) HXR Bmad lattice (`cu_hxr`) to [Cheetah](https://github.com/desy-ml/cheetah),
2. tracks the design optics from OTR2 to the HXR undulator entrance (ENDLTUH),
3. feeds the Twiss parameters and emittance there to a Genesis-trained neural-network surrogate, which predicts the FEL pulse energy, bandwidth, peak intensity and photon energy.

## Setup

```bash
conda env create -f environment.yml
conda activate lcls-cheetah-fel
python -m ipykernel install --user --name lcls-cheetah-fel  # optional: register the env as a Jupyter kernel

export LCLS_LATTICE=/path/to/lcls-lattice  # clone of https://github.com/slaclab/lcls-lattice
jupyter lab lcls_cheetah_fel_surrogate.ipynb
```

## Notes

- **Cheetah version:** the Bmad importer of the released Cheetah versions (≤ 0.8.4) cannot parse the current lcls-lattice, so `environment.yml` pins Cheetah `master` (commit `73c4f86`, 0.8.5-dev). Switch to `cheetah-accelerator>=0.8.5` once it is released.
- **Tested with** lcls-lattice `91cffb3` (2026-11-17, saved notebook outputs) and `120cc5c`, using Python 3.12, PyTorch 2.15 (CPU) and BoTorch 0.17. At the undulator entrance Cheetah and Bmad (Tao) agree within 0.3 % in β and 0.01 in α.
- **FEL surrogate** (`fel_surrogate/`): by J. Morgan, from [JenFMorgan/FEL_lume_model](https://github.com/JenFMorgan/FEL_lume_model) (`archive/FEL_lume_model/model`, commit `9f60185`).
  - Inputs: αx, αy, βx, βy [m], normalized emittances εn,x and εn,y [m], and taper.
  - Outputs: pulse energy [µJ], bandwidth [eV], peak intensity [arb. u.] and photon energy [eV].
  - Training range: αx ∈ [−2.5, 1], αy ∈ [1, 2.5], βx,y ∈ [5, 30] m, εn ∈ [0.1, 1] µm, taper ∈ [0, 0.06]. Outside this range the surrogate extrapolates.
  - The beam energy is not a surrogate input, so the two models are coupled only through the Twiss parameters, emittance and taper.
  - Newer surrogates, with more inputs and in LUME-torch format, are available in the same repository.
- **Cheetah ≥ 0.8 transfer-map cache:** assign each element attribute at most once between two `track()` calls. Assigning it twice can return a stale transfer map.
