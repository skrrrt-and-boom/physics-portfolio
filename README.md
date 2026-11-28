# Computational physics

How much does a spring move if you drive it just off resonance? With the mass, spring and driving force held fixed, lighter damping makes the peak taller and narrower.

![Steady-state amplitude in metres versus drive frequency divided by natural frequency. The Q = 10 curve has the narrowest peak, and its highest simulation point falls just below the crest.](projects/p2_driven_oscillator/figures/resonance_curves.png)

The simulation checks 36 driving frequencies per curve. For the least-damped spring (*Q* = 10), the peak falls between two of them. The largest simulated amplitude is **0.24695 m**, **2.63% below** the analytical peak of **0.25362 m**. [Oscillator model, method and results](projects/p2_driven_oscillator/README.md)

## Other projects

**[Projectile motion with air resistance](projects/p1_projectile_drag/README.md).** At 40 m/s, a ball launched at 45° travels 163.10 m in a vacuum and 76.91 m with the chosen drag coefficient. It lands at its launch height in both runs. With drag turned off, the simulated range agrees with the exact answer to within two micrometres.

**[Quantum tunneling](projects/p3_quantum_tunneling/README.md) · In progress.** Open [the explorer](docs/index.html) locally to vary a rectangular barrier’s height and width and see how the transmission probability changes. It uses the analytical solution. Simulating a wave packet crossing the barrier is the next step.

## Reproduce the resonance plot

Run these commands from the repository root on macOS or Linux with Python 3.12 installed.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python projects/p2_driven_oscillator/oscillator.py
python -m pytest -q
```

The oscillator script saves the plot in `projects/p2_driven_oscillator/figures/` and prints the measured and analytical peak for each curve.
