The main class for rendering combine charts.

## Customisation/Variable Options

### Data

`CombineChart.data`(CombineChartDataSet) - accepts an instance of the CombineChartDataSet (Default = [LineChartDataSet[],BarChartDataSet[]])

### Line Type

`CombineChart.lineType`(lineType) - accepts an enum of type `lineType` (normal,bezier) (Default = normal)

### Axis 

`CombineChart.xAxis` - Refer to [xAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

`CombineChart.yAxis` - Refer to [yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) page for customisation 

### Legend

`CombineChart.legendPosition`(legendPosition) - accepts an enum of type `legendPosition` (left, right, bottom, top, custom). When custom is selected you can set a `customXLegend`(x coordinate of the legend) and `customYLegend`(y coordinate of the legend) (Default = bottom)

`CombineChart.legendVisibility`(Bool) - pass true to enable legend visibility (Default = true)

`CombineChart.customXLegend`(Double) - Custom x coordinate for the legend (Default = 0.0)

`CombineChart.customYLegend`(Double)- Custom y coordinate for the legend (Default = 0.0)

### Enable Features

`CombineChart.enableAnimation`(Bool) - pass true to enable animation (Default = false)

`CombineChart.enableHighlight`(Bool) - pass true to enable highlight (Default = false)

`CombineChart.enableAxisCustomisation`(Bool) - pass true to enable customisation of the axis. If it is false then the max value of the data set will be taken and multiplied by 20% (for padding). This needs to be called with xAxis/yAxis minimum/maximum variables. Refer to the [xAxis and yAxis](https://github.com/JuanPaolo24/SimpleCharts/wiki/Axis) pages. (Default = false)

`CombineChart.enableGridlineDash`(Bool) - pass true to enable gridlinedash. Use alongside `setGridlineDashPhase` and `setGridlineDashLengths` (Default = true)

`CombineChart.enableXGridVisibility`(Bool) - pass true to enable horizontal gridlines (Default = true)

`CombineChart.enableYGridVisibility`(Bool) - pass true to enable vertical gridlines (Default = true)

### Change Existing Parameters

`CombineChart.setGridlineDashPhase`(CGFloat) - Line dash phase specifies how far into the dash pattern the line starts. (Default = 0.0)

`CombineChart.setGridlineDashLengths`([CGFloat]) - An array of values that specify the lengths of the dash pattern. (Default = [1.0])

`CombineChart.setAxisBaseWidth`(CGFloat) - Changes the width of the axis base (the container of the chart). Be careful changing this because it might make the graph look off. (Default = 1.0)

`CombineChart.setAxisBaseColor`(UIColor) - Changes the color of the axis base (the container of the chart). (Default = black)

`CombineChart.setGridlineWidth`(CGFloat) - Changes the width of the gridline. (Default = 0.5)

`CombineChart.setGridlineColor`(UIColor) - Changes the color of the gridline. (Default = black)

### OffSet 

`CombineChart.offSetBottom`(Double) - the bottom offset of the whole graph. Adjusting this will shift the bottom portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`CombineChart.offSetTop`(Double) - the top offset of the whole graph. Adjusting this will shift the top portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`CombineChart.offSetLeft`(Double) - the left offset of the whole graph. Adjusting this will shift the left portion of the graph. Edit this along with other offset variables to fully control the position of the graph.

`CombineChart.offSetRight`(Double) - the right offset of the whole graph. Adjusting this will shift the right portion of the graph. Edit this along with other offset variables to fully control the position of the graph.