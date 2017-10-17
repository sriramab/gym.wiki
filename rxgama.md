## Getting R/Python/MATLAB plots into GAMA


[![Rplots into GAMA display](https://github.com/sriramab/gym/blob/localwiki/Rplots%20in%20GAMA%20gama-platform%20-%20YouTube%202017-10-17%2014-13-41.png)](https://youtu.be/cM0c6mkwTV8 "Rplots into GAMA display")

+ For those who already use GAMA a lot
+ For intermediate users of GAMA

### GAMA + R/Python/MATLAB for Advanced Users

I think a hint is enough. I am just calling a R/Python/MATLAB plot (image) into GAMA display. 
```
display Rplot
 {
   image file: "myplot.png" refresh: true;
}
```

### GAMA + R/Python/MATLAB for intermediate users

You need to setup the following (same for R/Python/MATLAB):

1. Setup path to your R executable, and check that this is indeed accessible to shell/ command prompt/ terminal
2. Once you have setup R, learn about the command operator in GAMA
3. Run your GAMA model and Save your results in GAMA as a CSV
4. Create a R script that analyses this CSV and returns a plot.
5. Call your R script (from GAMA) that returns a plot as an image in (preferably) your workspace. Lets say myplot.png or any other image format, provided you have driver installed
6. Now, in GAML, create a `display` block that reads this image.
```
display Rplot
 {
   image file: "myplot.png" refresh: true;
}
```
7. That is all :)