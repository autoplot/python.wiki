The old JPYPE interface isn't working properly now, and its interface was designed originally for IDL and Matlab.  It's time to redesign this interface to be more comfortable and conventional in the Python environment.  This should be designed from the perspective of the scientist working in Python, and how they would expect and benefit from this interface.  Further, Python makes this trivial to install, and it might be a nice mode where Autoplot can be launched from within the Python environment where the scientist is working already.

The interface will provide the primary functions:
* load data into Python for handling
  * this should be with an abstract model which handles times and inter-dependencies.
  * this model should be array-like, so that it can be used in a familiar way
  * this model should work well with existing analysis packages like SpacePy and SunPy.
* export data to Autoplot supported formats
* launch Autoplot, thwarting Mac security
* plot Python data in Autoplot thick client
* Use Autoplot to create static plots for Jupyter environment.



