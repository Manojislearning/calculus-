# Delta: Calculus Quest

A Duolingo-style game for learning the core of calculus on an Android phone.

## What it teaches

Six short units on a path. Each unit unlocks the next.

| Unit | Topic | You learn |
| --- | --- | --- |
| Warm-up | Functions and powers | slope of a line, power rules |
| 1 | Limits | plug in, factor 0/0, limits at infinity, sin x / x |
| 2 | Derivative = slope | secant to tangent, speed |
| 3 | Derivative rules | power rule, sin/cos/eˣ/ln x, product, chain |
| 4 | Max and min | f′(x) = 0, second-derivative test |
| 5 | Integrals | area under a curve, reverse power rule, definite integrals |

## Limits Lab (new)

Limits from zero, for anyone who finds limits hard. It sits on the path right after the Warm-up, before Unit 1, and is open from the start. Six small levels; each one unlocks the next:

| Level | Topic | Moving graph |
| --- | --- | --- |
| 1 | What a limit means: heading, not landing; holes; notation | two walkers close in on a hole |
| 2 | Left side, right side: x → a⁻ and x → a⁺, jumps, \|x\|/x | a jump where the two roads miss |
| 3 | Just plug it in: polynomials, fractions, roots; number, 0/0 or k/0? | |
| 4 | 0/0: factor and cancel, x³ − a³, square roots (conjugate), why cancelling is allowed | |
| 5 | Towards infinity: highest power wins; 1/x blowing up near 0 | race to 10,000; 1/x near 0 |
| 6 | Special limits and boss: sin(kx)/x, (eˣ − 1)/x, (1 + 1/n)ⁿ → e, choosing the right tool | zoom into sin x and y = x |

Every question has step-by-step explanation slides, fresh numbers each time, and the Hard button feeds **My difficulty report**, which builds the Basics level. Played levels join the Practice mix. The Notes tab has a "Limits Lab extras" rule list.

## How it teaches

- **Intuition first:** every unit opens with a moving graph you drag (secant turning into a tangent, rectangles filling an area).
- **Active recall:** short questions of four kinds: multiple choice, true/false, typed numbers and tap-the-tiles.
- **Explanation slides after every answer:** right or wrong, you get big step-by-step slides (2 to 5 steps). Tap or swipe left for the next step, swipe right to go back. A wrong answer starts with a "your answer vs right answer" slide. "Skip explanation" is there when you just want to move on.
- **No hearts:** a wrong answer comes back at the end of the lesson instead of ending it.
- **Spaced review:** the Practice tab mixes all open units and picks the ones you missed more often.
- **Fresh numbers every time:** questions are generated, so you can't memorise answers.
- **"Hard" button or swipe left:** tap Hard, or swipe a question or idea card to the left (or tap "I find this hard" after a wrong answer). It is saved and you jump straight to the next question. It goes into **My difficulty report** on the Practice tab, together with questions you keep missing.
- **Your Basics level:** the report is turned into a custom level on top of the path. It teaches the skills underneath what you found hard (negative numbers, fractions, powers, factoring, expanding brackets, slope from two points, solving ax + b = 0, trig values, e and ln, areas). **Copy report** gives a text version you can share.
- **After the game:** the Notes tab has the full rule book and a paper practice sheet with answers.

## Play on Android

1. Open the GitHub Pages link in Chrome.
2. Tap the menu (⋮), then **Add to Home screen** or **Install app**.
3. It opens full-screen like an app and works offline after the first visit.

Progress (XP, streak, crowns) is saved on the phone.

## Files

- `index.html`: the whole game
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: install and offline support
