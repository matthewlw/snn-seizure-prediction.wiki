# Downloading the data

The first step to retrieving data is setting up an account on IEEG. Once you
have done this, return to the homepage and click "Download Toolbox". You are
then presented with a list of downloads --- choose the one labeled "Latest CLI".
From there, follow the directions in [the IEEG wiki page on the command line
interface (CLI)](https://bitbucket.org/ieeg/ieeg/wiki/cli) to configure the
client.

Next, determine which studies to download. Through exploring the web interface,
it seems that the series of studies with IDs of 'Study xxx', where 'xxx' are
three digits, have the proper annotations.

The studies all go in the 'ieeg-data' folder, with a subdirectory for each
study. The directory contains a few important files:

* annotations.xml, which contains the annotations telling when seizures started
  and stopped
* All the ".mef" files, which are compressed EEG recordings

# Converting it to raw32

Since [the MEF format is
nontrivial](http://www.mayo.edu/research/documents/mef-formatpdf/doc-10027429),
we need to convert it into something simpler before importing it into the
slicer. RAW32 files are nothing but a giant array of 32-bit integers, which
NumPy can easily read.

Clone [this GitHub repository](https://github.com/benbrinkmann/mef_lib_2_1).
Then, compile the software. This is very platform-dependent, and so I will not
give a universal guide. On Linux, at least, edit the Makefile so that `CC = gcc`
and `CFLAGS = -march=x86-64`. Then run `make m2r`. You now have `mef2raw`. Run
it as `mef2raw something.mef`, and it will create `something.raw32` in the same
directory. Do this for every MEF file.

# Extracting positive and negative samples

Positive and negative samples are extracted by two scripts in the
`preprocessing/reading-data` directory: `extract-true-positives.py` and
`extract-true-negatives.py`. Both of these files have the same command line
arguments:

1. The "annotations.xml" file
2. The RAW32 file for the specific channel of the EEG
3. The length, in microseconds, of the EEG

To determine the value of the last parameter, the script `read-mef-header.py`
might be useful. Run the script with the MEF file as an argument, and it will
print, among other things, the start and end times, in microseconds. Subtract
the end from the start and use it as the third argument to the scripts.

Each script produces output with the same format:
```
<channel name>-<classification>-<number>.raw32
```
For example:
```
ATS1-positive-0.raw32
```

These files can now technically go into the neural network. More preprocessing
is optional.
