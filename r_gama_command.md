# How to use command operator in GAMA 

## use case: R plots 
> **(same applies for python, matlab, julia, any language that support command line)**

## In Summary:
 - Have a `GAML_model` ready that gives out csv output.
- Have a `R_script` that analyses csv from `GAML_model`.
- Call the `R_script` from `GAML_model`.

### Step 0: Preparation in GAMA

Your gama model produces a gama.csv

### Step 1: setup your os environment variable for Rscript

In Windows as follows

* Verify R is installed in the following path: C:\Program Files\R\R-3.3.2\bin\x86
* Open the start menu and type in “View advanced system settings”, click on “Environment variables”
* Under “System variables”, select Path and click on edit.
* Click “New”, and add the folder address for R to there (C:\Program Files\R\R-3.3.2\bin\x86)


### Step 2: Prepare your R script: `my_script.R`
Here I show an example of box plots

```r
# this is your `my_script.R`, as complex as you want

# read your gama.csv generated from GAMA

mtcars <- read_csv("path_to_csv/gama.csv")

boxplot(mpg~cyl,data=mtcars, main="Car Milage Data",
   xlab="Number of Cylinders", ylab="Miles Per Gallon")

# save the plot to png, jpg or pdf
```


### Step 3: Call `my_script.R` from GAMA
```vbnet
write command("Rscript path_to_script/my_script.R &");
```