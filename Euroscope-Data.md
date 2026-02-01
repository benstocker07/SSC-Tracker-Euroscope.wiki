# Data Sources

## SSC-Tracker

For aircraft callsigns, positions and speed are all captured by SSC-Tracker. These are then fed into Euroscope via FSD from the .json output on 127.0.0.1:55055.

## FSHub.io

Flight plans are pulled from the vTAC RAF's RAF Brize Norton 'airline' to go alongside the SSC position. Naturally, this will only work if the callsign has a submitted flight plan to FSHub.io.

## VATSIM

In some, rarer cases, a user may have submitted a flight plan to VATSIM while also using SSC-Tracker. The VATSIM server will be checked for each callsignbthat does not have a flight plan, in case one is submitted there.