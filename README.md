# LCLS Cu linac: Cheetah optics → Genesis FEL surrogate

The notebook [`lcls_cheetah_fel_surrogate.ipynb`](lcls_cheetah_fel_surrogate.ipynb)

1. converts the LCLS normal-conducting (Cu) HXR Bmad lattice (`cu_hxr`) to [Cheetah](https://github.com/desy-ml/cheetah),
2. tracks the design optics from OTR2 to the HXR undulator entrance (ENDLTUH),
3. feeds the Twiss parameters and emittances there to J. Morgan's Genesis-trained neural-network surrogate, which predicts the FEL pulse energy, bandwidth, peak intensity and photon energy.

## Setup

```bash
conda env create -f environment.yml
conda activate lcls-cheetah-fel
python -m ipykernel install --user --name lcls-cheetah-fel  # optional: register the env as a Jupyter kernel

export LCLS_LATTICE=/path/to/lcls-lattice  # clone of https://github.com/slaclab/lcls-lattice (on S3DF also: /sdf/group/ad/sw/scm/repos/optics/lcls-lattice)
jupyter lab lcls_cheetah_fel_surrogate.ipynb
```

## Notes

- **Cheetah version:** the lcls-lattice Bmad files are valid (Bmad/Tao reads them), but the Bmad importer of every released Cheetah (≤ 0.8.4) fails on them, e.g. on overlays with `var` lists and on attribute expressions such as `l = dbsy52c[l]-dbsy52c1[l]`. Therefore `environment.yml` pins Cheetah `master` (commit `73c4f86`, 0.8.5-dev). Switch to `cheetah-accelerator>=0.8.5` once it is released.
- **Tested with** lcls-lattice `91cffb3` (2026-11-17, saved notebook outputs; same `bmad/` and `cheetah/` content as release `2026.11.10`), `120cc5c`, and the S3DF release copy. Software: Python 3.12, PyTorch 2.15 (CPU) and LUME-torch 3.0. At the undulator entrance Cheetah and Bmad (Tao) agree within 0.3 % in β and 0.01 in α.
- **Pre-converted lattice:** lcls-lattice also ships `cheetah/nc_hxr.json`. It includes PV aliases and loads with Cheetah ≥ 0.8.3, but as of release `2026.11.10` it is out of date:
  - Its quadrupole strengths are those of the April 2024 lattice; 43 of them have changed since.
  - It has no cavity type, so all cavities load as standing wave instead of traveling wave.

  As a result, βx and βy at the undulator entrance come out 6 % and 4 % below the Bmad design, so this example converts the Bmad lattice directly.
- **FEL surrogate** (`fel_surrogate/`): J. Morgan's single-network model from [JenFMorgan/FEL_lume_model](https://github.com/JenFMorgan/FEL_lume_model) (`lume_torch/model`, commit `9f60185`, the latest as of December 2026), loaded with [LUME-torch](https://github.com/lume-science/lume-torch).
  - Inputs: `alphax`, `alphay`, `betax`, `betay` [m], `emitx`, `emity` [m], `chirp` [MeV/m], `taper`, `ustart` and `beam_length` [m]. The notebook lists their defaults and ranges.
  - The notebook sets the Twiss parameters and Cheetah's normalized emittances. The 0.1–1 µm emittance range implies normalized emittance, as in Genesis 4. The other four inputs keep their defaults.
  - Outputs: pulse energy [µJ], bandwidth [eV], peak intensity [arb. u.] and photon energy (`peak_energy`) [eV].
  - The model does not check input ranges; outside them it extrapolates. Jenny's training-input histograms (`input_histograms.png` in her repository) show taper only up to ≈ 0.04 and chirp mostly between −5 and 0 MeV/m. Check with her before relying on the defaults (taper 0.1, chirp −10 MeV/m).
  - Accuracy (R² on Jenny's test data for pulse energy / peak intensity / photon energy / bandwidth):

    | Test set | Pulse energy | Peak intensity | Photon energy | Bandwidth |
    |---|---|---|---|---|
    | 20 samples, from her example notebook | 0.99 | 0.97 | 0.91 | −0.09 (0.97 without one outlier) |
    | 50 samples, spanning the full input ranges | 0.84 | 0.73 | −3.1 | −1.0 |

    Treat bandwidth and photon-energy predictions with caution.
  - The beam energy is not a surrogate input, so Cheetah and the surrogate are coupled only through the Twiss parameters and emittances.
  - The repository also provides a 10-network ensemble (`lume_torch_ensemble/`) with an uncertainty estimate. It needs a custom wrapper and is not used here.
  - Up to commit `e58c513` this example used the older 7-input model (`archive/FEL_lume_model/model`).
- **Warnings:** the first notebook cell hides all Python warnings. Without that line you would see:
  - about 3,400 warnings from `Segment.from_bmad` about Bmad features Cheetah does not model. 1,960 of them are for PV-alias expressions it cannot evaluate; the rest are for wakefields, RF settings, quadrupole apertures and bend fringe types;
  - PyTorch 2.15 deprecation notices for `torch.jit` when LUME-torch and BoTorch are imported.

  None of these affect the linear optics: Cheetah agrees with Tao (see above).
- **Changing magnets:**
  - Cheetah splits an element that has another element superimposed on it. For example, QEM3 becomes `qem3_split_0` and `qem3_split_1` around BPM `bpmem3`, so set both halves.
  - With Cheetah ≥ 0.8, assign each element attribute at most once between two `track()` calls; otherwise a stale cached transfer map can be used.
