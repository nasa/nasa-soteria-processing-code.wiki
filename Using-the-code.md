Welcome to the nasa-soteria-processing-code wiki!

This repository houses the code to access, organize, and process data from the SOTERIA simulation study. The data is publicly available at the Registry of Open Data on [AWS Registry](https://registry.opendata.aws/) and can be found by searching for "soteria", or more specifically, "nasa-soteria-data". The data is explained in detail in a separate publicly available document. ** This document is currently undergoing internal NASA review and a link will be provided once available.** 

# 1) Setup Access and Software
In order to access the data in it's current repository (Amazon S3 bucket), you will need to setup Amazon CLI on your machine. 
The data can be pulled and listed using standard aws cli functions (see [AWS CLI](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-bucket-intro.html) section).

A number of steps need to be taken to get access to the data and the code that we used for transferring the data, initial quality assurance checks, and initial preprocessing and analyses.

In order to use this python code, you will need to install Python 3.10 and several modules (Other versions of Python3 will probably work):

- tensorflow
- matplotlib
- scipy
- pandas
- numpy
- mne


# 2) Data Quality Assurance And Processing Steps
Description of the order of events from data synching to most recent analyses (and the associated script names):

- All scripts have a "SETTINGS" section embedded in the script and it is up to the user to make sure the appropriate crews, file types, and epoch settings are selected. Additionally, there are various toggles (variable assigned to 0 or 1) for including certain figures or analyses.

## Data Transfer (Will not need repeated unless a problem is discovered)
- Data Synching/Collection - MAPPS synch done in real-time room while adaptors were running on respective acquisition machines
- Manual Transfer of raw and synched files from MAPPS machine (and acq. machines for raw) to external hard drive
- Auto Transfer of files from external drive to Box (**transfer_to_box.m **)
- Compare file size between external drive and Box to confirm complete transfer (**compare_file_size.py **)
- For public access, we eventually decided to copy the Box repository to an Amazon S3 bucket (using Amazon cli functions).

## Export data from MAPPS files to csv (export_raw_data.py)
- Check whether the files even exist, and generate heatmaps to visualize how many files missing (**check_rawdata_exists.py **and **check_rawdata_exists_summary.py **)
- Find the events the index of the "events" for each scenario and participant (find_events.py)


## Smarteye Prepreproccessing
- Preprocessing script that gathers a timeseries of epochs (average over the epoch) of multiple variables including gaze variance, gaze velocity, head rotation, and pupil diameter. An index is only included if the gaze vector velocity is less than 700degrees/sec, and the gaze quality is greater than 60 %. Pupil diameter indices are included if the data quality was greater than 40%. (**preprocess_smarteye.py**)
    - plot_qatable toggle if you want to plot the heatmap of available files
    - plot_aoi toggle if you want to see the scatter plot of the available data shown for each area of interest (aoi)
time_per_epoch_4_analysis is the number of seconds per epoch that will be used to generate the analysis data structure


## EEG Preprocessing

- Preprocessing script that ultimately takes a matrix of power band frequencies for EEG and generates Task Load and Engagement indices. The raw EEG signals were first viewed and coded (good, ok, bad). This information is stored in an xlsx (** eeg_electrode_quality_vector.xlsx **). All signals were filtered before calculating the power spectrum and subsequently the indices. (** preprocess_eeg.py ** )
- plot_raw toggle will generate figures that allows to view and scroll through the raw EEG signals
- plot_individual toggle will generate power spectrum time series for each electrode
- plot_workload toggle will overlay the workload on the plot_individual figures (dependent on plot_individual)
number_of_epochs is the number of epochs to breakup the raw signal into


## EKG Preprocessing

- Preprocessing script that takes the raw ekg, runs a peak finding algorithm on it, and then calculates beats per minute and heart rate variability from this data. (**preprocess_ekg.py**)
- plot_qa_figs toggle will generate figures that allows to view and scroll through raw EKG signals
time_per_epoch_4_analysis is the time in seconds for each epoch

## Gather Results

- There exists a gathering script for each data type. The purpose of this gathering script is to go through and concatenate all subject/crew results into a single dataframe, store these results in a csv, and create some figures of this data.
