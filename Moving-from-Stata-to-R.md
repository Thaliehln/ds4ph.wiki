## Description

There is no tool that can fit all. Both Stata and R have their pros and cons, but any individual  will benefit from having both tools in their toolbox.
There are also bridges between the two systems that can be used to make the best of both worlds.

## Objectives

After completing this course, students will be able to:

* why use R when already knowing Stata?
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

## Dynamic reports using Stata

Tested using Stata 16

### Using putpdf

Stata 15 and higher includes a `putpdf` command that can automate the production of PDF files using low-level instructions.
The advantage of using putpdf is that it does not require additional installations and is pretty straightforward to use by Stata users.
The disadvantage of this approach (compared to Markstat) is that the code is written in such a way that the structure of the output PDF document is not immediately recognizable.

### Using stmd

Install `stmd`. The stmd command is available from the Statistical Software Components (SSC) archive. 

```
ssc install stmd
```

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

## Dynamic reports within the R environment 

### Using RStata

This is the approach that we found the best to use Stata with R.

### Using Statamarkdown

#### Limitations

Each code chunk is executed as a separate Stata session. This means variables cannot be reused from one chunk to another.
There is normally a way to do so by setting collectcode to TRUE, but it seems there may be performance issues associated to its use and also the collectcode parameter seems to not work in some cases.
https://github.com/Hemken/Statamarkdown/issues/17

## Additional Resources