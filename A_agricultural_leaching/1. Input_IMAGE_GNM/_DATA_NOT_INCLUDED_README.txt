DATA NOT INCLUDED IN THIS ARCHIVE
=================================

Folder: A_agricultural_leaching/1. Input_IMAGE_GNM/

This folder must contain the soil nitrogen budgets of the IMAGE-GNM global nutrient
model (PBL Netherlands Environmental Assessment Agency), which are not redistributed
here: they are available to registered users of the INMS data portal.

  Citations: Beusen et al. (2015), Geoscientific Model Development,
             doi:10.5194/gmd-8-4045-2015; Beusen & Bouwman (2022), see the
             reference list of the Zenodo record.

How to obtain it
----------------
Register on the INMS data portal and download the SSP2 nitrogen budgets (release of
October 2020, version 2) for cropland and pasture.

Files the pipeline expects in this folder (netCDF, about 69 MB)
---------------------------------------------------------------
Output-IMAGE_GNM-SSP2_oct2020-Nitrogen_CroplandBudget-v2.nc   read by 1_crop_eutrophication_pipeline.py
Output-IMAGE_GNM-SSP2_oct2020-Nitrogen_PastureBudget-v2.nc    read by 2_grazing_eutrophication_pipeline.py

Keep the file names unchanged: both scripts read them by these exact names.

The data remain under the license and citation requirements of their providers.
