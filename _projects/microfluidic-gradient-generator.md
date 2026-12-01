---
layout: project
title: "Microfluidic Gradient Generator"
collection: projects
permalink: /projects/microfluidic-gradient-generator/
excerpt: "Design, network modeling, and CFD simulation of a five-outlet microfluidic gradient generator, calibrated until its outlet concentrations matched the design targets."
image: /assets/images/gradient-generator-project_scalar_recalibrated.png
order: 3
domain: "Microfluidics & Cell Culture Devices"
date_label: "Dec 2026"
featured: true
result: "Calibrated the network model against CFD and redesigned the chip, cutting the largest outlet-concentration error from 0.028 to 0.005."
role: "Independent project: design, modeling, CAD and simulation"
tools: ["Autodesk Fusion (Python API)", "Autodesk CFD", "Python", "NumPy", "SciPy"]
repo: "https://github.com/Fraede/microfluidic-gradient-generator"
card: "CAD + CFD design of a chip that exposes cells to five drug concentrations at once; outlet error cut from 0.028 to 0.005."
---
<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>

## Project Overview

This project designs a microfluidic gradient generator, a chip that turns two inlet streams (one carrying a solute at concentration 0 and one at 1) into five outlet streams whose concentrations step evenly from 0 to 1. Gradient generators like this one are used to expose cells to a range of drug or signal concentrations on a single chip.

I designed the chip in Autodesk Fusion, modeled it in Python, and simulated it in Autodesk CFD. Everything here is computational. After one calibration step, the simulated outlet concentrations land within 0.005 of the design targets of 0.000, 0.250, 0.500, 0.750 and 1.000.

![Scalar concentration contour of the recalibrated chip]({{ site.baseurl }}/assets/images/gradient-generator-project_scalar_recalibrated.png)

*Simulated concentration at mid-depth in the final design. The 0 inlet is at the bottom left and the 1 inlet at the top left; the outlets step from 0 (blue) to 1 (red).*

## Objectives

- Design a three-stage "Christmas-tree" network that produces five evenly spaced outlet concentrations
- Predict flows and concentrations with a hydraulic resistance-network model before drawing anything
- Generate the chip geometry parametrically from a Python script in Fusion
- Validate the CFD pipeline on a straight channel with a known analytical solution
- Compare the CFD against the model, find out why they disagree, and correct the design

## Methods and Tools

- Autodesk Fusion (Python API for parametric geometry)
- Autodesk CFD 2027 (laminar, steady-state flow with a diffused scalar)
- Python, NumPy and SciPy (resistance-network model, optimization)
- Exact series solution for rectangular-channel hydraulic resistance
- Kirchhoff nodal analysis for flows, flow-weighted mixing for concentrations

## Design and Model

The network has three stages of diagonal channels (1.300 mm long, 100 &micro;m deep) between two inlets and five outlets. Each channel's hydraulic resistance comes from the exact series solution for a rectangular cross-section, and Kirchhoff's current law gives the flow in every channel. At each node the incoming streams are mixed in proportion to their flow rates:

<div>
\[ c_{\text{node}} = \frac{\sum_i Q_i \, c_i}{\sum_i Q_i} \]
</div>

With equal channel widths this gives outlets at 0.000, 0.226, 0.500, 0.774 and 1.000, not an even staircase. An optimizer found one width per stage, as close to 100 &micro;m as possible, that moves the second outlet to exactly 0.250. The flow is slow (Reynolds number about 0.005) and the Péclet number is about 10, using an assumed diffusion coefficient of 5 &times; 10<sup>&minus;6</sup> cm<sup>2</sup>/s.

![Fusion top view of the gradient chip]({{ site.baseurl }}/assets/images/gradient-generator-project_chip_layout.png)

*The chip in Fusion, drawn by a Python script from a handful of parameters: two inlets on the left, five outlets on the right.*

## Validation

Before trusting the chip results I checked the Fusion-to-CFD pipeline on a 5 mm &times; 100 &micro;m &times; 100 &micro;m straight channel. The centerline velocity matched theory to about 1% on both a 20 &micro;m and a 10 &micro;m mesh. The pressure gradient ran about 4% above theory and did not improve with the finer mesh, so I did not trace it to a cause. Concentrations depend on flow ratios between channels, not absolute pressure, so this offset does not affect the main result.

## Results

### First Design: A Gap Between Model and CFD

The first CFD run converged but missed the targets at the inner outlets, behaving like the unoptimized equal-width network:

| Outlet (bottom to top) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Target | 0.000 | 0.250 | 0.500 | 0.750 | 1.000 |
| CFD, first design | 0.000 | 0.222 | 0.499 | 0.776 | 1.000 |

![Scalar contour of the first design]({{ site.baseurl }}/assets/images/gradient-generator-project_scalar_first_design.png)

*The first design looks right by eye; the 0.028 error at the inner outlets only shows up in the numbers.*

The flow split matched the model closely, so the problem was in the concentrations. Adding extra channel length to every edge, as a stand-in for junction losses, could not explain it, since even 5 mm of extra length per edge only moved the second outlet to 0.227. The explanation was the perfect-mixing assumption. Two streams merge and split again inside a junction about 100 &micro;m across, in roughly 3 s, which is comparable to the diffusion time across the channel width, so the streams leave only partly mixed. Reading the concentration just downstream of the inner stage-2 junctions confirmed it: the model predicted 0.347 and 0.653, and CFD gave 0.307 and 0.693, an identical 0.040 shortfall on each side.

### Calibration and Redesign

I added one parameter, &eta;, to the model so that each outgoing channel at a junction takes a blend of its own-side incoming stream and the fully mixed value:

<div>
\[ c_{\text{out}} = (1-\eta)\, c_{\text{own side}} + \eta\, c_{\text{mix}} \]
</div>

Here &eta; = 1 is perfect mixing and &eta; = 0 means the streams pass straight through. Fitting &eta; to the first CFD run gave 0.931, and the same fit predicted 0.308 leaving the inner junction against 0.307 read from CFD, a point I did not fit. I then re-optimized the stage widths with &eta; = 0.931, with a minimum width of 80 &micro;m so the narrowest channel stayed at least four mesh cells across. The new widths are 80.000, 130.599 and 165.265 &micro;m.

| Outlet (bottom to top) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Target | 0.000 | 0.250 | 0.500 | 0.750 | 1.000 |
| CFD, first design | 0.000 | 0.222 | 0.499 | 0.776 | 1.000 |
| CFD, recalibrated design | 0.000 | 0.245 | 0.499 | 0.753 | 1.000 |

The largest outlet error fell from 0.028 to 0.005, with a root-mean-square error of 0.003. Refitting &eta; to the second run gave 0.922, so the junction mixing is about 92&ndash;93% of perfect in both designs even though the widths changed a lot.

![Convergence history of the recalibrated run]({{ site.baseurl }}/assets/images/gradient-generator-project_convergence.png)

*Convergence history of the final run: every trace, including the scalar, is flat by the end of the 70 iterations.*

### Limitations

&eta; is an effective value for this 20 &micro;m mesh: one plane reading cannot separate real incomplete mixing from numerical diffusion, and a finer-mesh run would. The remaining 0.005 error is unexplained, the straight-channel pressure offset and a 2.1% inlet-flow shortfall were not traced, and the diffusion coefficient is assumed rather than measured. A mixing serpentine between each merge and the next split would remove the dependence on a fitted parameter.

## Key Skills Demonstrated

- Microfluidic design and hydraulic network modeling
- Computational fluid dynamics setup, validation, and interpretation
- Parametric CAD scripting with the Fusion Python API
- Model calibration and numerical optimization with Python
- Diagnosing a model-versus-simulation discrepancy and correcting the design

## Repository

[View the GitHub Repository](https://github.com/Fraede/microfluidic-gradient-generator)

## Takeaways

The most useful part of this project was the first CFD run missing its target. The textbook assumption of perfectly mixed junctions looked harmless on paper, and it was the simulation that showed it was wrong for this geometry, by about 7%. Fitting a single mixing parameter, checking it against a measurement I had not used to fit it, and getting the second design within 0.005 of target made the loop between model, simulation, and redesign concrete in a way a single clean run would not have.
