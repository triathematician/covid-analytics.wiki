# TimeSeries Data Structure

### Motivation
When working with COVID (and similar) data, there are hundreds of different metrics where daily measurements or observations are important to track, although almost always a series of operations needs to be applied for any kind of analysis or presentation (e.g. 7-day averages). The [TimeSeries] library in this code base is designed to efficiently store this kind of data, and provide a common baseline for the most common time series aggregations, derivations, and other analytics.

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

In general, time series may also specify values by other kinds of times, but these are not considered here.

### Attributes and Aggregation
When calculating with time series, there are additional semantic details about a dataset that become important. As one simple example, some can be added together, while for others this would be non-sensical. Some of the most important semantics:
- Is the data **additive** across days (i.e. a count) or is it a **measurement**?
  - Additive values are averaged across all days, with missing days counted as 0, while measurements are only averaged across days where the measurement is present. Alternately, measurements might be "cleaned" by filling forward the latest value.
- Does it express a **cumulative** value?

Based on this knowledge, averages and totals can be computed (where applicable) across a variety of time horizons, and derivative calculations can also be made. Typical aggregations are:
- Cumulative
- Daily
- Weekly (total or average)
- Biweekly (total or average)
- Monthly (total or average)
- Yearly (total or average)

Other time series can be calculated from a given time series, and these can be further aggregated as above.