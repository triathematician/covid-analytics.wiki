# TimeSeries Data Structure

A ``TimeSeries`` is a data structure that stores a set of values by dates, associated with some information about where the data comes from and what it references. It has the following fields:

- source/metric/area information - uniquely specifies a time series
  - data **source**
  - **area**
  - **metric**
  - **qualifier** (e.g. to break metric up into demographic segments)
- value information
  - **default value** (used for missing data)
  - **start date**
  - **list of values** relative to start date
  - **intSeries** - flag indicating whether values should be understood as doubles or integers

