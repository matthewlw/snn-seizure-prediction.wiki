# Practicalities

The convolutional network lives in the file `preprocessing/neural/conv.py`.
It is run on a sequence of files which must be properly organized before running
the program; specifically, into this folder structure:

- samples
  - test
    - positive
    - negative
  - test
    - positive
    - negative

From there, the command can be invoked like this:

```
python3 conv.py samples/*/*/*.raw32
```

The program will then run and output a sequence of pairs of numbers, slowly. The
first number of the pair is the epoch number; it ranges to 500 currently. The
second is the error. This is a simple sum-squares error, not suitable for final
reporting. It is only important to know how the network is converging; the
network ought to have an error dramatically reducing in the first few iterations
where gradient descent can make the most improvements, and gradually taper down
to a smaller value.

After that, it displays a graph of the error in the training set vs. the test
set. This provides an at-a-glance view of over-fitting; the farther the lines
are from one another, the less the network generalized. Lastly, it outputs the
predictions, as well as the correct outputs for the training set. Copy-paste
these into text files, removing the leading spaces, and run the post-processing
step to finish.

# Theory

We chose a convolutional neural network because we have 1D temporal data that is
a good match for the common uses of convolutional networks. The convolutional
structure allows it to operate on time snippets, which what we want.

There are certainly other appropriate topologies. Most promising is a recurrent
network, which would also serve the same purpose of processing the temporal
components. We plan to later examine Long-Short Term Memory networks in
particular, as we have experience using them.

Our current convolutional network looks like this:
```
4256 -> 1418 -> 472 -> 157 -> 1
```

Each layer has approximately one-third of the number of neurons as the previous
one, except for the final layer. The number of neurons in the input neuron
currently corresponds to one per sample in the incoming EEG; since each EEG has
a different sample rate, we will eventually have to break this perfect
correspondence.

The trained outputs are a zero for negative (no seizure) and one for a seizure.
