# M&More Naples 34120 Market Intelligence

This repository contains the current website prototype and its source/reference data layer.

## Final market-comparable layer
- `data/selected_comps_18_master.csv` — final 18 selected completed sales used for the investor-facing comparable analysis.
- The older 30-property files remain available as source/reference material and should not be treated as the final comparable set.

## Development / geographic layer
- `data/development_7_homesites_master.csv` — seven planned homesites: three model projects (Cypress, Mangrove, Blueberry) plus four Future Investment Opportunities.
- `data/geographic_reference_7.csv` — seven geographic/reference properties, including 159 12th Ave NE.
- `6_development_parcels_coordinates.csv` — original six-parcel source layer.
- `MMore_34120_36_Point_Google_Earth.kml` — original Google Earth source layer.

## Source-of-truth rules
- Preserve the selected 18-sale dataset for final market-comparable analysis.
- Preserve the six original development parcels as the underlying parcel source.
- Treat the seven homesites as the development portfolio layer.
- Treat 159 12th Ave NE as an additional geographic reference property, not as a completed comparable sale.
- Do not invent coordinates or change source numbers without documenting the change.
- Coordinate points are approximate screening coordinates, not survey/legal parcel boundaries.

## Website
- `MMore_34120_Market_Intelligence_V2.html` — current website prototype.
- Preserve the existing design direction while updating the data layer to the final 18-comparable / 7-reference-property structure.

## Design direction
M&More Investments: deep teal/navy, tropical green, warm gold, cream, elegant editorial serif display typography with clean sans-serif body text.
