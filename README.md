# MiniCubeCodes
Codes I've written to work with the LArPix 5x5 setup at Wellesley


run_live.py was made to watch the full board in real time. As it is currently uploaded (October 15, 2026), it runs with a pedestal test configuration, meaning that there is a periodic rolling trigger. 

run_live-onechan.py monitors a single channel and turns on the analog monitor for the channel being investigated. It also allows sending a testpulse in. 

test_gain.py is adapted from code in csr_dac to configure and run a gain test. It does not send in test pulses. That must be done externally with channel_gains_5x5.py, which sends in test pulses to each chip, one channel at a time. 

QuickVisBoardStats.py is meant to quickly plot mean, std, kurtosis, and timestamp variation for the full 5x5 board at once as a hasty evaluation of the data. 

Chip_Testing_Gain.ipynb was built to calculate the gain on a pixel by pixel basis across the full tile. You'll need to link several different datasets here with different high_dac values put into the testpulse. 

Chip_Testing-V2.ipynb does some pedestal analysis

Chip_Testing.ipynb was the predecessor to Chip_Testing-V2 and has more stuff in it as I was exploring around. Chip_Testing-V2 is the better one to use

Exploring_Output.ipynb was my exploration of the dataproduct that came out of the larpix software

ViewingOscilloscopeWaveforms.ipynb takes oscilloscope .txt files and plots/analyzes them. These data were from the analog monitor

analyze_singlecube-base-Copy1.ipynb is my modification of the analyze_singlecube-base.ipynb from the larpix/larpix_5x5 repository. This includes clustering from dbscan and some other explorations

test_pedestal-edit.py is my edit of the test_pedestal script from the larpix/larpix-5x5 repository

