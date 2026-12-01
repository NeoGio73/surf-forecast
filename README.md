# Volusia–Brevard Surf

A personal surf forecast for Sunglow Pier, Ponce Inlet, New Smyrna Inlet, Jetty Park and Cocoa Beach Pier on Florida's east coast. For each spot it gives the surf height and a 0–5 rating for shortboard, longboard and SUP, plus wind, tide, water temperature with a wetsuit suggestion, and the "feels like" air temperature. A session log keeps what you saw next to what the page forecast, so the ratings can be tuned.

Live page: https://neogio73.github.io/surf-forecast/

## How it works

The page runs in your browser and loads fresh data each time it opens:

- Waves: NOAA GFS-Wave (0.16°) through the Open-Meteo Marine API, with Open-Meteo's best-match model as a fallback.
- Air temperature: the NWS Melbourne hourly forecast for each spot (National Weather Service API), with Open-Meteo as a fallback.
- Wind and the "feels like" adjustment: the Open-Meteo forecast API, using the grid cell at the water's edge.
- Tides: NOAA CO-OPS high and low tide predictions (Daytona Beach Shores station 8721120 for the Volusia spots and Trident Pier, Port Canaveral, station 8721604 for the Brevard spots), with the curve filled in between.

Breaking height comes from the Komar–Gaylord (1972) relation after each swell train is reduced for how squarely it reaches the beach and for shelter from jetties and Cape Canaveral. The spot settings and the board ratings are starting guesses, to be tuned from the session log.

This is not a safety forecast. Check the NWS Melbourne surf zone forecast for rip currents.

## Data credits and terms

- Weather and wave data: [Open-Meteo.com](https://open-meteo.com/), licensed CC BY 4.0. Free for non-commercial use only; commercial use needs an Open-Meteo API plan.
- Tide predictions: [NOAA CO-OPS](https://tidesandcurrents.noaa.gov/).
- Air temperature forecasts: [NOAA National Weather Service](https://www.weather.gov/mlb/).

The session log is stored only in the browser you use. Download the CSV from the page now and then.
