# Kawaii Cat Loading Screen

## Project Overview

This project creates an animated, kawaii-style cat face loading screen using HTML, CSS, and JavaScript.  It's designed to be a visually appealing placeholder while content is loading. The animation is purely CSS-based, making it lightweight and performant.

## Technology Stack

*   **HTML:**  Provides the basic structure and elements for the cat face.
*   **CSS:**  Handles all styling, positioning, and animations.
*   **JavaScript:**  Currently not used for core functionality, but includes a placeholder for potential future use (e.g., hiding the loading screen after content loads).
*   **Vite:**  Used as a fast development server and build tool.

## File Structure

*   **`index.html`:**  The main HTML file containing the structure of the cat face.
*   **`style.css`:**  Contains all the CSS styles and animations.
*   **`script.js`:**  A JavaScript file (currently with placeholder comments).
*   **`package.json`:**  Node.js package file, including scripts for running the development server.

## CSS Styling

The `style.css` file contains all the styling and animation details. Here's a breakdown:

### Global Styles

*   **`body`:**
    *   `display: flex;`, `flex-direction: column;`, `justify-content: center;`, `align-items: center;`: Centers the content both horizontally and vertically.
    *   `min-height: 100vh;`: Ensures the content takes up at least the full viewport height.
    *   `background-color: #f5e8f0;`: Sets a soft pink background color.
    *   `overflow: hidden;`: Prevents scrollbars during the animation.

### Cat Face (`.cat-face`)

*   `width: 150px;`, `height: 130px;`: Sets the size of the cat's face.
*   `background-color: #f8f8f8;`:  Soft grey color for the face.
*   `border-radius: 50%;`: Makes the face circular.
*   `box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);`: Adds a subtle shadow.
*   `animation: bob 3s infinite ease-in-out;`: Applies the bobbing animation.
*   `z-index: 1;`: Ensures the face is above the body.

### Ears (`.ear`, `.left-ear`, `.right-ear`, `.inner-ear`)

*   Uses CSS triangles (borders) to create the ear shapes.
*   `.left-ear` and `.right-ear`:
    *   `top: -22px;`: Positions the ears slightly above the face.
    *   `transform-origin`: Sets the origin for the wiggle animation.
    *   `animation: wiggleLeftEar/wiggleRightEar 2s infinite;`: Applies the wiggling animation.
*   `.inner-ear`:
    *   `border-bottom: 25px solid #f4c4d4;`:  Soft pink color for the inner ear.
    *   `top: 10px;`, `left: 50%;`, `transform: translateX(-50%);`: Centers the inner ear within the outer ear.

### Eyes (`.eye`, `.left-eye`, `.right-eye`, `.pupil`, `.highlight`)

*   `.eye`:
    *   `width: 30px;`, `height: 30px;`: Sets the size of the eyes.
    *   `background-color: #fff;`: White eyes.
    *   `border-radius: 50% 50% 40% 40%;`: Creates a slightly oval shape.
    *   `top: 40px;`: Positions the eyes on the face.
*   `.left-eye`, `.right-eye`:
    *   `animation: blink 4s infinite;`: Applies the blinking animation.
*   `.pupil`:
    *   `background-color: #333;`: Black pupils.
    *   `top: 50%;`, `left: 50%;`, `transform: translate(-50%, -50%);`: Centers the pupil within the eye.
*   `.highlight`:
    *   `background-color: rgba(255, 255, 255, 0.9);`: White highlight.
    *   `top: 2px;`, `left: 2px;`: Positions the highlight in the top-left corner of the pupil.
    *   `animation: sparkle 2s infinite;`:  Applies the sparkle animation.

### Nose (`.nose`, `.nose-shine`)

*   `.nose`:
    *   `background-color: #f4c4d4;`: Soft pink nose.
    *   `border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;`: Creates a rounded, slightly asymmetrical nose shape.
    *   `top: 65px;`, `left: 50%;`, `transform: translateX(-50%);`: Centers the nose on the face.
*   `.nose-shine`:
    *   `background-color: rgba(255, 255, 255, 0.8);`: White shine on the nose.

### Mouth (`.mouth`)

*   `border-bottom: 3px solid #f4c4d4;`: Soft pink mouth.
*   `border-radius: 0 0 50% 50%;`: Creates a curved mouth shape.
*   `top: 75px;`, `left: 50%;`, `transform: translateX(-50%);`: Centers the mouth below the nose.
*   `animation: mouthMove 3s infinite;`: Applies the mouth movement animation.

### Whiskers (`.whisker`, `.left-whisker1/2/3`, `.right-whisker1/2/3`)

*   `.whisker`:
    *   `width: 25px;`, `height: 2px;`: Sets the size of the whiskers.
    *   `background-color: #b0b0b0;`: Soft grey whiskers.
*   `.left-whisker1/2/3`, `.right-whisker1/2/3`:
    *   `transform: rotate(...) scaleX(-1);`:  Rotates and flips the whiskers.
    *   `transform-origin`:  Sets the origin for the twitch animation.
    *   `animation: whiskerTwitch 4s infinite ...;`: Applies the twitching animation with different delays.

### Blush (`.blush`, `.left-blush`, `.right-blush`)

*   `background-color: rgba(255, 192, 203, 0.5);`: Semi-transparent pink blush.
*   `top: 70px;`: Positions the blush on the cheeks.

### Cat Body (`.cat-body`)

*   `width: 110px;`, `height: 60px;`: Sets the size of the body.
*   `background-color: #f8f8f8;`: Soft grey body.
*   `border-radius: 40% 40% 30% 30%;`: Creates a rounded body shape.
*   `top: -12px;`: Positions the body slightly overlapping the face.
*   `z-index: 0;`: Ensures the body is behind the face.

### Paws (`.paw`, `.left-paw`, `.right-paw`)

*   `background-color: #f4c4d4;`: Soft pink paws.
*   `border-radius: 50% 50% 20% 20%;`: Creates rounded paw shapes.
*   `bottom: -5px;`: Positions the paws at the bottom of the body.
*   `animation: pawMove 2s infinite;`: Applies the paw movement animation.

### Tail (`.tail`)

*   `width: 20px;`, `height: 70px;`: Sets the size of the tail.
*   `background-color: #f8f8f8;`: Soft grey tail.
*   `border-radius: 50% 90% 0 0;`: Creates a curved tail shape.
*   `bottom: 8px;`, `left: -18px;`: Positions the tail.
*   `transform-origin: 50% 100%;`: Sets the origin for the wagging animation.
*   `animation: tailWag 2s infinite ease-in-out;`: Applies the tail wagging animation.

### Text (`.text`)

*   `font-family: 'Comic Sans MS', cursive, sans-serif;`: Sets a kawaii-style font.
*   `font-size: 72px;`: Large font size.
*   `font-weight: bold;`: Bold text.
*   `color: #f4c4d4;`: Soft pink text color.
*   `bottom: 10px;`: Positions the text just above the bottom of the container.
*   `left: 50%;`, `transform: translateX(-50%);`: Centers the text horizontally.
*   `text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);`: Adds a subtle text shadow.
*   `z-index: 2;`: Ensures the text is above the body.

## Animations

*   **`blink`:**  Makes the eyes blink by scaling the vertical height.
*   **`wiggleLeftEar` / `wiggleRightEar`:**  Makes the ears wiggle by rotating them.
*   **`whiskerTwitch`:**  Makes the whiskers twitch by slightly moving and rotating them.  Uses CSS variables (`--initial-rotation`) for easier customization.
*   **`bob`:**  Makes the cat head bob up and down.
*   **`mouthMove`:**  Subtly animates the mouth.
*   **`tailWag`:**  Makes the tail wag back and forth.
*   **`pawMove`:**  Makes the paws move up and down slightly.
*   **`sparkle`:**  Makes the highlights in the eyes sparkle by changing opacity and scale.

## JavaScript

The `script.js` file currently contains only a placeholder comment.  It suggests how you could use JavaScript to hide the loading screen and show the main content once it's loaded:

```javascript
// No JavaScript needed for this simple animation-based loading screen.
// If you had actual loading to do, you could add a function here
// to hide the cat face and show the main content once loading is complete.
// For example:
// window.onload = function() {
//   document.querySelector('.cat-face').style.display = 'none';
//   // Show your main content here
// };
```

## Usage

1.  **Clone the repository** (if applicable).
2.  **Open the project folder** in your terminal.
3.  **Run `npm install`** (if you have a `package.json` with dependencies).
4.  **Run `npm run dev`** to start the Vite development server.
5.  **Open the provided URL** in your browser.

## Customization

*   **Colors:** Change the `background-color` and color properties in `style.css` to customize the colors of the cat, background, and text.
*   **Sizes:** Adjust the `width` and `height` properties of the various elements to change their sizes.
*   **Animations:** Modify the `@keyframes` rules to change the animation timings, durations, and effects.  You can add or remove animations as needed.
* **Font:** Change the font-family of the text element.

## Dependencies
*   **Vite:**  Used for the development server and build process.  It's listed as a dev dependency in `package.json`.
