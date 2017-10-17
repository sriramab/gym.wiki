#### Getting R/Python/MATLAB plots into GAMA

+ For those who already use GAMA a lot
+ For beginners and intermediate users of GAMA

#### GAMA Advanced Users

I am just calling a R/Python/MATLAB plot (image) into GAMA display. 
```
display Rplot
 {
   image file: "myplot.png" refresh: true;
}
```

#### GAMA + R/Python/MATLAB intermediate users

You need to setup the following (same for R/Python/MATLAB):

1. Setup path to your R executable, and check that this is indeed accessible to shell/ command prompt/ terminal
2. Once you have setup R, learn about the command operator in GAMA
3. Call your R script that saves a plot as an image