# AreaIQ — Neighbourhood Intelligence for Bangalore

AreaIQ helps you pick the right neighbourhood in Bangalore. Enter a pincode and get a scored report card across 6 dimensions — Air Quality, Essentials, Lifestyle, Connectivity, Population Density, and Affordability — covering 129 Bangalore pincodes.

## Features

**Insights** — A flippable scorecard per pincode with ranks, percentiles, and a shareable card so you can send your area's score to anyone.

**Compare** — Head-to-head comparison between two pincodes. Includes a verdict engine that generates a winner with dimension-by-dimension breakdown and shareable "end the argument" copy.

**Reach** — Pin your office address (or choose a preset like Manyata Tech Park), set a commute time limit, weight the dimensions you care about, and get a ranked list of Bangalore neighbourhoods that fit your window. Commute data is cached per ~110m grid bucket for fast re-ranking as you tweak weights.

## Data Sources

- **Air Quality** — Sentinel-5P satellite NO2 data calibrated against ground monitoring stations
- **Essentials & Lifestyle** — Hospital, school, bank, café, restaurant, and park density per pincode
- **Connectivity** — Metro access, bus routes, and commute time estimates
- **Affordability** — 2BHK rental prices per pincode
- **Population Density** — Census data

See [/methodology](/methodology) on the live site for full scoring details.

## Tech Stack

- **Next.js 16** (App Router) + React 19, TypeScript
- **Tailwind CSS v4**
- **Convex** — backend database and serverless functions
- **Leaflet** — maps
- **Vercel** — deployment and analytics

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

You'll need a Convex project set up and the environment variables configured — see `.env.example` if present, or the Convex dashboard for the required keys.

## Background

Built at the GrowthX AI Weekender sprint.
