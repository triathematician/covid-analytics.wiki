# TimeSeries Data Structure

## Motivation
When working with COVID (and similar) data, there are hundreds of different metrics where daily measurements or observations are important to track, although almost always a series of operations needs to be applied for any kind of analysis or presentation (e.g. 7-day averages). The [TimeSeries] library in this code base is designed to efficiently store this kind of data, and provide a common baseline for the most common time series aggregations, derivations, and other analytics.

Reporting a single value in this context (hundreds of metrics, thousands of areas) involves three steps: (i) select the time series (by source, area, metric), (ii) make any intermediate operations on that series, and (iii) sample the value. Prior to time series selection, one might also need operations on a "cohort" of many time series (e.g. median across areas), or a derivation of a new time series from several others (e.g. positive tests divided by total tests).

## Structure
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

### Attributes
When calculating with time series, there are additional semantic details about a dataset that become important. As one simple example, some can be added together, while for others this would be non-sensical. Some of the most important semantics:
- Is the data **additive** across days (i.e. a count) or is it a **measurement**?
  - Additive values are averaged across all days, with missing days counted as 0, while measurements are only averaged across days where the measurement is present. Alternately, measurements might be "cleaned" by filling forward the latest value.
- Does it express a **cumulative** value?

## Analytics

### Aggregations
``TimeSeries`` can be aggregated across a number of dimensions, including time, geography, and other dimensions. For real data, these aggregations may require special handling in cases of missing values.

#### Time
Based on a "core" time series (daily/cumulative values or measurements), averages and totals can be computed across a variety of time horizons, and derivative calculations can also be made. Typical aggregations are:
- Cumulative
- Daily
- Weekly (total or average)
- Biweekly (total or average)
- Monthly (total or average)
- Yearly (total or average)

Some of these aggregations may not always be valid (e.g. totals when the values represent measurements that cannot be summed).

#### Geography
Coda supports rolling up geographic levels using the ``areaId`` field, which is linked to a hierarchical set of areas.

#### Other Dimensions
The other mechanism for aggregation within Coda is the ``qualifier`` field, which can be used to provide other kinds of rollups.