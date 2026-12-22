# Lily Garden — For You My Wifey

A romantic interactive 3D lily garden made for Yana. The scene follows your real local clock: golden hour in the late afternoon, then sunset, dusk, moonrise and a starry night (about 15:00 to 21:00), and back to daylight after dawn. When the countdown reaches 15 seconds, the fireflies gather and spell “For You My Wifey”. In the last 10 seconds they spell each number (10, 9, 8 … 1). When the countdown reaches zero, an "Open letter" button appears (the letter opens only when Yana clicks it), the fireflies gather to spell “Happy New Year”, and the fireworks begin.

## Features

- Interactive 3D lily garden with a gently orbiting camera
- Fireflies that come out when the countdown reaches 15 seconds and spell “For You My Wifey”. For the last 10 seconds they count down 10, 9, 8 … 1, with a bell tick that rises in pitch for each number, then spell “Happy New Year” and the fireworks begin. After the countdown they show for about 16 seconds, then fade out so the fireworks stand out; a “Show/Hide fireflies” button lets you bring them back or hide them early
- Live countdown to the next New Year
- Fireworks in the night sky by the moon: peonies, rings, willows, palm bursts, hearts, stars and written words ("For You My Wifey", "I Love You" and more). Each shell has a mortar thump, a rising whistle, and a real explosion recording from fireworks.js.org (the same clips as the portfolio New Year countdown, embedded as MP3) with a short outdoor reverb (at night and when the countdown reaches zero)
- Sound (ambient pad, plucks, crickets and firework booms) plays right from the start when the browser allows it; if the browser blocks autoplay, the first tap, click or key press starts it (the sound button pulses until then)
- Eye button (or H) hides the whole interface for a clean view of the garden; click the dimmed eye again (or press Esc) to bring it back
- Day/night that follows the real time of day (golden hour late afternoon, sunset ~17:30, dusk ~19:00, moonrise, starry night from ~21:00)
- Day/Night button to override the clock, replay (returns to real time), and sound toggle

## Run it

Open [`index.html`](./index.html) in a modern browser. It works offline.

To preview the countdown finale after eight seconds, open the page with `?testCountdown=8` appended to its URL, for example:

```text
index.html?testCountdown=8
```

