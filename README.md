# Leaky Integrate-and-Fire Neuron Simulator
*Author: Strider Settgast*

I wrote this as my final project for CSE1505 – Intro to Programming (Python), Fall 2025. It integrates a leaky integrate-and-fire (LIF) neuron and plots the voltage, the input, and the spikes. The course notebook is still in the repo, unchanged. I later pulled the same update rule into a small Python engine and a browser app so the model can be run without Jupyter.

**Status: completed course project and working demo.** The Fall 2025 submission is finished (the notebook header is dated 11-17-25). The simulator described here is what the public site runs. Engine version 0.1.0. Other single-cell models and a network layer are named in the source as possible additions; they are not built. This repository has no dataset, no fit to recordings, and no manuscript.

**Try it:** [https://stridasaurus.github.io/LIF-project/](https://stridasaurus.github.io/LIF-project/) — the calculation runs in the browser.

## The problem

A neuron's membrane behaves, at the simplest level, like a capacitor with a leak. Injected current charges it; the leak pulls the voltage back toward rest. If the voltage reaches a threshold, the cell emits a spike and the voltage is reset. The LIF model keeps only that skeleton. The page on the demo site attributes the idea to Louis Lapicque (1907). Textbook treatments of the same equation are the Gerstner references at the bottom.

The question this project actually answers is a modeling one. Given a current, a threshold, and a resistance, each allowed to depend on time, what voltage trace and spike times does this equation produce? And how do three standard extras change that output: a refractory period, a threshold that jumps up after each spike, and a brief synaptic pulse? It does not estimate parameters from data, and it does not test the model against recorded spike trains.

## How the simulation works

Membrane voltage `V` (mV) follows

```
τ_m · dV/dt = −(V − V_rest) + R(t) · I(t)
```

`I` is in nA and `R` is in MΩ, so `R·I` is in mV. The defaults are τ_m = 10 ms, V_rest = −70 mV, V_reset = −75 mV, V_thr = −55 mV, R = 10 MΩ, and I = 1.5 nA. Time is advanced with a fixed forward-Euler step, dt = 0.1 ms. There is no step-size study in the repo.

Each step evaluates `I(t)`, `V_thr(t)`, and `R(t)`, then applies the threshold test *before* the Euler update. That order is the one in the course notebook. If `V` is at or above threshold, the time is stored as a spike time, `V` is set to `V_reset`, and the Euler step still moves the voltage once from that reset value. The sample drawn on the plot is the value after that step.

Three additions sit on the same loop. The course notebook has none of them.

- **Absolute refractory period**, default 2 ms. After a spike the cell cannot fire again until `t_ref` has elapsed. Voltage keeps integrating during that interval; it is not held fixed.
- **Adaptive threshold**, off unless you enable it. Each spike adds `delta_thr` (default 5 mV) to the threshold. The added part decays as dθ/dt = −θ / τ_adapt, with τ_adapt = 100 ms by default, using the same Euler step.
- **Synaptic pulses.** Presynaptic times you type in add an alpha-shaped current on top of `I(t)`, with peak `syn_weight` (default 1 nA) at one time constant `syn_tau` (default 5 ms) after each pulse. With no times entered, the extra current is zero.

`I(t)`, `V_thr(t)`, and `R(t)` are expressions in `t`, in milliseconds. The browser accepts `math.*` and a small set of `np.*` helpers (`sin`, `where`, and similar). The Python engine allows arithmetic, comparisons, `math`, `np`, and a Python conditional, and it rejects imports, attribute walks such as `np.random`, and non-numeric constants. A Python `if/else` expression runs in the engine and is invalid in the browser; the page asks for `np.where(t > 50, 2.5, 0)` instead.

The public site is a JavaScript port of this loop, so it needs no server. The same rule is importable as `lif_core`, and an optional FastAPI backend exposes it over HTTP. From a finished run the page can also draw an F–I curve (firing rate against a constant current), a histogram of inter-spike intervals with their coefficient of variation, and a phase portrait of `V` against `dV/dt`.

The course notebook's figure has three panels: voltage with the threshold, current, and the threshold again. The browser's third panel is resistance.

## What the current code shows

These are properties of this implementation. They are checked by the tests under [`lif_core/tests/test_lif_core.py`](lif_core/tests/test_lif_core.py). They are not measurements from a cell.

**The default current puts the steady state on the threshold, and the run does not spike.** With the defaults, V = V_rest + R·I = −70 + 10 × 1.5 = −55 mV, which is `V_thr`. A 200 ms run records no spikes. The notebook prompt calls this default "at rheobase." For constant `R` and `V_thr`, the current that places the steady state on threshold is I = (V_thr − V_rest) / R = 1.5 nA. At that current the voltage approaches threshold and the spike list stays empty. A constant current above it produces a regular train. With I = 2 nA and the other defaults, a 200 ms run of the Python engine returns 12 spikes: the first at 13.8 ms, then every 16.1 ms. The default 2 ms refractory period leaves that train unchanged, because 16.1 ms is already longer than 2 ms. The refractory term does cap the count when the uncapped interval would be shorter than `t_ref`; the tests check that the number of spikes cannot exceed the run length divided by `t_ref`.

**The F–I marker is the midpoint of a coarse bracket.** The curve is built by resimulating at each current from 0 to 5 nA (50 steps, 500 ms each) and counting spikes. Rate is zero on the tested range 0–0.5 nA and positive on 2–4 nA. The dashed line is drawn halfway between the last silent sample and the first sample that fired. On that default sweep the line falls at 1.48 nA. The steady-state formula above gives 1.5 nA. The gap is the sweep step, about 0.1 nA.

**Raising the threshold after each spike reduces the spike count.** With adaptation on (+5 mV per spike, 50 ms decay) and I = 2.5 nA, a 500 ms run fires less often than the same run with adaptation off. That comparison is what the test checks. The jump and the time constant are chosen values, not a fit.

**A synaptic pulse can drive a spike by itself.** With injected current held at 0, one alpha pulse of peak 5 nA and τ = 5 ms at t = 50 ms produces at least one spike. That is the case the test uses. The form on the website defaults to a 1 nA peak, which is a different input.

The demo menu also fills in a few example inputs: a constant 2 nA; a step `np.where(t > 50, 2.5, 0.0)`; an oscillation near 8 Hz, `1.5 + 1.3 * math.sin(2 * math.pi * t / 125)`; one near 40 Hz, `1.5 + 0.9 * math.sin(2 * math.pi * t / 25)`; a ramp `t/80`; and a varying resistance `8 + 4 * math.sin(t / 30)`. The menu labels them with familiar neuroscience names (theta, gamma, a high-conductance state). Those names describe the shape of the input. The repo does not fit them to a recording.

The About text on the website says that LIF models reproduce firing statistics of real neurons closely. This repository does not test that statement.

## Materials in this repo

| What | Where |
| --- | --- |
| Live demo | https://stridasaurus.github.io/LIF-project/ |
| Course notebook, kept as submitted | [web-app/notebook/LIF Model.ipynb](web-app/notebook/LIF%20Model.ipynb) |
| How to open that notebook | [web-app/notebook/README.md](web-app/notebook/README.md) |
| Python engine | [lif_core/](lif_core/README.md) |
| Browser app and optional API | [web-app/README.md](web-app/README.md) |
| Checks on the behavior above | [lif_core/tests/test_lif_core.py](lif_core/tests/test_lif_core.py), [web-app/backend/tests/test_api.py](web-app/backend/tests/test_api.py) |

There is no separate report, saved figure, or data file. Plots appear when the notebook or the demo is run. Source on GitHub: [https://github.com/Stridasaurus/LIF-project](https://github.com/Stridasaurus/LIF-project).

## Parameters

| Parameter | Default | Role |
| --- | --- | --- |
| `V_rest` | −70 mV | Resting potential |
| `V_reset` | −75 mV | Voltage written at a spike, before the Euler step |
| `tau_m` | 10 ms | Membrane time constant |
| `dt` | 0.1 ms | Forward-Euler step |
| `I(t)` | 1.5 nA | Input current |
| `V_thr(t)` | −55 mV | Spike threshold |
| `R(t)` | 10 MΩ | Membrane resistance |
| `t_ref` | 2 ms | Absolute refractory period (absent from the notebook) |
| `delta_thr`, `tau_adapt` | 5 mV, 100 ms | Adaptive threshold; used only when adaptation is enabled |
| `syn_weight`, `syn_tau` | 1 nA, 5 ms | Alpha-shaped synaptic current; zero until presynaptic times are set |

## Running it

**Browser.** Open the live site, or serve the frontend locally:

```bash
cd web-app/frontend && python3 -m http.server 8000
```

Setup for the optional API is in [web-app/README.md](web-app/README.md).

**Notebook.** Open `web-app/notebook/LIF Model.ipynb` in Jupyter on the `sandbox-env` kernel. It asks for `I(t)`, `V_thr(t)`, and `R(t)`; a blank line keeps the constant default. Those strings are evaluated with ordinary Python `eval`, which accepts more than the web app does. Setup notes are in [web-app/notebook/README.md](web-app/notebook/README.md).

**Engine.**

```python
from lif_core import LIFNeuron

neuron = LIFNeuron()
neuron.set_parameter_function("I", "1.5 + math.sin(t / 10)")
result = neuron.simulate(simulation_time=200)
print(len(result.spike_times), "spikes")
```

Expressions the engine accepts include `2*np.sin(t)**2`, `-55 + np.sin(t)`, and `np.where(t > 50, 2.5, 0.0)`.

## References

- Gerstner, W., Kistler, W. M., Naud, R., & Paninski, L. (2014). *Neuronal Dynamics*. Cambridge University Press.
- Gerstner, W., & Kistler, W. M. (2008). *Spiking Neuron Models*, Ch. 4.1.1. Cambridge University Press.
- [NumPy Documentation](https://numpy.org/doc/)
- [Matplotlib Documentation](https://matplotlib.org/stable/index.html)
- [Neuroscience Online – UT Houston](https://nba.uth.tmc.edu/neuroscience)

Released under the GNU GPL v3. See [LICENSE](LICENSE).
