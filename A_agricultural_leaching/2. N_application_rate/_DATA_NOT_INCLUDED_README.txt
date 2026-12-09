DATA NOT INCLUDED IN THIS ARCHIVE
=================================

Folder: A_agricultural_leaching/2. N_application_rate/

This folder must contain the crop-specific nitrogen fertilisation dataset of
Adalibieke et al. (2023), which is not redistributed here: it is distributed by the
National Tibetan Plateau / Third Pole Environment Data Center (TPDC) to registered
users, with personal download credentials.

  Dataset: doi:10.11888/Terre.tpdc.300446
  Citation: Adalibieke et al. (2023), Scientific Data, doi:10.1038/s41597-023-02526-z

How to obtain it
----------------
1. Request access to the dataset on the TPDC page above; TPDC issues personal FTP
   credentials per data request.
2. Insert your credentials in a_download_adalibieke.py (or set the environment
   variables TPDC_USER and TPDC_PASS) and run it from this folder. The script ships
   with placeholders only and refuses to run without your own credentials.
   Never commit or share real credentials.

Files the pipeline expects in this folder (22 HDF5 files, about 9 GB)
---------------------------------------------------------------------
Harvested_area_1961-2020.h5
N_application_rate_Barley_1961-2020.h5
N_application_rate_Cassava_1961-2020.h5
N_application_rate_Cotton_1961-2020.h5
N_application_rate_Fruits_1961-2020.h5
N_application_rate_Groundnut_1961-2020.h5
N_application_rate_Maize_1961-2020.h5
N_application_rate_Millet_1961-2020.h5
N_application_rate_Oilpalm_1961-2020.h5
N_application_rate_Others crops_1961-2020.h5
N_application_rate_Potato_1961-2020.h5
N_application_rate_Rapeseed_1961-2020.h5
N_application_rate_Rice_1961-2020.h5
N_application_rate_Rye_1961-2020.h5
N_application_rate_Sorghum_1961-2020.h5
N_application_rate_Soybean_1961-2020.h5
N_application_rate_Sugarbeet_1961-2020.h5
N_application_rate_Sugarcane_1961-2020.h5
N_application_rate_Sunflower_1961-2020.h5
N_application_rate_Sweetpotato_1961-2020.h5
N_application_rate_Vegetables_1961-2020.h5
N_application_rate_Wheat_1961-2020.h5

Files rebuilt by the pipeline (also not included)
-------------------------------------------------
adal_split_<year>_area.parquet     per-year crop split, cached by
                                   1_crop_eutrophication_pipeline.py on its first run
adalibieke_crop_split_check.csv    inspection file of the 2020 split, written by the
                                   same script (SAVE_ADAL_SPLIT = True)

The data remain under the license and citation requirements set by TPDC and the
dataset authors.
