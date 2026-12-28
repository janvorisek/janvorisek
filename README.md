<a href="https://elementarium.app">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-phone-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/hero-phone-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Elementarium. One million degrees of freedom, in a browser tab. A cooling tower vibrating in its first mode.">
  </picture>
</a>

I'm Jan. I build **[Elementarium](https://elementarium.app)**, structural analysis and steel design that runs in the browser. Its finite element engine is my C++, compiled to WebAssembly: curved shells, beams that warp, direct and multigrid solvers. The model is solved on your own machine, not on a server.

**[Open a solved steel building](https://studio.elementarium.app/example/demo-hall)** or **[the 92,073 DoF bridge](https://studio.elementarium.app/example/demo-overpass)** and press Solve. No account, nothing to install.

<br>

<a href="https://studio.elementarium.app/example/demo-overpass">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/race-phone-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/race-phone-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/race-dark.svg">
    <img src="assets/race-light.svg" width="100%" alt="Solve times in real time. Concrete floor, 337 DoF: 10 ms. Lattice tower, 498 DoF: 13 ms. Steel hall, 2,353 DoF: 45 ms. Road overpass, 92,073 DoF: 1.5 s. Building with 664 plates and 1.1 million DoF: 10 s, down from 3 minutes one version ago.">
  </picture>
</a>

<br>

## From model to report

<a href="https://studio.elementarium.app/example/demo-hall"><img src="assets/design-checks.webp" width="100%" alt="The Elementarium editor with a steel hall: loads on the left, utilization of every member on the right, and the table of design checks with the governing clause."></a>

- **Model** frames, slabs, walls and shells together. Draw them, start from one of 36 templates, or import IFC, SAF and DXF.
- **Analyze** static, modal, buckling and second-order, with imperfections to EN 1993-1-1.
- **Check steel** to EN 1993 or AISC 360, with 37 national annexes. Fire, cold-formed and stainless steel are included.
- **Work with AI.** Connect Claude, ChatGPT or any app that speaks MCP, and it builds, solves and checks in your open project.
- **Work anywhere.** Computer, tablet or phone. Edits made offline merge when you reconnect.

Every utilization comes with its clause, and the report writes the check out by hand:

<a href="https://elementarium.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/report-dark.webp">
    <img src="assets/report-light.webp" width="100%" alt="Part of a calculation report: the elastic critical moment and slenderness of a beam, with the formula, the values put in, and the EN 1993-1-1 clause.">
  </picture>
</a>

<br>

<a href="https://elementarium.app">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/theory-phone-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/theory-phone-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/theory-dark.svg">
    <img src="assets/theory-light.svg" width="100%" alt="Results against theory. I-beam in torsion: 75.6 mrad, Vlasov theory 75.6. Cylinder buckling: 0.998 of the classical load. Scordelis-Lo roof: 0.3014, published 0.3024.">
  </picture>
</a>

**[Start free at elementarium.app](https://elementarium.app)**, up to 1,000 DoF. Students get 5,000.

I also make [edubeam](https://github.com/janvorisek/edubeam), a free, open-source beam and truss solver for students.
