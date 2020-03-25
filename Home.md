The vision is to create a tool that easily downloads data from a remote storage location and serve it locally as processed data. If that processed data is not present, the tool will download the relevant data and perform the processing steps. 

This will help to make earth science reproducible and speed up the data processing. 

## Current structure (dev branch)
- `catalog.py` has functions to process the config yaml files that contain data sources, login info, save dest etc.
- `download.py` has modules/classes to download data from pretty much any URL: FTP, SFTP, HTTP, HTTPS with auth. 
- `core.py` the main classes that the user accesses data. Two classes: 
    - `Record` is a single entry into the config yaml; e.g. OSTIA sea surface temperature. 
    - `Catalog` is a collection of records.
- `preprocess.py` contains functions to speed up standard preprocessing procedures; e.g. centre Lon on 0, regrid to 1°. 