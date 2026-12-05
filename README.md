# Antarctic FGRDM experimental preview

Selected code and data from the retained 5 km GNN–Transformer experiment. The manuscript's original Figure 12 uses a separate LSBoost archive.

## Code

The Python modules under `src/` cover input geometry, graph and temporal encoding, subgraph training, area-constrained reconstruction and validation. They support batched monthly windows and reconstruction, and can sample paired survey locations directly from disk. MATLAB mission-gap routines are in `src/predict_lstm.m` and `src/private/`.

## Examples

- `examples/grids/` contains 64 × 64 windows for Pine Island, Thwaites, Queen Maud Land and Totten for January 2019 through December 2020. Each NetCDF includes equivalent water height (m), four processed predictors, coordinates (EPSG:3031) and masks. Each matching NPZ contains local graph indices (zero-based, −1 for absent neighbours), overlap areas (m²), full mascon areas and monthly CSR targets (m).
- `regional_mass.csv` covers eight regions. `repeat_flightlines.csv` contains ten observation pairs per line. `gap_validation.csv` contains eleven withheld months for four regions. These tables and the original small tile are under `examples/`.

Full training inputs, trained weights and the end-to-end workflow are withheld in this prepublication preview.
