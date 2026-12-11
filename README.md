# 🚀 Docking-Undocking Mission

A browser-based space simulation built with JavaScript, **p5.js**, and **p5.play**. Navigate your spacecraft through orbit toward the space station and complete the docking sequence!

🔗 **[Play the Live Demo](https://anushreya-satish.github.io/Docking-and-Undocking-Mission/)**

## 🎮 Controls & Gameplay
* **Arrow Keys:** Steer the spacecraft (`spacecraft2`) and switch thruster/attitude visuals (`Img1`–`Img4`):
  * **Left Arrow:** Move left (`Img4`).
  * **Right Arrow:** Move right (`Img3`).
  * **Up Arrow:** Move up (`Img1`).
  * **Down Arrow:** Switch thruster view (`Img2`).
* **Docking Goal:** Line up the spacecraft at the docking coordinates (`x = 592, y = 470`) to trigger `hasDocked = true` and display **!Docking Successfull!**.

## 💡 What I Practiced
* Preloading space and station graphics (`spacebg.jpg`, `iss.png`, and spacecraft sprites) and scaling sprites on a `1500x700` canvas.
* Handling continuous keyboard input (`keyDown`) to update sprite positions and swap sprite images dynamically.
* Tracking mission state with a boolean flag (`hasDocked`) and custom typography (`Stargaze`).
