Caspian_basins_PCR2.csv - the 126 PCR-GLOBWB basins (BasinID of MouthID_PCR2.csv) whose river mouth is on the
Caspian Sea (mouth between 46 and 55.5 E, 36 and 47.6 N; none of them lies within 100 km of a coastal sub-segment).

Why: the Caspian Sea has no outlet to the ocean and is not one of the 305 coastal sub-segments (cLME_ss_full.shp).
The nearest-sea join of the leaching pipelines (step A3) attached these mouths to the closest sub-segment, the Black
Sea (62_2, 62_3) or the Arabian Sea (32_1), 534 to 1,288 km away, so their nitrogen was counted as reaching those seas.
The same attribution is in the CF source table (SOS_airgrid.xls: Terminal = 0, LME_nb_final = 62_x / 32_1;
MouthID_PCR2_terminal.xlsx: Terminal = 0, featurecla = Ocean), from which CF_arable was built.

Use: step A3b of 1_crop_eutrophication_pipeline.py and 2_grazing_eutrophication_pipeline.py sets LME_nb_f_1 and
LME_NAME to empty for the cells of these basins (they reach no coastal sub-segment); PART B then leaves them out.
The cells stay in the cell table, so the crop shares and the number of cells inside each 0.5 deg box are unchanged.

Columns: mouth coordinates (MouthID_PCR2.csv), the sub-segment the join gave before the fix and its distance,
the countries of the basin's model cells, and the number of model cells (crop + grazing tables).
Built 26 November 2026. Not covered here (small, to check later): a few other closed basins attached to a distant
sea, e.g. BasinID 14738 (Danakil, Ethiopia/Eritrea, 86 cells), 10684 (Chott el Jerid, Tunisia, 10 cells),
19200 (South Australia, 10 cells). BasinID 3943 (Taz/Ob estuary, Russia, 116 km from 58_2) does reach the ocean.
