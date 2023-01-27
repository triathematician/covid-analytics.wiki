Coda is a library for time series analytics and visualization, with specialized tools for COVID-19 data processing and visualization.

# Modules

Utilities:
- coda-utils - general-purpose utilities

Core API:
- coda-area - library for working with various geographic regions; also provides some key metrics for various regions
- coda-time - defines the core classes and data processing utilities for working with timeseries data

API Implementations:
- coda-area-usa - library with additional content for United States counties, CBSA's, states, and regions
- coda-time-covid - additional access to COVID timeseries data
- coda-time-usa - additional utilities for working with timeseries data and U.S. regions (e.g. rolling up counties to state)

Applications:
- coda-app - sample JavaFx application for viewing COVID data

## Core Module Diagram
The core modules and classes are shown here:

![CODA Module UML](https://user-images.githubusercontent.com/13057929/215181728-9652be05-1a0a-41f6-9752-c32b84ed503d.png)

