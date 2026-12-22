# GribStream

[GribStream](https://gribstream.com/) gives you the latest weather forecasts and the earlier runs behind them. Pick a location and a forecast hour, then compare what different models predicted or replay what you could have known at the time.

[API docs](https://gribstream.com/docs) · [Weather models and archive dates](https://gribstream.com/models) · [Interactive dashboards](https://gribstream.com/demo)

[![The ECMWF ensemble on a globe, with forecast spread over time](https://raw.githubusercontent.com/GribStream/.github/main/profile/ensemble.png)](https://gribstream.com/demo/spaghetti-earth) | [![Rainfall forecasts for the same 24 hours, shown side by side](https://raw.githubusercontent.com/GribStream/.github/main/profile/rainfall.png)](https://gribstream.com/demo/rainfall-model-comparison)
:---: | :---:
[Explore the ECMWF ensemble](https://gribstream.com/demo/spaghetti-earth) | [Compare rainfall forecasts](https://gribstream.com/demo/rainfall-model-comparison)

## Try a forecast request

Preview a GFS temperature request for Denver without a token. The last command prints the JSON request without using API credits.

```sh
python -m pip install gribstream
gribstream models --code gfs
gribstream forecast gfs --lat 39.75 --lon -105 --variable temperature --dry-run
```

For live data, follow the [quickstart](https://gribstream.com/quickstart#cli). The [Python client](https://github.com/GribStream/python-client) includes the CLI. The [MCP server](https://github.com/GribStream/gribstream-mcp) lets coding assistants look up variables and build requests.

## How much can a forecast change in six hours?

For the same December evening near Denver, two GFS runs predicted **−3.4°C** and **+5.5°C**. [Run the notebook](https://github.com/GribStream/python-client/blob/main/notebooks/gfs-denver-revisions.ipynb) to reconstruct all 12 forecasts from NOAA’s public GRIB2 files. No API key is needed for that part.
