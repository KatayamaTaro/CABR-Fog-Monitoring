# CABR-Fog-Monitoring

Project includes fog data from four fog monitoring stations and scripts to clean data. Data comes from two scientific instruments, from Campbell science (CR 800) and Davis (Vantage Pro).
Cleaning of data:
1) clean_dat_weewx_file.Rmd takes raw data from the data folder and spits out processed files in the Data/PROCESSED folder. This file spits out processed data files from weewx files and cr 800 files.
2) Combine_fog_files.Rmd combines all the processed datasets and creates one final 'processed' dataset that includes all fog stations. It also standardizes all data columns and converts any metrics that were not the same.
3) Diagnostics Plots.Rmd takes snapshot diagnostics of the data
