This page should contain all the essential information that is not present in the official ggplot2 docs, but we use in plotly.

http://directlabels.r-forge.r-project.org/extending-ggplot2.html discusses how to make a new Geom -- not directly related to plotly but may be useful at some point.

https://github.com/tdhock/animint/blob/master/etc/ggplot2.org documents some ggplot2 functions used in animint.

Positions can be obtained via https://github.com/hadley/ggplot2/blob/master/R/position-dodge.r#L34

```r
> geom_bar(position="dodge")$position$objname
[1] "dodge"
> geom_bar(position="stack")$position$objname
[1] "stack"
```

Interestingly, `position_dodge()` does not keep `x` values properly; at stage of conversion when `toBasic` is called, `data$x` and `prestats.data$x` contain NA's, which is what led to PR https://github.com/ropensci/plotly/pull/129

The list structure of the built ggplot can be visualized on https://cpsievert.shinyapps.io/ggtree/