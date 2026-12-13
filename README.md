<h1 align="center">PTC Creo 11 - 3D CAD Design Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>PTC Creo 11 - parametric CAD, assembly design, simulation, generative design</i></p>

<p align="center"><img src="./assets/cover.png" alt="PTC Creo 11 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Windows Install Guide</h2>

<p align="center">
  <a href="https://thompsonvishal7322.github.io/ptc-creo-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* PTC Creo 11 is parametric 3D CAD software that rebuilds features from a history tree, so edits update downstream geometry automatically.
* On day one you sketch a part, extrude it, and drop it into an assembly with a few mate constraints.
* After the model regenerates, the feature tree turns green and your part is ready to simulate or export.

## First 3 clicks

1. Click **File > New**, choose **Part** and **Solid**, then press **OK** to open a blank modeling canvas.
2. Click **Sketch** in the ribbon, pick the Front datum plane, and drag out a rectangle before clicking **OK**.
3. Click **Extrude**, type a depth in the dashboard, then press the green check to build the solid.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New file |
| Ctrl+O | Open file |
| Ctrl+S | Save file |
| Ctrl+Z | Undo last action |
| Ctrl+D | Regenerate model |
| Ctrl+G | Go to model tree search |
| F5 | Insert a new feature |
| Ctrl+Shift+E | Export to STEP |
| Ctrl+M | Switch to assembly mode |
| F7 | Open drawing view setup |

## Next steps

* **Assembly mates** - Place two parts and constrain them with pin and slider mates to see motion.
* **Generative design study** - Open the Generative Design extension and set up a simple bracket study.
* **Drawing templates** - Create a drawing sheet from the default template and drop in base views.

## FAQ

### Why does my feature show a red regeneration failure?
A red feature means the sketch or reference lost its parent, usually after deleting geometry earlier in the tree. Right-click the feature, choose Edit Definition, and reselect the reference plane or edge.

### Can I open SolidWorks or STEP files directly?
Yes. Use File > Open and pick the .sldprt, .step, or .iges filter; Creo will import and convert the geometry into a feature tree.

### What is the difference between Part and Assembly mode?
Part mode builds a single solid with a feature tree, while Assembly mode places existing parts and adds mates between them. Switch with Ctrl+M from an open part.

## Notes

PTC Creo is a trademark of PTC Inc. This page is an independent quick-start reference for Windows desktop users and is not affiliated with the vendor.

<!-- m:156a9b4a14 -->
