Plotly graphs are described declaritivly in JSON. For example, a simple bar chart is described as
```
{
  "data": [
    {
      "x": ["Zebras", "Lions"],
      "y": [1, 5],
      "type": "bar"
    }
  ]
}

```

Everything about a Plotly graph is described declaratively: the colors, the axes ticks, the fonts, the data... everything!
If an attribute isn't specified, then Plotly will fill in a default value.
The R library converts native R data structures, lists and vectors, to this JSON format and makes an authenticated 
HTTP API call to plotly's servers where the JSON is saved in a user's account. On page load, the JSON is served and 
fed through plotly's client-side javascript graphing library. Check it out:

```
library(plotly)

data <- list(
  list(
    x = c("Zebras", "Lions"), 
    y = c(1, 5), 
    type = "bar"
  )
)
response <- py$plotly(data, kwargs=list(filename="basic-bar", fileopt="overwrite"))
url <- response$url
```

ggplotly takes this a step further by translating a ggplot2 figure into Plotly's declarative format.
ggplotly crawls the ggplot2 figure and populates a list with Plotly graph attributes.

Learn more about Plotly's declaritive graph structure in our [R graph examples](https://plot.ly/r/)
or in our [complete reference](plot.ly/r/reference/). You can also add `.json` or `.r` to any public plotly 
graph and view the JSON or R code that represents that plot. For example, the JSON for https://plot.ly/~chris/1638 is at
https://plot.ly/~chris/1638.json. Sometimes, it's helpful to make edits to a graph in the [plotly webapp](https://plot.ly/plot)
and then view the JSON that those edits generated.