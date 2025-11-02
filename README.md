This project focuses on analyzing EMG (Electromyography) signals recorded from Biceps and Triceps muscles during various arm and leg movements.
The goal is to extract meaningful signal features to distinguish between normal and aggressive motions using time-domain, frequency-domain, and time-frequency-domain analysis.

The workflow includes:
*Signal acquisition from 8 surface electrodes using an Elsys EMG system (1000 Hz sampling).
*Pre-processing with band-pass and notch filters, segmentation into overlapping windows, and feature extraction (WL, MAV, MNF, FE, logRMS, NLE).
*Classification of motion types based on extracted features to identify muscle activation intensity and coordination patterns.
*Spectral analysis (PSD) and correlation analysis (auto- and cross-correlation) to study signal periodicity, muscle synchronization, and energy distribution.
*Median frequency evaluation to compare muscle fatigue and effort across movements.

The results show clear differences between normal and aggressive actions — aggressive movements exhibit higher energy, frequency, and signal complexity, reflecting more intense muscle activity.

To reproduce the results, download the folder containing all MATLAB scripts and Simulink files.
It includes every stage of the process — filtering, feature extraction, spectral analysis, and visualization.
The complete code is available in the main file named main.m, which runs the full EMG signal processing workflow.
