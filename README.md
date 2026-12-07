# RainScope
Static HTML/CSS/JS. No build, API key, database or npm dependencies. Personal non-commercial use only under Open-Meteo free hosted API and Vercel Hobby terms.

## Local test
Run `python -m http.server 8000` in this folder and open http://localhost:8000. GPS requires HTTPS or localhost and browser permission.

## Vercel
Upload these files to a GitHub repository. In Vercel, choose Add New > Project, import repository, choose Other framework preset, leave build command blank and output directory at default (project root), deploy. The site must have index.html at its root.

## Notes
Three saved locations are stored in localStorage on the current device/browser. Search is Sri Lanka only; GPS uses exact coordinates with permission and sends them to Open-Meteo. Default is Kandy. Forecasts use Open-Meteo best-match, not a verified local rain gauge or radar. Current precipitation is the previous API interval; hourly values are preceding-hour sums. Summary groups consecutive forecast hours with at least 0.1 mm. The first future hourly period can partially overlap the present. Probability is separate from predicted amount. Chart bars use a relative scale and show exact mm values. No background alerts. Data attribution is in footer.

GPS place names use BigDataCloud free client-side reverse geocoding. When GPS is requested, current coordinates are sent directly from the browser to BigDataCloud; if lookup fails, coordinates are displayed instead. No API key required.
