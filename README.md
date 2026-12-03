# LCLS Cu linac: Cheetah tracking → Genesis FEL surrogate

Both notebooks convert the LCLS Cu HXR Bmad lattice to [Cheetah](https://github.com/desy-ml/cheetah), track to the undulator entrance (ENDLTUH) and feed the Twiss parameters there to J. Morgan's Genesis FEL surrogate:

- [`lcls_cheetah_fel_surrogate.ipynb`](lcls_cheetah_fel_surrogate.ipynb): design optics (Twiss parameters) from OTR2.
- [`lcls_cheetah_particle_tracking.ipynb`](lcls_cheetah_particle_tracking.ipynb): the 250 pC beam (100k macroparticles) from OTR3, including bunch compression.

## Setup

```bash
conda env create -f environment.yml
conda activate lcls-cheetah-fel
python -m ipykernel install --user --name lcls-cheetah-fel  # optional: Jupyter kernel

export LCLS_LATTICE=/path/to/lcls-lattice  # clone of https://github.com/slaclab/lcls-lattice; on S3DF: /sdf/group/ad/sw/scm/repos/optics/lcls-lattice
jupyter lab
```

## Notes

- **Cheetah:** released versions (≤ 0.8.4) cannot read the current lcls-lattice, so `environment.yml` installs Cheetah `master` (commit `73c4f86`). Switch to `cheetah-accelerator>=0.8.5` once it is released.
- **FEL surrogate:** `fel_surrogate/` is `lume_torch/model` from [JenFMorgan/FEL_lume_model](https://github.com/JenFMorgan/FEL_lume_model) (commit `9f60185`), loaded with [LUME-torch](https://github.com/lume-science/lume-torch). The notebooks set α, β and normalized emittance in x and y; chirp, taper, ustart and beam_length keep their defaults.
- **Particle tracking:** `beams/otr3_250pC_100k.h5` is lcls-lattice's standard 250 pC beam (`bmad/beams/OTR2_250pC_rescaleto540um_solGTF1M_flat_scattered_20keV_100k.beam0`) drifted to OTR3 with Bmad. Use `drift_kick_drift` or `second_order` tracking: Cheetah's default `linear` maps miss chromatic effects. Cheetah has no wakefields, CSR or ISR. Compared with Bmad without these effects, it reproduces the bunch length and energy spread to within 1 %; with the linac wakes, Bmad compresses the beam further (σt ≈ 23 fs instead of 59 fs).
- **Changing magnet strengths:** each quadrupole is split into two halves (`<name>_split_0`, `<name>_split_1`); set `k1` [1/m²] on both, then track again, e.g. `segment.qem3_split_0.k1 = segment.qem3_split_1.k1 = torch.tensor(-0.6)`.
