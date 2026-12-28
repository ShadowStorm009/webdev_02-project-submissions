# Type Master — Monkeytype Clone

Extend the existing **Type Master** starter code implemented in class using HTML, CSS, and vanilla JavaScript. Fix edge cases in its existing DOM logic and expand it into a real-time typing test inspired by Monkeytype.

## Starter Code Download

Download the [Type Master starter ZIP](./type-master-starter.zip) from this repository. It contains the existing in-class starter source and its requirements.

1. Click the ZIP link above. If GitHub opens a file preview, click **Download raw file**.
2. Extract the downloaded ZIP on your computer.
3. Copy the extracted application files (`index.html` and `script.js`; the starter's styles are in `index.html`) into your submission folder:

   ```text
   submissions/ROLL_NUMBER_STUDENT_NAME/type-master/
   ```

4. Extend the existing starter code in those files.

Do **not** submit the ZIP itself as your completed assignment. Do not rebuild the application instead of extending the existing starter code.

## Existing starter code

The starter project contains:

- **HTML (`index.html`):** A hardcoded word (`Welcome`) split into `<span class="letter">` elements, with `.current` on the first letter and an `<input type="text" id="input-field">`.
- **CSS (inside `<style>`):** Basic visual states for `.correct` (green), `.incorrect` (red), and `.current` (underline).
- **JavaScript (`script.js`):** Selects `allLetters` using `document.querySelectorAll('.letter')` and `inputField` using `#input-field`, listens to the input event, and uses `updateLetterDetails(input)` to move `.current` forward and apply `.correct` or `.incorrect` to the previous letter.

## Required tasks

### 1. Fix existing edge cases

- **Handle Backspace properly:** Currently, deleting a character still moves `.current` forward and leaves `.correct`/`.incorrect` classes behind. Update `updateLetterDetails(input)` to re-evaluate the letters or handle Backspace using the `keydown` event so classes are cleanly removed when deleting.
- **Prevent out-of-bounds errors:** Stop the code from throwing a `TypeError` when `input.length` reaches or exceeds `allLetters.length` (when the user finishes the word).
- **Handle empty input:** Ensure `previousLetterIndex` is not `-1` when the user clears the input field.

### 2. Dynamic words and sentences

- Instead of hardcoding `<span>` tags in HTML, store an array of words or quotes in `script.js`.
- Write a function to dynamically create `<span class="letter">` elements and append them to the container using `document.createElement`.
- Re-select `allLetters` after rendering a new word or sentence.

### 3. Timer, stats, and reset

- **Timer:** Start a countdown timer (for example, 30 or 60 seconds) using `setInterval` on the first keystroke.
- **Stats:** Calculate and display **WPM (Words Per Minute)** and **Accuracy %** when the timer ends or the text is completed.
- **Reset button:** Add a button with a `click` event listener to clear `#input-field`, reset the timer, and load a fresh word or sentence.

## DOM events to practice

Practice the following events as appropriate for the required tasks:

- **`input`** — Already used in the starter code to track the text inside `#input-field`.
- **`keydown`** — Useful for detecting Backspace, Escape, or Tab + Enter shortcuts.
- **`click`** — Trigger the Reset button or timer mode buttons (15s / 30s / 60s).
- **`focus` / `blur`** — Highlight or dim the typing area when the user clicks in or out of `#input-field`.
- **`DOMContentLoaded`** — Render the initial word or sentence automatically when the page loads.

## Bonus challenges (optional)

These are optional extensions, not compulsory requirements:

- **Rebuild with Tailwind CSS:** Replace the custom `<style>` block with Tailwind CSS (via CDN or CLI) to build a sleek, responsive, Monkeytype-inspired dark UI (for example, slate/zinc background, yellow accent caret, and muted untyped letters).
- **Smooth blinking caret:** Replace the underline on `.current` with a smooth blinking vertical caret (`|`) animation that moves cleanly from letter to letter.
- **Test modes and toggles:** Add Monkeytype-style mode selectors:
  - Time mode: 15s / 30s / 60s / 120s.
  - Words mode: 10 / 25 / 50 / 100 words.
  - Modifiers: toggle punctuation and numbers on or off.
- **Keyboard shortcuts:** Implement Monkeytype's quick-restart shortcuts (Tab + Enter or Esc) using `keydown` events.
- **Detailed results screen:** After the test ends, display Raw WPM, Net WPM, Accuracy %, Characters (correct/incorrect/extra), and a Consistency stat.
- **Theme switcher:** Add a dropdown or button to switch between popular Monkeytype themes (for example, Serika Dark, Dracula, Nord, or Light).
- **Personal best with `localStorage`:** Save and display the user's highest WPM score per mode using `localStorage`.
- **Sound effects (optional):** Play subtle mechanical keyboard click sounds on keystrokes (and an error sound on mistakes) using the Web Audio API or `<audio>` tags, with a mute toggle.

Follow the [main submission instructions](../../README.md) to submit your completed project.
