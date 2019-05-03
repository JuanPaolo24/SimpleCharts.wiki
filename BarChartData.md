The main class for storing array data and customising how each data set renders into the `BarChartView`

## Initialize
`init(dataset: [Double],datasetName: String)` 

## Customisation/Variable Options

### Enable Features

`BarChartData.enableDataPointLabel`(Bool) - pass true to enable the data point label to be visible (Default = false)

### Change Existing Parameters

`BarChartData.setBarGraphFillColor`(UIColor) - Set the bar graph fill color (Default = UIColor(red:0.68, green:0.92, blue:1.00, alpha:1.0))

`BarChartData.setBarGraphLineWidth`(CGFloat) - Set the bar graph line width (Default = 1.0)

`BarChartData.setTextLabelFont`(CGFloat) - Set text label font size (Default = 8.0)

`BarChartData.setTextLabelColor`(UIColor) - Set the text label color (Default = UIColor.black)

### Legend

`BarChartData.setLegendShape`(legendShape) - Setting the shape of the legend for `BarChartData`. (rectangle, circle) (Default = Rectangle)

### Animation Options

`BarChartData.setAnimationDuration`(CFTimeInterval) - When `enableAnimation` on `BarChartView` is activated then this can be used to set the duration of the animation. (Default = 3)