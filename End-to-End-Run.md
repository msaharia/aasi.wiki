# Forcing generation
* Create a mapping file
    * Go to `/d3/msaharia/ffreq/forcinggeneration` in Hydro-c1 server
    * `python2.7 poly2poly/poly2poly.py /d3/msaharia/ffreq/forcinggeneration/pilot_basin_data/IslandPark_WatershedDelineation.gpkg Id PNW/PNW_elev_0625_poly2.gpkg id GRID map.nc`
* Create a time series file using this `mapping file`
    * Go to `/d3/msaharia/ffreq/forcinggeneration` 
    * `python2.7 poly2poly.map_timeseries.py ../islandpark.nc /d3/hydrofcst/overtheloop/data/forcing/retro/forc_nc/PNW/ens_forc.PNW.0625.1980-1989.051.nc ../testme.nc`
* Create time series polygon files for all 100 ensembles: `/d3/msaharia/ffreq/aasi/hydrometEnsGen.py`

# Forcing manipulation
* Move time series data created above to Cheyenne: `scp -r /d3/msaharia/ffreq/forcinggeneration/islandpark/* manab@cheyenne.ucar.edu:/glade/p/work/manab/ff/islandpark/rawinput/`
* Concatenates by time for each ensemble, inserts PET in each ensemble, and writes out final input files: `/d3/msaharia/ffreq/aasi/convert4fuse.ipynb`

# Running FUSE
* `./bin/fuse.exe /glade/p/work/manab/ff/islandpark/fm_902_us.txt islandpark 902 run_def`
# To-do
* Automated Elevation data insertion.
