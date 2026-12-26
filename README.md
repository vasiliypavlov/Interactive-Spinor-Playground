# Interactive Spinor Playground: Table, Belt, and Bloch Sphere

[![Interactive Demo](https://img.shields.io/badge/Interactive_Demo-Open_Web_App-blue?style=for-the-badge&logo=googlechrome&logoColor=white)](https://vasiliypavlov.github.io/Interactive-Spinor-Playground/)

This page combines a rotation table with two visualizations to make spinor topology tangible. You can explore how 360° rotations flip the sign and 720° restores it.

- **Rotation Table**: Click any cell to set the cumulative angle. The main diagonal shows angle doubling, while the anti-diagonal sums to 720° for untangling. In 3D mode, the table switches to quaternion composition for axes X, Y, and Z.
- **Angle Slider**: Drag the slider to change θ from 0° to 720°. The spinor state updates in real time (e.g., +ψ → −ψ → +ψ), and the status line explains the current physical meaning.
- **Dual Canvas Visuals**: The left canvas draws a Dirac belt that twists as you rotate and untangles at 720°. The right canvas shows a Bloch-sphere phase vector whose direction follows θ/2, with a red trail marking the path.
- **Untangle Animation**: When θ is near 720°, the button becomes active and animates the belt untying without rotating the buckle, demonstrating topological triviality.
---

**Optimization Tip:** You can adjust the rotation angles by editing the `angles` array, and customize the 3D-mode quaternion products in the `quatMul` object to explore different rotation combinations.
