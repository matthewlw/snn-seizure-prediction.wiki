- Recurrent Neural Network
  - Training: Decoupled extended Kalman filter (DEKF)
    - Derivatives of network outputs (instead of error) with respect to weights
  - “Leave-one-out” testing method
    - Training on all except one used for testing
    - Used when dataset is restricted
  - One hidden layer, one or two inputs, 10 or 15 recurrent hidden neurons, one
    output neuron
- Raw EEG
  - Scalp and Intracranial
    - 4 seizures from one intracranial study, 6 seizures from one scalp study
    - Intracranial: 32 channels 200 Hz
  - 2 minute recordings used for inputs
- Seizure Prediction
- Post-Processing: False Positive/False Negative analysis
- Preprocessing: Signal wavelet decomposition
  - Not extracting specific signal features
  - Highest accuracy with wavelet decomposed high-pass subsignals of
    intracranial readings.
  - Separates frequency band into low-pass and high-pass subbands
