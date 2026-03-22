# My Car Project

Simple TypeScript example that defines a `Vehicle` interface and a `Car` class that implements it.

## What it does

- `Vehicle` has: `make` (string), `model` (string), `year` (number), and `start(): void`.
- `Car` implements `Vehicle` and its `start()` logs `Car engine started`.
- `car.ts` creates a `Car` instance and calls `start()`.

## Run it

Prerequisites: Node.js + npm

```bash
npm install
npm run build
npm start
```

Expected output:

```text
Car engine started
```

## Files

- `car.ts` — source code
