# TimeSeries Data Structure

### Structure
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

### Attributes and Aggregation
When calculating with time series, there are additional semantic details about a dataset that become important. As one simple example, some can be added together, while for others this would be non-sensical. Some of the most important semantics:
- Is the data **additive** across days (i.e. a count) or is it a **measurement**?
  - Additive values are averaged across all days, with missing days counted as 0, while measurements are only averaged across days where the measurement is present. Alternately, measurements might be "cleaned" by filling forward the latest value.
- Does it express a **cumulative** value?
