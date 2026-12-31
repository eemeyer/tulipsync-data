# tulipsync-data

Public data files for apps, served by GitHub Pages at
<https://data.tulipsync.com>. Everything here is public already.

## faa/737.json

The Boeing 737s of the FAA aircraft registry: tail number → model, and the
date of the registry they came from.

It comes from `ReleasableAircraft.zip`, from
<https://registry.faa.gov/database/ReleasableAircraft.zip> (the FAA's site
turns scripts away, so download it in a browser).

## fleet/united.json

United's aircraft: ship number → tail number and type code, and the date
the list was read. It comes from the United Fleet Site's public sheet
(<https://unitedfleetsite.com>).

## runways/airports.json

The runways of 5,000 feet or more at the world's airports: the name and
position of each end, and the date the list was read. It comes from
OurAirports (<https://ourairports.com/data/>), which is in the public domain.
