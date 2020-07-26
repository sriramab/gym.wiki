


***

### I. Installing the R plugin



#### Install R on your computer (windows/mac)
* Install R.
* Follow any online tutorial to setup R_HOME variable on your computer to your installed version of R.
* Install the package 'rJava' in R.
* In gama, Help>Install New Plugin> Work with `http://updates.gama-platform.org/experimental` and select RJava 
and follow the instructions.
* In gama, Preferences > Data and Operators > Path to JRI > and set it to your R installation 

  * in macOS

    * `/Library/Frameworks/R.framework/Versions/3.5/Resources/library/rJava/jri/libjri.jnilib` 

  * and in windows
    * `R installation folder/library/rJava/jri/libjri.jnlib`
and click save.

***

### II. Using the R plugin in your GAMA model


#### Connecting to R

To call R in GAMA, you should use the Skill `skills:[RSkill]`. This is can be used in global or with species, wherever skills are applicable. 

#### Starting R

To call R or to start the R console, you should use a GAMA action statement like: `do startR;`. You will notice R starting in GAMA console. 


#### Send a command to R

To send a command to R and see its output, you should use the `R_eval` operator in GAMA. `R_eval` accepts a string that is sent to R exactly **as is**. E.g, `R_eval("x<-1")`. This will set `x` to 1 in the active R namespace. To see the result in GAMA console, use the write statement like so: 

```java
write R_eval("x<-1");
write R_eval("rnorm(50,0,5)");
```

#### Assign R return value to a GAMA variable

If you just extend the logic of `write`, you can easily figure out that you can assign the `R_eval` to a GAMA variable. E.g,

```r
a <- R_eval(" rnorm(50,0,5) ");
```

#### Reading a R script

You must first use the GAMA file object to read in the R script. Then you can use a GAMA loop to read each line from the R script using the `fileObject.contents` syntax. And as you know R_eval can be used to read a R statement, each line of this file can be passed through `R_eval`. 

```r
file Rcode <- text_file("../includes/rScript.txt");

loop s over:Rcode.contents
```


#### Writing a R Dataframe from GAMA

Since introduction of GAMA 1.8, it is lot easier to write a R data frame from GAMA using the `to_R_dataframe`. This will send the full attribute table of a species to R data frame.

```
do R_eval("df<-" + to_R_dataframe(species1));
```


## UPDATE 19 AUGUST 2020

1. Go to ~/Library/LaunchAgents/ (for the current user, note that this folder is a
hidden folder) or in /Library/LaunchAgents/ (for all users) 
2. Create a file named  environment.plist and containing the line to launch:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "
http://www.apple.com/DTDs/PropertyList-1.0.dtd">

<plist version="1.0">

<dict>

  <key>Label</key>

  <string>my.startup</string>

  <key>ProgramArguments</key>

  <array>

    <string>sh</string>

    <string>-c</string>

    <string>

    launchctl setenv R_HOME /Library/Frameworks/R.framework/Resources/

    </string>

  </array>

  <key>RunAtLoad</key>

  <true/>

</dict>

</plist>
```


3. To activate the environment.plist (assuming you named it environment.plist), run
```bash
launchctl load ~/Library/LaunchAgents/environment.plist
launchctl start ~/Library/LaunchAgents/environment.plist
```

If it is already loaded and you have modified the plist file, see your updates by running:

```bash
launchctl stop ~/Library/LaunchAgents/environment.plist
launchctl unload ~/Library/LaunchAgents/environment.plist
launchctl load ~/Library/LaunchAgents/environment.plist
launchctl start ~/Library/LaunchAgents/environment.plist

```

extra information on [environment.plist](https://support.shotgunsoftware.com/hc/en-us/articles/219042108-Setting-global-environment-variables-on-OS-X)