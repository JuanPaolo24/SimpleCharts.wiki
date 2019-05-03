The main class for rendering line charts.

## Customisation/Variable Options

### Data

`LineChart.data`(LineChartDataSet) - accepts an instance of the LineChartDataSet (Default = [])

### Line Type

`LineChart.lineType`(lineType) - accepts an enum of type `lineType` (normal,bezier) (Default = normal)

### Axis 

`LineChart.xAxis` - Refer to [xAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

`LineChart.yAxis` - Refer to [yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

### Legend

`LineChart.legendPosition`(legendPosition) - accepts an enum of type `legendPosition` (left, right, bottom, top, custom). When custom is selected you can set a `customXLegend`(x coordinate of the legend) and `customYLegend`(y coordinate of the legend) (Default = bottom)

`LineChart.legendVisibility`(Bool) - pass true to enable legend visibility (Default = true)

`LineChart.customXLegend`(Double) - Custom x coordinate for the legend (Default = 0.0)

`LineChart.customYLegend`(Double)- Custom y coordinate for the legend (Default = 0.0)

### Enable Features

`LineChart.enableAnimation`(Bool) - pass true to enable animation (Default = false)

`LineChart.enableHighlight`(Bool) - pass true to enable highlight (Default = false)

`LineChart.enableAxisCustomisation`(Bool) - pass true to enable customisation of the axis. If it is false then the max value of the data set will be taken and multiplied by 20% (for padding). This needs to be called with xAxis/yAxis minimum/maximum variables. Refer to the [xAxis and yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) pages. (Default = false)

`LineChart.enableGridlineDash`(Bool) - pass true to enable gridlinedash. Use alongside `setGridlineDashPhase` and `setGridlineDashLengths` (Default = true)

`LineChart.enableXGridVisibility`(Bool) - pass true to enable horizontal gridlines (Default = true)

`LineChart.enableYGridVisibility`(Bool) - pass true to enable vertical gridlines (Default = true)

### Change Existing Parameters

`LineChart.setGridlineDashPhase`(CGFloat) - Line dash phase specifies how far into the dash pattern the line starts. (Default = 0.0)

`LineChart.setGridlineDashLengths`([CGFloat]) - An array of values that specify the lengths of the dash pattern. (Default = [1.0])

`LineChart.setAxisBaseWidth`(CGFloat) - Changes the width of the axis base (the container of the chart). Be careful changing this because it might make the graph look off. (Default = 1.0)

`LineChart.setAxisBaseColor`(UIColor) - Changes the color of the axis base (the container of the chart). (Default = black)

`LineChart.setGridlineWidth`(CGFloat) - Changes the width of the gridline. (Default = 0.5)

`LineChart.setGridlineColor`(UIColor) - Changes the color of the gridline. (Default = black)

### OffSet 

`LineChart.offSetBottom`(Double) - the bottom offset of the whole graph. Adjusting this will shift the bottom portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`LineChart.offSetTop`(Double) - the top offset of the whole graph. Adjusting this will shift the top portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`LineChart.offSetLeft`(Double) - the left offset of the whole graph. Adjusting this will shift the left portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`LineChart.offSetRight`(Double) - the right offset of the whole graph. Adjusting this will shift the right portion of the graph. Edit this along with other offset variables to fully control the position of the graph.