# Prime Harmony

Explore the harmonies of the primes by moving your mouse around the screen, fine fune withe **←** or **→** on your keyboard. For some widths, you'll see vertical bars where there are no primes. Of course if you want to fully understand the pattern here, just read the recent proof of the Riemann Theorem.

[View the interactive sketch](https://smcateer.github.io/prime_harmony/)

## How it works

1. The horizontal mouse position defines the width of the drawing area.
2. Each pixel corresponds to an integer n = x + width × y, where x is one-based and y is zero-based.
3. Prime numbers are coloured white; all other numbers are black.
4. The pattern is redrawn as the width changes. The prime factorisation of the width is displayed in the centre of the screen.

## Controls

- Move the mouse horizontally (or touch the canvas) to change the width.
- Press **←** or **→** to decrease or increase the width by exactly one pixel. Hold either key to step continuously.

## Implementation

The original Processing sketch was created by Stephen Mc Ateer on 29 November 2014. The browser version was produced with AI assistance (ChatGPT) in December 2026, based on the original sketch. It uses JavaScript Canvas, the Sieve of Eratosthenes, and Roboto at weight 100 and width 100%.

Open `index.html` locally or use the GitHub Pages link above.

Released under the GNU General Public License, version 2.
