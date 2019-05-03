The main class for rendering line charts.

## Customisation/Variable Options

### Data

`LineChart.data`(LineChartDataSet) - accepts an instance of the LineChartDataSet (Default = [])

### Line Type

`LineChart.lineType`(lineType) - accepts an enum of type `lineType` (normal,bezier) (Default = normal)

### Legend

`LineChart.legendPosition`(legendPosition) - accepts an enum of type `legendPosition` (left, right, bottom, top, custom). When custom is selected you can set a `customXLegend`(x coordinate of the legend) and `customYLegend`(y coordinate of the legend) (Default = bottom)

`LineChart.legendVisibility`(Bool) - pass true to enable legend visibility (Default = true)

`LineChart.customXLegend`(Double) - Custom x coordinate for the legend (Default = 0.0)

`LineChart.customYLegend`(Double)- Custom y coordinate for the legend (Default = 0.0)