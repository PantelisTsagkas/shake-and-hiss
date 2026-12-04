# Shake & Hiss

**Status: ACTIVE**

Physical random numbers in the browser. Shake your phone or let the microphone listen to its own background hiss, and the app turns that sensor noise into dice rolls, coin flips, numbers in a range, or a password.

**[Try it live: shake-and-hiss.vercel.app](https://shake-and-hiss.vercel.app)**. One static HTML file, no build step, no backend.

<p align="center">
  <img src="docs/demo.gif" alt="Pressing Listen to the hiss: the mic collects about 2 seconds of noise and the die lands on a result" width="360">
</p>

## How it works

1. **Collect.** Motion sensor readings (phones) or about 2 seconds of raw microphone samples (any device) with echo cancellation, noise suppression and auto gain turned off.
2. **Measure changes, not readings.** Each reading becomes an 8-bit symbol for how much it changed since the previous one, which is close to independent.
3. **Estimate entropy.** Two checks in the style of NIST SP 800-90B: a Most Common Value estimate and a predictor estimate. The lower one wins. A Repetition Count Test rejects stuck sensors or real sound such as a TV.
4. **Credit conservatively.** Only half the measured entropy is credited, capped at 256 bits.
5. **Extract and spend.** Raw noise is hashed with SHA-256 into a seed. Results use rejection sampling, and every credited bit is spent once. Passwords also mix in `crypto.getRandomValues`, so they are at least as strong as the stronger source.

Nothing leaves the device. The "Nerd stats" panel shows the histogram, entropy estimates, a 1,000-dice chi-squared fairness test (raw vs hashed), and lets you download the raw samples as CSV.

<p align="center">
  <img src="docs/nerd-stats.png" alt="Nerd stats panel: symbol histogram, entropy estimates and a 1,000-dice chi-squared fairness test" width="320">
</p>

## Devices

Phones get two buttons: **Shake** and **Listen**. Laptops and desktops (no touch screen, so no motion events) get **Listen to the hiss** as the only main action.

<p align="center">
  <img src="docs/phone.png" alt="Phone layout with Shake and Listen buttons, showing a number between 1 and 100" width="300">
</p>

## Structure

- `index.html`: the whole app (markup, styles, browser code)
- `stats.js`: pure statistics helpers (entropy estimates, crediting, chi-squared), no browser APIs
- `og.png`: link preview image for social sharing (deployed with the site)
- `docs/`: README screenshots and demo GIF, captured from the real app with real microphone noise (not deployed)

## Deploy

Static site on Vercel, no build step. The GitHub repo is connected to the Vercel project: every push to `main` deploys to production, and other branches get preview URLs. `.vercelignore` limits the upload to `index.html`, `stats.js` and `og.png`.

Manual fallback: `vercel --prod` from a linked checkout.
