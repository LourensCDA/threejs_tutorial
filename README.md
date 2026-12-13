# three.js tutorial: cubes that react to the mouse

A single web page made while following a three.js beginner tutorial ([video](https://www.youtube.com/watch?v=6oFvqLfRnsU)). It draws 15 white cubes at random places in a 3D scene, lit by two point lights. When the mouse moves over a cube, GSAP animates it: the cube stretches, shrinks, moves and turns. The scene resizes with the browser window.

## What it uses

- three.js (r102) and GSAP 2 (TweenMax), loaded from a CDN
- Plain HTML and JavaScript, all in `index.html`, with styles in `css/main.css`

## Run it

Open `index.html` in a browser, or serve the folder with a local server such as the VS Code Live Server extension. I also used the Prettier and Three.js Snippets extensions.
