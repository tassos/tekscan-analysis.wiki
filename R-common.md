The common.r script is used to store functions that are used across different parts of the code. Currently, there are four functions stored

## factorise

This function cleans a data.frame by removing any unused factors from its attributes

## spliToPhases

This function adds a new column in a data.frame called 'Phase' and gives it a value depending on the value of the 'Percentage' factor. The way the phases are split is defined by the input variable 'phases' of the function

## wilTest

This is a generic implementation of the wilcox.test function of R. It takes a data.frame as input (x) and performs a non-parametric Wilcoxon test or the values of a specific column (var). The two groups are defined by the 'grp' variable and the two levels of the group variable by the 'lvl1' and 'lvl2' input variables.

## safewilTest

Due to possible error that the wilcox.test might give as output, the wilTest is wrapped inside a 'failwith' function that suppresses nasty error messages of the wilcox.test function.