
- We're trying to create a central place for the JSON format here: https://github.com/plotly/graph_reference, the reference file being `graph_objs_meta.json`. This repo is being used in the new Python-Plotly client wrapper for validation and `help`, and will eventually get moved into the the back-end api (for validation), the online REST docs, and hopefully into the other language wrappers. I just put in a note of how to contribute to that repo!

- You can also "view json" inside the tool. And if you see something that isn't in the graph_reference repo, add it plz! 

- You can also retrieve the JSON of plots programatically with the new python-plotly library (branch 1.0, not on pip yet). There is an example in here: http://nbviewer.ipython.org/github/plotly/python-api/blob/1.0/notebooks/Plotly%20and%20Python.ipynb