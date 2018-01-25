- 40% of people with epilepsy can sense that a seizure is about to start,
  demonstrating that seizure prediction is plausible
- Trained epileptologists can see a change visually
- Current algorithms have a false positive problem
- The algorithm uses a modification of an SVM that prioritizes preictal
  (before any seizures) data over interictal (between seizures) data
- Steps:
  - Picking out the data
    - Preictal data inputs: 5 minutes before each seizure
    - Interictal data inputs: any data not within 1 hour of a
      seizure
    - This looks a whole lot like what we did, except with better
      constants
  - Preprocessing - with “windows” aka slices
    - Delete visually weird-looking windows
    - Remove “line noise”
    - Detrend the windows --- I assume this means taking the windows that show a
      consistent upwards or downwards trend and normalizing them so their
      averages stay constant
  - Feature Extraction
    - Spectral power
      - 0.5-4 Hz
      - 4-8 Hz
      - 8-13 Hz
      - 13-30 Hz
      - 30-50 Hz
      - 50-70 Hz
      - 70-90 Hz
      - 90+ Hz
  - Partitioning of the data
    - Training
      - Learning
      - Validation (for tuning hyperparameters and such)
    - Test
  - Actual run of the CSVM
  - Take each of the windows and see what a majority of them predict
- Final results
  - Sensitivity varies widely, from 40% to 100% depending on the
    patient, with an average of 78%
  - No false positives for anyone
