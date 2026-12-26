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
  <img src="screenshots/app-screens.png" alt="The app on a phone-sized screen: the opening film, Home, Services and Contact, in red on black">
</p>

> This is the presentation of the project. The source code is private.

## The app

The same code runs as a native Android app, a native iOS app and a web app compiled to WebAssembly.

- **Cinematic opening.** A 20-second film through space past Saturn. The planet, its rings and the stars are drawn in Kotlin on a Compose canvas, with no video file and no 3D engine.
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
