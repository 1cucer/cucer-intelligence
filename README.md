<p align="center">
  <img src="screenshots/icon.svg" width="96" height="96" alt="CUCER INTELLIGENCE logo">
</p>

<h1 align="center">CUCER INTELLIGENCE</h1>

<p align="center">
  <b>One Kotlin codebase. Android, iOS and the web.</b><br>
  The client app and the website of the house <b>CUCER</b>.
</p>

<p align="center">
  Kotlin 2.5 · Compose Multiplatform 1.13 · Android · iOS · Kotlin/Wasm · WebGPU
</p>

<p align="center">
  <img src="screenshots/app-screens.png" alt="The app on a phone-sized screen: Home with a black hole made of particles, Services, the project room and Contact, in red on black">
</p>

> This is the presentation of the project. The full source code, app and website, is in [cucer-intelligence-app](https://github.com/1cucer/cucer-intelligence-app).

## The app

The same code runs as a native Android app, a native iOS app and a web app compiled to WebAssembly.

- **One living object.** The particle object of the website lives in the app too, drawn in shared Kotlin: a black hole on Home, a galaxy on Contact, a new form for every division. It follows the scroll and the finger.
- **Cinematic opening.** The same object plays a short film on the first launch and signs the name CUCER. Later launches play the signature alone, in under two seconds. No video file and no 3D engine.
- **A project room.** A client follows the stages, approves screens, reads messages and opens files. Today it runs on sample data.
- **One navigation, every screen size.** A bottom bar on phones, a side rail on tablets and browsers, and working back buttons and addresses on the web.
- **Two colors only.** Pure black and one red.
- **Tested.** Unit tests cover the rules, and UI tests drive the real app in the iOS simulator.

<p align="center">
  <img src="screenshots/app-desktop.png" alt="The same app in a desktop browser, with a side rail for navigation">
</p>

## The website

Plain HTML, CSS and JavaScript, with no framework.

<p align="center">
  <img src="screenshots/site-intelligence.png" alt="The CUCER Intelligence page: a black hole made of red particles behind the words One codebase. Every screen.">
</p>

- **One living object.** A particle engine draws a black hole that turns into a phone, a galaxy or the logo as you move through the page. It runs on WebGPU, falls back to WebGL 2, then to a still picture.
- **A bar that is a line of time.** Drag it from 2026 to 3000 to travel through the page.
- **A live demo.** Add a task, switch the platform, and the data stays.

<p align="center">
  <img src="screenshots/site-demo.png" alt="The live demo: a task list inside a phone drawn with red particles">
</p>

---

© CUCER. All rights reserved.
