The load measurements script is used to import the variables that were saved from the MATLAB functions into R, and reshape them in the long table format. To do that, the script asks the user for the directory to save the resulting tables and for the MATLAB files to be loaded into R. The structure of the MATLAB files should be as the one described in the [measurementComparison](https://gitlab.mech.kuleuven.be/foot-and-ankle/tekscan-analysis/wikis/measurementsComparison#saving) page.

The script goes through all the individual MATLAB files and extracts all the information. It then saves several .Rdata files with sub-sets of those measurements:

- Peak pressure value
- Force
- Peak pressure location
- Centre of Pressure location

For each of these parameters a table is constructed with the following columns:

> Trial, Percentage, Variable, Value, Case, Specimen

An example of how this table looks like:

|Trial | Percentage | Variable | Value | Case | Specimen |
|------|------------|----------|-------|------|----------|
|Trial 01 | 1 | PeakPressure | 1241834.5 | Tekscan | foot37 |
|Trial 02 | 1 | PeakPressure | 1184047.8 | Tekscan | foot37 |
|Trial 03 | 1 | PeakPressure | 913766.5 | Tekscan | foot37 |
|Trial 04 | 1 | PeakPressure |1200763.6 | Tekscan | foot37 |
|Trial 05 | 1 | PeakPressure | 613468.6 | Tekscan | foot37 |
|Trial 01 | 2 | PeakPressure | 551297.8 | Tekscan | foot37 |
|Trial 02 | 2 | PeakPressure | 535138.9 | Tekscan | foot37 |
|Trial 03 | 2 | PeakPressure | 557705.9 | Tekscan | foot37 |
|Trial 04 | 2 | PeakPressure | 593164.3 | Tekscan | foot37 |
|Trial 15 | 2 | PeakPressure | 545615.0 | Tekscan | foot37 |
|Trial 01 | 1 | PeakPressure | 551297.8 | TAP | foot37 |
|Trial 02 | 1 | PeakPressure | 535138.9 | TAP | foot37 |
|Trial 03 | 1 | PeakPressure | 557705.9 | TAP | foot37 |
|Trial 04 | 1 | PeakPressure | 593164.3 | TAP | foot37 |
|Trial 15 | 1 | PeakPressure | 545615.0 | TAP | foot37 |