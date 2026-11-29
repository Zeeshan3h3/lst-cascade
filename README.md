# lst-cascade

Confidence-routed multimodal cascade for 7-day land surface temperature (LST) forecasting over North India.
Extension of Rajarajan & Kumar (2026) from MNIST to real-world regression. Nano-Intelligence Lab, IIT Roorkee.

## Layout

| Path | What lives there |
| --- | --- |
| `configs/config.yaml` | S0: every setting (region, years, blocks, windows, targets, channels) |
| `configs/pilot_cells.csv` | The 20 Phase 0 pilot cells |
| `notebooks/` | `LST_Phase0_ERA5_pilot.ipynb` (download, clean, climatology, H0, baselines) |
| `data/bronze`, `silver`, `gold` | Raw downloads / cleaned daily tables / training windows (not in git) |
| `src/ingest`, `src/data`, `src/models`, `src/train`, `src/eval` | Pipeline code, added from Phase 0 step 8 onwards |
| `reports/` | Figures and tables for Prof. Kumar |

## Phase 0 status

- [ ] 1. Accounts: Earth Engine, NASA Earthdata, Copernicus CDS, Colab, GitHub
- [ ] 2. config.yaml with Prof. Kumar's decisions
- [ ] 3. 0.1 degree grid, strata, stratified cells (pilot uses 20 hand-picked cells)
- [ ] 4. ERA5-Land pilot download (bronze)
- [ ] 5. Clean and derive (E4-E8), NASA POWER check
- [ ] 6. Climatology (E9), anomalies (E10), R2_clim (E11)
- [ ] 7. H0 test
- [ ] 8. Windows with embargo; B0, B1, damped persistence on 2024
- [ ] 9. 300 cells + MODIS
- [ ] 10. Zarr + PyTorch Dataset

Done when: one command rebuilds the dataset from bronze files; baseline table and H0 result are in `reports/`.
