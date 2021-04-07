The peakPressure analysis script is an example of useful insight that can be gained through fast statistical analysis using [R](http://www.r-project.org/). The script is analysing the peak pressure by grouping the results in different anatomical areas and stance phase intervals.

After loading the data, they are split into Phases, corresponding to the stance phase intervals, by creating a new column called 'Phase'. This is done by calling the 'splitToPhases' function defined in the [R/common](R-common) script.

```(r)
ppArea<-splitToPhases(ppArea,phases)
```
The data of the peak pressure in the area are stored in a long format table of the following format:

| Trial | Percentage | Value | Case | Specimen | Rows | Cols | Phase|
|-------|------------|-------|------|----------|------|------|------|
|Trial 01 | 1 | 642835.3 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 02 | 1 | 419810.7 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 03 | 1 | 643742.5 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 04 | 1 | 506723.0 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 05 | 1 | 393198.8 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 06 | 1 | 385618.4 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 07 | 1 | 295782.0 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 08 | 1 | 288854.5 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 09 | 1 | 268019.8 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|
|Trial 10 | 1 | 236704.2 | Tekscan | foot37 | -22 to -7 | -15 to 0 | 1-20|

The maximum and median peak pressure for each specimen, case, trial, area and stance phase interval is calculated using the ddply function of the [plyr](http://cran.r-project.org/web/packages/plyr/index.html) package.

```(r)
mppArea<-ddply(ppArea,.(Specimen,Case,Trial,Rows,Cols,Phase),function(x) data.frame(Value=max(x$Value/1E6)))
mmppArea<-ddply(mppArea,.(Specimen,Case,Rows,Cols,Phase),function(x) data.frame(Value=mean(x$Value)))
```

Furthermore, the significant differences between the two different Cases can be calculated for each area and stance phase interval individually. This is performed with the safewillTest function, that is defined in the [R/common](R-common) script.

```(r)
wp<-ddply(mmppArea,.(Rows,Cols,Phase), function(x) data.frame(estimated.difference=round(safewilTest(x,"Value","Case",Case1,Case2)$estimate,3),p.value=safewilTest(x,"Value","Case",Case1,Case2)$p.value))
```

Eventually the mean peak pressure for each stance phase interval, case and area is exported in a [LaTeX](http://www.latex-project.org/) table and in a figure using the [ggplot2](http://ggplot2.org/) library.

![Area_Time](https://github.com/tassos/tekscan-analysis/raw/library/docs/Area_Time.png)
