# Meibomian Gland Dysfunction (MGD) Detector — Frontend

Web client for an AI-assisted screening tool for Meibomian Gland Dysfunction (MGD), a common cause of dry eye disease. Users upload an eye image, the paired backend runs it through a trained model, and the app shows the result on a dashboard alongside scan history.

## Features

- Upload an eye image for analysis
- Dashboard showing the latest scan result
- History of previous scans

## Tech stack

- Vite, React, TypeScript
- shadcn-ui, Tailwind CSS

## Related

- [meibomian-backend](https://github.com/Anton-gil/meibomian-backend) — Python API that serves the MGD detection model

## Getting started

```sh
git clone https://github.com/Anton-gil/meibomian--frontend.git
cd meibomian--frontend
npm i
npm run dev
```
