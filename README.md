# Just a LIF

A leaky integrate-and-fire (LIF) model of a primary visual cortex neuron, implemented in Java and in Python with Brian 2.

**Course project** · 2020 · Java · Python · Brian 2 · MIT · Archived

![Interspike-interval firing rate rising from about 70 Hz to 220 Hz as injected current goes from 0.5 to 2.0 nA](./output/interspike-interval_firing_rates.png)

*Interspike-interval firing rate against injected current, from the Brian 2 simulation.*

## Overview

The leaky integrate-and-fire model is one of the simplest models of a spiking neuron [1]. The membrane potential $V$ follows

$$\tau_m \frac{dV}{dt} = V_{rest} - V + R_m I_e$$

When $V$ reaches the threshold $V_{th}$, the neuron fires a spike, $V$ is reset to $V_{reset}$, and the neuron stays silent for an absolute refractory period.

This project simulates a single LIF neuron under constant injected current $I_e$ in two ways, and measures how its firing rate grows with the current.

## Method

| Parameter | Value |
|---|---|
| Membrane time constant $\tau_m$ | 30 ms |
| Resting and reset potential $V_{rest}$, $V_{reset}$ | −65 mV |
| Threshold $V_{th}$ | −50 mV |
| Membrane resistance $R_m$ | 90 MΩ |
| Absolute refractory period | 2 ms |
| Initial potential | −67 mV |
| Duration | 1 s |
| Injected currents $I_e$ | 0.5, 1.0, 1.5, 2.0 nA |

- **Java** (`src/`): between spikes, the potential is computed from the exact solution of the equation above, $V(t) = V_{rest} + R_m I_e + (V_0 - V_{rest} - R_m I_e)\, e^{-t/\tau_m}$, sampled every 0.0015 ms.
- **Python** (`LIF.py`): the same neuron as a Brian 2 [2] `NeuronGroup`.

For each current, the firing rate is the number of spikes over the 1-second run.

## Results

The firing rate rises steadily with the injected current, from about 70 Hz at 0.5 nA to about 220 Hz at 2.0 nA (figure at the top). The Java run writes the same measurement to `output/risi.csv`.

## Getting started

### Requirements

- A Java JDK
- For `LIF.py`: Python 3 with Brian 2 and Matplotlib

### Run the Java version

From the repository root:

```bash
javac -d ./bin ./src/io/github/ghadj/LIFVisualCortex/*.java
java -cp ./bin io.github.ghadj.LIFVisualCortex.LIFDriver
```

It prints the first spike time, spike count, mean interspike interval and firing rates, and writes CSV files to `output/`.

### Run the Python version

```bash
pip install brian2 matplotlib
python LIF.py
```

It plots the membrane potential over time and the firing rate against current.

## Repository structure

```
src/io/github/ghadj/LIFVisualCortex/
  LIF.java          the LIF model
  LIFDriver.java    runs the model and writes the results
LIF.py              the same model in Brian 2, with plots
output/
  potential.csv     membrane potential over time (Java, 1.0 nA)
  spikes.csv        spike times in ms (Java, 1.0 nA)
  risi.csv          firing rate for each injected current (Java)
  interspike-interval_firing_rates.png   figure from LIF.py
```

## Context

Developed in 2020 as a course project.

## References

1. W. Gerstner, W. M. Kistler, R. Naud and L. Paninski. *Neuronal Dynamics: From Single Neurons to Networks and Models of Cognition.* Cambridge University Press, 2014. [doi:10.1017/CBO9781107447615](https://doi.org/10.1017/CBO9781107447615)
2. M. Stimberg, R. Brette and D. F. M. Goodman. Brian 2, an intuitive and efficient neural simulator. *eLife*, 8:e47314, 2019. [doi:10.7554/eLife.47314](https://doi.org/10.7554/eLife.47314)

## License

[MIT](LICENSE) © 2020 Georgios Hadjiantonis
