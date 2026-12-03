# Urban Air Quality Assistant

A GenAI-powered assistant that helps families and communities get through severe winter smog and urban air pollution.

**Live demo:** https://vaijayanti06.github.io/urban-air-quality-assistant/ (built-in plan only; the Claude-powered plan and chat run when the page is hosted as a Claude artifact)

Enter your location, today's air reading and how your household lives (who's at higher risk, home, heating, cooking fuel, commute, exercise, budget). The assistant builds a plan in three parts:

- **Low-exposure day**: a timeline of when to go out, how to travel and what to wear.
- **Indoor air**: purifiers, a home-made box-fan filter, sealing gaps, kitchen exhaust, and indoor smoke sources to avoid.
- **Cleaner swaps**: lower-emission alternatives for commuting, heating, cooking and waste.

Each suggestion explains how it works and estimates its direct impact: the share of daily PM2.5 dose it removes, the CO₂ it saves each month, and its cost. Tick the actions you'll take and an impact meter totals them up, including the cigarette-equivalent of smoke kept out of your family's lungs.

## Features

- Converts US AQI, India AQI (NAQI) or raw PM2.5 into µg/m³, shows it as cigarettes per day and as a multiple of the WHO guideline, on a colour-coded gauge.
- **Personalize with Claude**: generates a plan tailored to the city's smog sources, transport options and the household profile.
- **Ask about your air**: a chat that knows your profile and current plan.
- Built-in rules engine, so the app still produces a plan when Claude isn't available.
- Light and dark themes; works on phones.

## Running it

It's a single file with no build step: open `index.html` in a browser. The Claude-powered features work when the page runs as a Claude artifact; when you open the file on its own, it uses the built-in rules.

## How the estimates work

- PM2.5 conversion uses the US EPA (2024) and India CPCB NAQI breakpoints.
- Cigarette equivalence uses Berkeley Earth's rule of thumb: 22 µg/m³ of PM2.5 for a day ≈ 1 cigarette.
- Dose cuts combine multiplicatively and are capped at 85%.
- CO₂ per passenger-km: petrol car 0.17 kg, diesel car 0.19 kg, two-wheeler 0.05 kg, metro or bus 0.03 kg.

These are planning estimates, not medical advice.
