<h1 align="center">🔬 PhysicsLab by Alimul AVRO</h1>

<p align="center">
  <strong>Interactive web physics laboratory covering mechanics, optics, waves, and electric circuits</strong><br />
  6 live simulations · 3 concept guides · Pure HTML, CSS &amp; JavaScript
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Simulations-6%20Interactive%20Labs-6366f1?style=for-the-badge" alt="6 Interactive Labs" />
  <img src="https://img.shields.io/badge/Stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-0ea5e9?style=for-the-badge" alt="HTML CSS JS" />
</p>

---

An interactive physics simulation website that helps students and enthusiasts learn physics concepts through engaging visualizations and simulations.

<!-- tour:start (made from the release notes and the tour on alimul-avro.github.io, so edit it there) -->
## Try it live

Motion, waves, lenses and circuits to play with. **[Open PhysicsLab](https://alimul-avro.github.io/physics-lab/)**. It is free and runs in your browser.

<a href="https://alimul-avro.github.io/physics-lab/"><img src="https://alimul-avro.github.io/home/img/tool-physics-lab.webp" width="560" alt="PhysicsLab" /></a>
<!-- tour:end -->

## Features

- Interactive physics simulations
- Glassmorphism UI design with neon effects
- Responsive layout for all devices
- Educational content and explanations
- Real-time parameter adjustments
- Multiple simulation categories

## Simulations

1. **Projectile Motion**
   - Adjust initial velocity and angle
   - Visualize trajectory path
   - Real-time calculations

2. **Wave Interference**
   - Constructive and destructive interference
   - Adjustable frequency and amplitude
   - Wave pattern visualization

3. **Circuit Builder**
   - Build simple electrical circuits
   - Calculate voltage, current, and resistance
   - Visual electron flow

4. **Lens Simulator**
   - Adjust focal length and object distance
   - Ray diagrams and image formation
   - Image characteristics calculation

5. **Simple Harmonic Motion**

6. **Double Pendulum**

## Tech Stack

- HTML5
- CSS3 (with animations and transitions)
- Vanilla JavaScript
- Bootstrap 5
- Google Fonts (Poppins)
- Font Awesome Icons

## Project Structure

```
Physics-sim-Lab/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── main.js
│   └── simulations.js
├── concepts/
│   ├── electric-circuits.html
│   ├── newtons-laws.html
│   └── wave-interference.html
├── simulations/
│   ├── circuit-builder.html
│   ├── double-pendulum.html
│   ├── lens-simulator.html
│   ├── projectile-motion.html
│   ├── simple-harmonic-motion.html
│   └── wave-interference.html
└── images/
    ├── circuit-builder.svg
    ├── lens-simulator.svg
    ├── projectile-motion.svg
    └── wave-interference.svg
```

## Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/alimul-avro/Physics-sim-Lab.git
   ```

2. Navigate to the project directory:
   ```bash
   cd Physics-sim-Lab
   ```

3. Open `index.html` in your web browser or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve
   ```

4. Visit `http://localhost:8000` in your web browser

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

Alimul AVRO - [@alimulavro](https://alimulavro.netlify.app/)

Project Link: https://github.com/alimul-avro/Physics-sim-Lab

## Acknowledgments

- [Bootstrap](https://getbootstrap.com/)
- [Font Awesome](https://fontawesome.com/)
- [Google Fonts](https://fonts.google.com/)
- [Particles.js](https://vincentgarreau.com/particles.js/)
