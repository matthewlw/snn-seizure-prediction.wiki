* The model is built on a series of events - spikes that happen at a single point in time
* A quantity borrowed from biology called membrane potential varies on each neuron
* The membrane potential varies smoothly between spikes, but not at spike times
* Even though this is technically no longer differentiable, the discontinuities can be ignored for the purpose for backpropagation.
* Membrane potential varies based on previous values for the same neuron as well as input values from other neurons
* Input is a set of events - a specific input neuron firing at a specific time
* Output is based on the number (?) of spikes counted at an output neuron
* Neurons are arranged into winner-take-all circuits, where one neuron in the group fires and inhibits the others from firing
* Overfitting is prevented by using an exponential cost addon for weights that are too high
  - Generally neural networks use quadratic or linear cost add ons
  - Those are too weak for this class of network
* The training algorithm is more or less standard backpropagation
  - Backpropagation works on membrane potential, not events
  - Hopefully even if we cannot just use a standard training library as-is, we can at least borrow techniques to make it much simpler
* Interpretations of equations:
  1. The membrane potential is the sum of an exponentially decaying term starting at the value in the previous time step, plus a the product of the spike weight and another weight controlling the refractory period
  2. describing that refractory period (not that important - depends on the time since the last spike)
  3. Right after the membrane potential goes over the threshold, a spike is emitted and the threshold is subtracted (bringing it down to zero)
  4. another restatement of 1 in terms of the effect of one neuron versus other neurons
  5. the membrane potentials of an entire circuit of neurons
  6. the transfer function (aka activation function)
  7. backprop differential equation
  8. another one
  9. yet another one
  10. initial parameters for different layers before training
  11. some constraints on the solutions of equation 10
  12. error in each neuron (what’s minimized by backprop)
  13. update rules for the neuron weights (and thresholds)
  14. regularization rule to keep weights from getting too biased in favor of exactly the examples - exponential
  15. derivative of equation 14
  16. objective function (aka cost function, loss function, etc.)
