The main class for rendering bar charts.

## Customisation/Variable Options

### Data

`BarChart.data`(BarChartDataSet) - accepts an instance of the BarChartDataSet (Default = [])

### Bar Type

`BarChart.barOrientation`(barOrientation) - accepts an enum of type `barOrientation` (vertical,horizontal) (Default = vertical)

### Axis 

`BarChart.xAxis` - Refer to [xAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

`BarChart.yAxis` - Refer to [yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

### Legend

`BarChart.legendPosition`(legendPosition) - accepts an enum of type `legendPosition` (left, right, bottom, top, custom). When custom is selected you can set a `customXLegend`(x coordinate of the legend) and `customYLegend`(y coordinate of the legend) (Default = bottom)

`BarChart.legendVisibility`(Bool) - pass true to enable legend visibility (Default = true)

`BarChart.customXLegend`(Double) - Custom x coordinate for the legend (Default = 0.0)

`BarChart.customYLegend`(Double)- Custom y coordinate for the legend (Default = 0.0)

### Enable Features

`BarChart.enableAnimation`(Bool) - pass true to enable animation (Default = false)

`BarChart.enableHighlight`(Bool) - pass true to enable highlight (Default = false)

`BarChart.enableAxisCustomisation`(Bool) - pass true to enable customisation of the axis. If it is false then the max value of the data set will be taken and multiplied by 20% (for padding). This needs to be called with xAxis/yAxis minimum/maximum variables. Refer to the [xAxis and yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) pages. (Default = false)

`BarChart.enableAxisLabelCustomisation`(Bool) - pass true to enable axis label customisation. If it is false then a simple number label will be placed. This needs to be called with `setXAxisLabel`. Refer to the [xAxis and yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) pages. (Default = false)

`BarChart.enableGridlineDash`(Bool) - pass true to enable gridlinedash. Use alongside `setGridlineDashPhase` and `setGridlineDashLengths` (Default = true)

`BarChart.enableXGridVisibility`(Bool) - pass true to enable horizontal gridlines (Default = true)

`BarChart.enableYGridVisibility`(Bool) - pass true to enable vertical gridlines (Default = true)

### Change Existing Parameters

`BarChart.setGridlineDashPhase`(CGFloat) - Line dash phase specifies how far into the dash pattern the line starts. (Default = 0.0)

`BarChart.setGridlineDashLengths`([CGFloat]) - An array of values that specify the lengths of the dash pattern. (Default = [1.0])

`BarChart.setAxisBaseWidth`(CGFloat) - Changes the width of the axis base (the container of the chart). Be careful changing this because it might make the graph look off. (Default = 1.0)

`BarChart.setAxisBaseColor`(UIColor) - Changes the color of the axis base (the container of the chart). (Default = black)

`BarChart.setGridlineWidth`(CGFloat) - Changes the width of the gridline. (Default = 0.5)

`BarChart.setGridlineColor`(UIColor) - Changes the color of the gridline. (Default = black)

### OffSet 

`BarChart.offSetBottom`(Double) - the bottom offset of the whole graph. Adjusting this will shift the bottom portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`BarChart.offSetTop`(Double) - the top offset of the whole graph. Adjusting this will shift the top portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`BarChart.offSetLeft`(Double) - the left offset of the whole graph. Adjusting this will shift the left portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`BarChart.offSetRight`(Double) - the right offset of the whole graph. Adjusting this will shift the right portion of the graph. Edit this along with other offset variables to fully control the position of the graph.