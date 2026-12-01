---
layout: project
title: "Countercurrent Hemodialysis Exchange Simulator"
collection: projects
permalink: /projects/hemodialysis-simulator/
excerpt: "An interactive countercurrent mass-transfer model of a hemodialyzer, from fiber-level solute exchange to full-session dialysis adequacy."
image: /assets/images/hemodialysis-simulator-preview.png
order: 5
domain: "Physiological Modeling"
featured: false
result: "Live model shows countercurrent flow clearing roughly 30&ndash;35% more urea per pass than co-current; default session reaches Kt/V &asymp; 1.5."
role: "Independent project: model, numerics and interactive web app"
tools: ["JavaScript", "SVG", "Finite-difference shooting method", "Urea kinetics"]
repo: "https://github.com/Fraede/hemodialysis-simulator"
card: "Interactive hollow-fiber dialyzer model linked to Kt/V adequacy. Try it in the browser."
---
## Project Overview

This project models solute transport across a hollow-fiber hemodialyzer, the core exchange unit of a dialysis machine, in which blood and dialysate flow on opposite sides of a semipermeable membrane, in opposite directions. That countercurrent arrangement keeps a concentration gradient present along the entire length of the fiber, and it's the reason a dialyzer clears far more urea than the same device would running co-current.

Rather than another script that produces static plots, this is a live, adjustable simulation: drag the blood and dialysate flow rates, change the solute, or flip the flow configuration, and the exchange model resolves in real time, feeding directly into a full dialysis session simulator that reports whether the session actually clears enough urea to count as adequate treatment.

## Live Demo

<div style="position:relative; width:100%; padding-bottom:56px; margin: 1.5em 0;">
  <iframe src="{{ site.baseurl }}/assets/interactive/hemodialysis-simulator.html"
          style="width:100%; height:2350px; border:1px solid #2C343B; border-radius:10px;"
          loading="lazy" title="Countercurrent Hemodialysis Exchange Simulator">
  </iframe>
</div>

*Adjust Q<sub>B</sub>, Q<sub>D</sub>, and K<sub>o</sub>A above, or toggle countercurrent vs. co-current flow, to see clearance and dialysis adequacy update live.*

## Objectives

- Model solute transport across a hollow-fiber dialyzer using a discretized axial mass balance
- Solve the countercurrent configuration as a boundary-value problem via a numerical shooting method
- Quantify the clearance advantage of countercurrent over co-current flow for a given membrane and flow rates
- Extend single-pass clearance into a full-session, single-pool urea kinetic model
- Build the entire simulation and visualization as a dependency-free, real-time interactive tool

## Methods and Tools

- JavaScript (vanilla, no frameworks or libraries)
- Finite-difference discretization of the axial mass balance
- Shooting method for the countercurrent boundary value problem
- Single-pool, variable-volume urea kinetics (Kt/V, urea reduction ratio)
- SVG-based real-time data visualization
- HTML/CSS design system matched to site branding

## Results

### Countercurrent vs. Co-current Clearance

At representative clinical flow rates (Q<sub>B</sub> = 300 mL/min, Q<sub>D</sub> = 500 mL/min, urea K<sub>o</sub>A = 800 mL/min), the countercurrent configuration clears roughly 30&ndash;35% more urea per pass than the same dialyzer run co-current. The model recovers this gap directly from the mass balance rather than assuming it, which is the actual engineering reason clinical dialyzers are built countercurrent.

### Concentration Profile Along the Fiber

Plotting blood- and dialysate-side concentration against position along the fiber produces the signature crossing profile of a countercurrent exchanger: dialysate concentration is highest where it exits (adjacent to the blood inlet) and falls to zero at its fresh inlet, while blood concentration falls monotonically along its own flow path. The two curves stay separated across the full fiber length, which is what sustains a transfer gradient end to end &mdash; the property a co-current design loses partway through.

### Dialysis Adequacy (Kt/V and URR)

Feeding the resolved clearance into the session model at default patient parameters (V = 40 L, pre-dialysis BUN = 70 mg/dL, 240-minute session) yields a Kt/V near 1.5 and a urea reduction ratio near 77%, both comfortably above the standard adequacy thresholds (Kt/V &ge; 1.2, URR &ge; 65%). Lowering blood flow or shortening the session pushes both metrics toward, and eventually below, the adequacy line &mdash; making the clinical stakes of the flow-rate and duration choices visible directly in the tool.

## Key Skills Demonstrated

- Numerical methods for boundary value problems (shooting method)
- Mass transfer / transport phenomena modeling
- Renal physiology and dialysis adequacy metrics
- Real-time interactive data visualization (SVG, vanilla JS)
- Translating a clinical engineering system into an accessible, first-principles tool

## Repository

[View the GitHub Repository](https://github.com/Fraede/hemodialysis-simulator)

## Takeaways

Building this made the countercurrent-vs-co-current distinction concrete in a way that reading about it in a hemodialysis design course didn't: watching the concentration curves stay separated (or collapse together, in co-current mode) shows exactly where the extra clearance comes from, rather than just stating that it exists. Connecting the exchange model to Kt/V also reinforced how a device-level transport parameter propagates all the way to a clinical adequacy decision &mdash; the same kind of link between component-level design and system-level outcome that shows up throughout biomedical engineering.
