# Data: Why is electricity so expensive in Germany, and would a split of the bidding zone make it cheaper?

This repository holds the raw and processed data of the seminar paper with this title (University of Würzburg,
2026). The code is part of the paper's submission. Its `README.md` gives the order of the scripts and names the
script behind every figure and table.

## Contents

| Path | Content | Size |
|---|---|---|
| `data/raw/` | inputs as downloaded, typed from reports, or made by hand | 211 MB |
| `data/processed/` | outputs of the scripts: price analysis, grid model, market and redispatch runs, zone splits | 936 MB |
| release [`data-v1`](../../releases/tag/data-v1) | four raw files above the 100 MB file limit of GitHub (see below) | 2.6 GB |

The folder `data/` has the same layout as `data/` in the code. Copy it into the code folder, and the scripts find
every file. The data are the state of 22 December 2026, as used for the paper.

### File name suffixes of the model runs

| Suffix | Run |
|---|---|
| `_n1lim120_n1v380` | main model: one German bidding zone, n-1 on the 380 kV lines, 120 % of the rating after an outage |
| `_n1lim120_n1v380_z2`, `_z3_entsoe`, `_z3_tso`, `_z4_entsoe`, `_z4_tso`, `_z5_entsoe` | zone splits DE2, DE3, 3 TSO, DE4, 4 TSO and DE5 |
| `_nbfixed` | comparison: exchange with the neighbours fixed at the measured flows |
| `_flat70` | comparison: no n-1, every line at most 70 % of its rating |
| `_n1v220-380`, `_ranktso`, `_cc0` | tests: n-1 also on 220 kV; curtailment ranked at the calculatory price of the TSOs; no cost for changing a redispatch from hour to hour |

The folder `data/processed/grid/old_de3_de4_acer3_4/` holds DE3 and DE4 in their earlier delimitation. ENTSO-E's
configurations 12 and 13 replaced them on 15 December 2026. Files named `zonal_uc_test_*` are one-month tests (May)
of the zone markets.

## Large files (release `data-v1`)

| File | Size | Folder | SHA-256 |
|---|---|---|---|
| `open-mastr.db.zst` | 2.1 GB | `data/raw/grid/mastr/data/sqlite/` | `bd583588b0edb308ad1d817318bb363259ac6317806c996335626416fac601d4` |
| `EinheitenVerbrennung.xml.zst` | 11 MB | `data/raw/grid/mastr/combustion_zip/` | `7de6c9b7902e9ada358d7c69374e94ca5c9904ce27819ec706edddb7dcdc52df` |
| `de-2025-solar.nc` | 273 MB | `data/raw/grid/era5/` | `b01f4d80b89933d8c2f98452bdd03ea18f234b58bbe23ae75b83c01b728831dc` |
| `de-2025-wind.nc` | 183 MB | `data/raw/grid/era5/` | `a70a4f3bb555676deed6e154049a073651b09178240cfda374b16b4535b4e671` |

Download them from the release page or with the GitHub CLI:

```bash
gh release download data-v1 --repo Bibold-Bibbers/Seminararbeit_Energy_Price_Data
```

Unpack the two MaStR files in their folders with `zstd -d --long=27 open-mastr.db.zst` (needs 9.1 GB) and
`zstd -d EinheitenVerbrennung.xml.zst`. MaStR changes every day, so a new download gives a different snapshot.

## Not included

These raw files are missing because their publishers give no open licence, or because no script needs them.
Processed files that use them are included, for example `re_curtailment_ntp_*` and `jao_vs_osm_lines.csv` in
`data/processed/grid/`.

| Path in `data/raw/` | Source | How to get it |
|---|---|---|
| `ewi_merit_order_tool_2025/` | EWI Merit-Order Tool 2025: the Excel tool, its documentation, and the two tables `merit_order_2025.csv` and `plant_list_2025.csv` taken from it | download the tool from the EWI website (documentation: https://www.ewi.uni-koeln.de/cms/wp-content/uploads/2025/09/Dokumentation_EWI_Merit_Order_Tool_v2025.pdf); `scripts/plot_merit_order.py` says how the two tables are taken from it |
| `eex_eua_auctions/` | EEX, EUA primary market auction reports 2012 to 2026 | `scripts/fetch_fuel_co2_prices.py` (from https://www.eex.com/en/market-data/environmentals/eu-ets-auctions) |
| `grid/jao_sgm_8th/` | JAO, Core Static Grid Model, 8th release (September 2025) | by hand from https://www.jao.eu/static-grid-model |
| `grid/netztransparenz_redispatch_2025.csv` | Netztransparenz.de, redispatch measures 2025 | `scripts/grid/fetch_redispatch_ntp.py` (needs an API account of Netztransparenz.de) |
| `grid/entsoe_bzr_2025_maps/` | images of the zone maps in ENTSO-E, Bidding Zone Review of the 2025 Target Year, Main Report, pp. 132 to 134 | from the report: https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Network%20codes%20documents/NC%20CACM/BZR/2025/Bidding_Zone_Review_of_the_2025_Target_Year.pdf |
| `grid/energieatlas_bayern/` | Energie-Atlas Bayern | not needed, no script reads it |
| `grid/entsoe_token.txt` | personal API token of the ENTSO-E Transparency Platform | free account at https://transparency.entsoe.eu; the three ENTSO-E scripts read it |

## Sources and licences

| Path in `data/raw/` | Source | Licence |
|---|---|---|
| `Grosshandelspreise_Strom_2021_2026.csv`, `grid/smard/` | Bundesnetzagentur, SMARD.de | CC BY 4.0 |
| `public_power_DE_2025.json`, `wholesale_*.csv`, `grid/cbpf/` | Fraunhofer ISE, Energy-Charts | CC BY 4.0 |
| `grid/mastr/` and the two MaStR release files | Bundesnetzagentur, Marktstammdatenregister, Gesamtdatenexport of 24 and 27 October 2026 | DL-DE-BY-2.0 |
| `grid/entsoe_prices/`, `grid/entsoe_flows/`, `grid/entsoe_generation/`, `grid/entsoe_units/` | ENTSO-E Transparency Platform | ENTSO-E terms of use (reuse with attribution) |
| `grid/bidding_zones_nordic.geojson` | outlines of the Nordic bidding zones from entsoe-py 1.0.0, simplified to 0.01° | MIT |
| `grid/osm_network_v0.7/` | PyPSA-Eur OSM network v0.7 (Zenodo record 18619025), © OpenStreetMap contributors | ODbL 1.0 |
| `grid/osm_substations_DE.json` | OpenStreetMap, Overpass API, © OpenStreetMap contributors | ODbL 1.0 |
| `grid/states/` | BKG, VG250 and VG250-EW, © GeoBasis-DE / BKG (2026) | DL-DE-BY-2.0 |
| `nrg_pc_204*.json` | Eurostat | CC BY 4.0 |
| `worldbank_pink_sheet_monthly.xlsx` | World Bank, Commodity Price Data (Pink Sheet) | CC BY 4.0 |
| `gas_ttf_PNGASEUUSDM.csv` | IMF, Primary Commodity Prices, via FRED | terms of the IMF (reuse with attribution) |
| `fx_usd_per_eur_ECB.csv` | European Central Bank, euro foreign exchange reference rates | ECB terms (reuse with attribution) |
| `grid/lak_electricity_consumption_states.csv`, `grid/lak_re_generation_states.csv` | Länderarbeitskreis Energiebilanzen, typed from its tables | source: Länderarbeitskreis Energiebilanzen |
| release files `de-2025-solar.nc`, `de-2025-wind.nc` | Copernicus Climate Change Service, ERA5 hourly data on single levels 2025, prepared with atlite | Copernicus licence; contains modified Copernicus Climate Change Service information (2025) |
| `Tax_Levies_Household.csv`, `grid/bnetza_*.csv`, `grid/redispatch_calculatory_prices.csv`, `grid/unit_commitment_params.csv`, `grid/zone_corrections.csv`, `grid/line_corrections.csv`, `grid/substation_overrides.csv`, `grid/offshore_connections.csv`, `grid/ntp_plant_map.csv` | our tables: typed from laws and reports of the Bundesnetzagentur, or made by hand | CC BY 4.0 |

## Licence

Our own files are under CC BY 4.0 (see `LICENSE`): everything in `data/processed/` and the tables marked as ours
above. Files from other publishers keep the licence of their source, so please cite the source when you reuse them.
Processed files built from OpenStreetMap data stay subject to the ODbL 1.0.
