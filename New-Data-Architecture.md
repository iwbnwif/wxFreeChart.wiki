# Overview

The original wxFreeChart had a reasonably well structure architecture for storing data to be plotted onto charts. However, it had some limitations on flexibility and increasingly coupled the data storage to the view.

# Proposed New Architecture

The proposal is to keep the same basic architectural concepts but to make some efforts in decoupling the data storage and the view. The immediate advantage is that this allows more flexibility in the way data is visualised.

For example, the same data series could be plotted either as a line plot, a bar plot or a pie plot. This isn't possible at present because line plots only support X-Y data.

# Definitions

**Chart** - The complete presentation of all the data, including plot(s), title(s), caption(s) etc.

**Plot** - The visualisation of one or more sets of data.

**Axis** - A scale that allows interpretation of the graphical representation to the source numbers, categories etc.

**Data Set** - A set of data series each of which has the same underlying quantification or classification so can be plotted against common axes.

**Data Series** - A series of data points that together represent a single strand of information.

**Data Point** - A single item of data that represents some kind of condition.

This article describes data sets, data series and data points, but relies on an understanding of charts, plots and axes.

# wxAny

wxAny is a container. It is implemented in a more modern, template-based manner and provides transparent support for any user data type.

wxAny is used in 2 ways within this architecture:
1. To abstract the data that is stored in data points.
2. To abstract the type of data point that is stored in data series and data sets.

The first of these means that all data is stored as wxAny. For example, if a chart is intended to plot midday temperature against days of the year, the underlying data might be temperature in degrees centigrade and the date corresponding to the reading. wxAny can inherently store the temperature as a double and the date as a wxDateTime object.

The second point is slightly harder to explain. It is based on the idea that charts represent data by plotting it in different dimensions. In the previous example, the data could be considered as having 2 dimensions: temperature and time. 

Other types of data can be considered as only having a single dimension. For example, the population of a country is a single number. A chart can be used to show the different population of several countries, however _countries_ cannot really be considered a dimension, but instead are given a general term "category". Therefore, the population data series has only one dimension "population", but the individual data points are categorised by country.

Yet other data may be considered as having 3 or more dimensions. We might want to plot the change in temperature against the change in relative humidity against the change in time.

The upshot is that we have identified 3 types of data point:
1. A unary data point (UniDataPoint).
2. A binary data point (BiDataPoint).
3. A n-ary data point (NaryDataPoint).

Mostly, wxFreeChart uses unary and binary data points, but has also made n-ary data points available if needed.

As mentioned above, a data series is a container for data points. By using wxAny, a single DataSeries class can be used to store unary, binary or n-ary data points. 

These could be stored randomly, with a mix of types in a single series, however for plotting it makes sense that all points in a series have the same number of dimensions. Furthermore, because (by our definition) data sets are sets of data that can be plotted against a common set of axis, all series in a data set must contain points with the same number of dimensions.

To allow fully abstracted access to differently dimensioned data points, the following pure virtual methods are defined in the `DataPoint` base class:
`    const wxAny& GetDimensionValue(size_t dimension);`
`    const size_t GetDimensionCount();`

# Dimensioned Data Sets
The abstraction by wxAny allows an otherwise abstract DataSet class to be fully implemented. For example, a 2-dimensional BiDataPoint could be accessed by the following:

`    double temperature = dataset.GetSeries(0).GetPoint(15).GetDimensionValue(0).As<double>();`

However, for readability the following derivative data sets have been implemented:
1. UniDataSet.
2. BiDataSet.
3. NaryDataSet.

This allows run time checking when storing data points in series, series in sets, assigning axis to data sets, assigning data sets to plots etc.

With a dimensioned data set, the above snippet can be re-written much more clearly as:

`    double temperature = dataset.GetYValue(0, 15).As<double>();`

Assuming dataset is of type `BiDataSet` this time.

Therefore, dimensioned data sets are essentially thin convenience wrappers around the underlying, abstractly dimensioned `DataSet` base class.