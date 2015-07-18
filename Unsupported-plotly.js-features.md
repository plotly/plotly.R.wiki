This is a list of features that ggplot2 provides that Plotly doesn't have full (or any) support for.

|ggplot2 feature|plotly workaround|plotly timeline|
|---------------|-----------------|---------------|
| violin plots | box plots | NA |
| horizontal legend ![](http://www.cookbook-r.com/Graphs/Legends_(ggplot2)/bp-top.png) | basic legend | NA | 
| irregularly spaced axes ticks | regular spaced ticks | NA |
| subplot titles | annotations | NA |
| legend titles | annotations | NA |
| unevenly spaced tick marks | NA | NA |
| legend markers by size ![](http://ropensci.github.io/plotly-test-table/data/ggplot2/names.png) | single legend item | NA |
| borders around legend symbols | NA | NA | 
| multiple legends ![](http://ropensci.github.io/plotly-test-table/data/ggplot2/size-global-scaling.png) | NA | NA |
| gaps, or missing y data ![](http://ropensci.github.io/plotly-test-table/data/ggplot2/ticks-limits-gap.png) | don't plot the box ![](http://ropensci.github.io/plotly-test-table/data/5c98619896b226be4252bfa8757f2ddb5676f29f/ticks-limits-gap.png) | NA |
| hexagonal binning | rectangular binning | NA |
| density plots | histograms or line charts with computed values | NA |
| pointrange | error bars | NA |
| custom annotations | NA |