# Introduction 
This wiki provides more documentation of the python-autoplot interface.  It is described
briefly [here](https://github.com/autoplot/python/), but there are many features found
with this interface (as all of Autoplot is available to Python) and this document will
describe them.

# Loading data into Python using Autoplot

# Plotting from Python to Autoplot
The typical use for the library is to provide Autoplot's data loading to Python, but it can
also be used to provide plotting to Python.

First, you will need a running Autoplot with it's server started.  Start Autoplot using your preferred 
method, then on the menubar, select Options->"Enable Feature"->"Server" and press okay with the port 12345.  This 
tells Autoplot to listen to commands on that port.  Python will write temporary files from your data 
and send plot commands to Autoplot.

```python
from autoplot import autoplot
autoplot.applot([1,2,3,4,5,6,7],[4,5,6,4,5,6,7])  # plots using the default plot.
autoplot.applot(1,[1,2,3,4,5,6,7],[4,5,6,4,5,6,7])  # adds a plot which is identified as plot #1

```

