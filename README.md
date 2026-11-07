<a href="https://elementarium.app">
  <img src="assets/elementarium-banner.svg" alt="Elementarium: structural analysis that opens like a web page" width="100%"/>
</a>

### Hi, I'm Jan 👋

I'm the founder of **[Elementarium](https://elementarium.app)**, which does structural analysis and design entirely in the browser. I write the finite element core in C++ and compile it to WebAssembly, so a 90,000-DoF bridge solves in seconds on your own machine. There's nothing to install and no licence server.

<table>
  <tr>
    <td align="center" width="25%"><a href="https://elementarium.app"><img src="assets/steel-hall.webp" alt="Steel hall"/></a><br/><sub><b>Steel hall</b><br/>372 DoF · 57 ms</sub></td>
    <td align="center" width="25%"><a href="https://elementarium.app"><img src="assets/concrete-floor.webp" alt="Concrete floor"/></a><br/><sub><b>Concrete floor</b><br/>294 DoF · 49 ms</sub></td>
    <td align="center" width="25%"><a href="https://elementarium.app"><img src="assets/lattice-tower.webp" alt="Lattice tower"/></a><br/><sub><b>Lattice tower</b><br/>498 DoF · 72 ms</sub></td>
    <td align="center" width="25%"><a href="https://elementarium.app"><img src="assets/road-overpass.webp" alt="Road overpass"/></a><br/><sub><b>Road overpass</b><br/>91,302 DoF · 6.6 s</sub></td>
  </tr>
</table>

- **Model:** frames, slabs, walls and shells. The shell elements carry a true drilling DoF.
- **Analyse:** linear static, modal, buckling (α<sub>cr</sub>) and second-order with EN 1993-1-1 imperfections.
- **Design:** steel checks to EN 1993 and AISC 360. Every utilisation shows the clause it comes from.
- **Engine:** a multithreaded C++ solver running as WebAssembly, on desktop, tablet or phone.

<p>
  <a href="https://elementarium.app"><img src="https://img.shields.io/badge/Try_Elementarium-free-2563eb?style=for-the-badge" alt="Try Elementarium free"/></a>
</p>

#### Open source

**[edubeam](https://github.com/janvorisek/edubeam)** ![stars](https://img.shields.io/github/stars/janvorisek/edubeam?style=social) is a 2D beam and truss solver for students and teachers, with moment, shear and deflection diagrams in 18 languages. Try it at [edubeam.app](https://edubeam.app).
