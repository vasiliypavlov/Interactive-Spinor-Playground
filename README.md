[![Interactive Demo](https://img.shields.io/badge/Interactive_Demo-Open_Web_App-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://vasiliypavlov.github.io/Interactive-Spinor-Playground/)

---

## Interactive Spinor Playground: Table, Belt, and Bloch Sphere

This page combines a rotation table with two visualizations to make spinor topology tangible. You can explore how 360° rotations flip the sign and 720° restores it.

- **Rotation Table**: Click any cell to set the cumulative angle. The main diagonal shows angle doubling, while the anti-diagonal sums to 720° for untangling. In 3D mode, the table switches to quaternion composition for axes X, Y, and Z.
- **Angle Slider**: Drag the slider to change θ from 0° to 720°. The spinor state updates in real time (e.g., +ψ → −ψ → +ψ), and the status line explains the current physical meaning.
- **Dual Canvas Visuals**: The left canvas draws a Dirac belt that twists as you rotate and untangles at 720°. The right canvas shows a Bloch-sphere phase vector whose direction follows θ/2, with a red trail marking the path.
- **Untangle Animation**: When θ is near 720°, the button becomes active and animates the belt untying without rotating the buckle, demonstrating topological triviality.

---

## Step-by-Step Grover Tracing & Two-Qubit Gates

The two-qubit app now lets you walk through the circuit one tick at a time, so you can watch the Grover |11⟩ algorithm amplify the target amplitude.

- **Step Scrubber**: A slider in the circuit header moves from 0 to N. Gates in future columns are dimmed, and a red vertical cursor marks the current tick. The Bloch spheres and amplitude table update to show the state exactly at that step.
- **Gate Tooltips**: Hover over any gate button or circuit chip to see a short description (e.g., "CZ: инвертирует фазу |11⟩"). Circuit chips also show a tooltip and can be clicked to delete.
- **New CZ Gate**: Added to both the control panel and the circuit model. It flips the sign of |11⟩, which is crucial for Grover's oracle step.
- **Grover Preset**: The page now loads with the 7-tick Grover |11⟩ circuit by default. Scrub through the ticks to see the CZ oracle flip the phase and the final Hadamards concentrate probability into |11⟩.
