# climateYear (development version)

* new parameter `keepAvailableYears` (default `FALSE`). With `samplingRange` set (whole years, no `NA`), every simulation year that has climate data of its own uses it, and only the years without (e.g. after a projection ends) are drawn from `samplingRange`, with or without `yearSeed`. A year has data of its own when the source that would serve it has that layer in every variable: the historical rasters if their first variable has the year, otherwise the projected ones; the placeholder projected rasters made when none are supplied do not count. With `yearSeed`, each year outside `samplingRange` gets its draw whether or not it is kept, so a drawn year does not depend on which other years have data. For example, `samplingRange = 2071:2100, keepAvailableYears = TRUE` runs each projected year to 2100 and draws later years from the projection's last 30 years. `FALSE` keeps the previous behaviour: only years inside `samplingRange` use their own climate.
* (experiment branch only, never merged) `climateData` stays on its FireSense branch (`modsForFireSense`, >= 2.2.3.9010), as before 0.1.0.9003, so this module can run beside canClimateData, which needs that branch.
* new parameter `yearSeed` (default `NA`). When set, every simulation year's climate year is drawn once, at the first `getClimate` event, from this seed and independently of the run's other random numbers, so runs with the same `yearSeed` and `samplingRange` (e.g. all study areas of one replicate) use the same climate year in each simulation year. It needs `samplingRange`, and the run stops, naming them, if a `samplingRange` year is not in its climate data. `NA` keeps the previous behaviour (a draw from the session's random numbers each year).
* `getClimate` no longer stops when `projectedClimateRasters` is an empty list, as in an NRV run that asks for no projected years (`availableClimateYears()`).
- The placeholder `projectedClimateRasters` made when none are supplied failed for any run longer than one year (`terra::rast(nlyrs = <vector>)`); it now has one layer per simulation year. The calendar-year check calls `climateData::checkCalendarYears()`, so `climateData` is in `reqdPkgs` (needs >= 2.2.3.9009).
- `init` now stops, when climate rasters are supplied and `samplingRange` is not set, if the run's start is not a calendar year from 1901 to 2100 (for example the model years 0-10 that `setupProject()` gives without `times`). Before, a random climate year was drawn each year without notice. The message says to set `times`, e.g. `times = list(start = 2020, end = 2120)`, or `samplingRange` to sample on purpose.
- `reproducible` is now in `reqdPkgs` (`Filenames()`, `asPath()` are used unqualified).

# climateYear 0.1.0

climateYear now produces each year's climate layers as their own object, instead of changing the historical or projected climate layers it was given. When sampling, it now draws from the historical and projected years together. A simulation year outside the sampling range no longer stops the run.

Checks for missing values no longer fail when they look at more than one value. The module lists every package it needs, and it now has automatic tests.

* `reqdPkgs` now lists `data.table` and `terra`, which the module's code uses.
- each simulation year's climate now has its own small `.vrt` (about 1 KB) that points at the band of the source stack, instead of a full `.tif` copy (about 72 MB). The files are written to `file.path(outputPath(sim), "climate")` as `climate_simYear<sim year>_climYear<climate year>.vrt` (one per simulation year, even if a climate year is reused) instead of next to the source stacks. `currentClimateRasters` is read from it, with the same values, names, extent and crs. Sources that are not single files on disk are still copied to a `.tif`. The module now lists `sf` and `terra` in `reqdPkgs`.
- new output `climateYearsUsed`, a table with one row per simulation year and climate variable giving the climate year used, whether it was historical or projected, the source file and its md5 (computed once per file per run), the layer read, and the per-year file (`yearFile`), also written to `climateYearsUsed.csv` in `outputPath(sim)` (rewritten every year, so a killed run keeps its finished years), so the climate used in each simulation year can be traced and a changed or moved source stack detected.
- `sampleYear()` no longer returns a year before the data when `samplingRange` has a single value: `sample(2003, 1)` draws from `1:2003`; it now indexes the range with `sample.int()`.

# climateYear 0.0.1 (07 January 2026)

- initial module version
