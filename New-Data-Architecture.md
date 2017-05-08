# Overview
The original wxFreeChart had a reasonably well structure architecture for storing data to be plotted onto charts. However, it had some limitations on flexibility and increasingly coupled the data storage to the view.
#Proposed New Architecture
The proposal is to keep the same basic architectural concepts but to make some efforts in decoupling the data storage and the view. The immediate advantage is that this allows more flexibility in the way data is visualised.
#Definitions
**Chart** - The complete presentation of all the data, including plot(s), title(s), caption(s) etc.
**Plot** - The visualisation of one or more sets of data.
**Axis** - A scale that allows interpretation of the graphical representation to the source numbers, categories etc.
**Data Set** - A set of data series each of which has the same underlying quantification or classification so can be plotted against common axes.
**Data Series** - A series of data points that together represent a single strand of information.
**Data Point** - A single item of data that represents some kind of condition.
