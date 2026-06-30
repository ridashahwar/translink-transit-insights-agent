# Data Preprocessing Notebook

This folder should contain the Kaggle Notebook (or a `.py`/`.ipynb` export of it) used to:

1. Download the official TransLink GTFS Static Feed
2. Parse `stops.txt`, `routes.txt`, `trips.txt`, `stop_times.txt`, and `calendar.txt`
3. Aggregate per-stop arrival counts by time period and day-type (weekday vs. Saturday)
4. Export the compact `stops_export.json` and `routes_lookup.json` files used by the live web app

## To regenerate the data exports

1. Download the current GTFS feed from `https://gtfs-static.translink.ca/gtfs/google_transit.zip`
2. Run the preprocessing notebook (`translink_gtfs_preprocessing.ipynb`)
3. Copy the resulting `stops_export.json` and `routes_lookup.json` into the `/data` folder at the project root

## Why pre-process instead of parsing live in the browser?

The raw `stop_times.txt` file contains 1.9M+ rows — far too large to download and parse in a browser on every page load. Pre-aggregating this data into a compact per-stop summary (arrival counts by time period, route list) reduces the dataset to roughly 1.4MB, which loads instantly and still allows fully live analysis for any neighbourhood the user enters.

**Add your exported notebook file here before pushing to GitHub.**
