## R Markdown global chunk options

```{r setup, include=FALSE}
# do not echo commands
knitr::opts_chunk$set(echo = TRUE) 
# limit columns to 60 so that there is no overflow
knitr::opts_chunk$set(tidy.opts=list(width.cutoff=60),tidy=TRUE) 
# save all images to a different folder
knitr::opts_chunk$set(fig.path = "images/") 
# don't print messages from packages
knitr::opts_chunk$set( message = FALSE) 
```