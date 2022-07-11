## Description

## Objectives

After completing this course, students will be able to:

* generate automated reports within the Stata environment
* generate automated reports within the RStudio environment
* mix Stata and R as per need

## Target Audience

Stata users

## Time Estimate (Duration)

To be completed

## Experience Level

* [ ] Beginner
* [x] Intermediate
* [ ] Advanced
* [ ] Any

## Prerequisite Skills

* [x] Stata

## Stata and APIs using curl

## Reports with Stata

Tested using Stata 16

### Using putpdf

Stata 15 has a `putpdf` command that can automate the production of PDF files using low-level instructions.
The advantage of this approach is that it does not require additional installations and is pretty straightforward to use by Stata users.
The disadvantage of this approach (compared to Markstat) is that the code is written in such a way that the structure of the output PDF document is not immediately recognizable.

### Using Markstat

#### To get started
Additional tools need to be installed (`Pandoc`, `R` and `LaTeX`) + Stata module `markstat`.
Note that the installation of LaTeX may be a bit more technical.

[https://data.princeton.edu/stata/markdown/gettingStarted]()

1. Install `markstat` which is a Stata module that supports literate data analysis using Stata and Markdown.
The markstat command is available from the Statistical Software Components (SSC) archive. 
```
ssc install markstat
```
If you have installed an earlier version of markstat, you need to add the keyword `replace`
```
ssc install markstat, replace
```
2. You also need the whereis command, which is also available from the SSC archive, type
```
ssc install whereis
```

## Additional Resources