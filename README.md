# Topic Sharing

A large static educational reference site collecting introductory notes across mathematics, economics, test preparation, computer science, and C++.

## Topic areas

- Limits, derivatives, and differential calculus
- Integral calculus
- Vectors, matrices, sequences, trigonometry, and rational functions
- Discrete mathematics and logic
- Macroeconomics
- SAT math
- SAT writing and grammar
- C++ fundamentals, arrays, pointers, functions, structures, and operators
- Introductory computer-science principles
- Morse code

The repository contains roughly 80 hand-authored HTML lesson pages connected from `index.html`.

## Run locally

No build step is required:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Tech stack

- Static HTML pages
- Shared CSS
- Font Awesome icons loaded from a CDN
- Static diagrams and screenshots

`script.js` is currently empty; navigation and content are implemented through regular page links.

## Project scope

This is a historical collection of study notes, not a complete curriculum or verified academic reference. It does not currently include site search, a content-generation pipeline, automated link checks, responsive/accessibility certification, or interactive exercises.

## Sources and licensing

The repository does not contain complete citations or licensing information for every explanation and image. Readers should verify academic content against authoritative sources, and material should not be reused until its provenance is confirmed.

No repository-wide license is currently provided.
