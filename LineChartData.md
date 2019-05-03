The main class for storing array data and customising how each data set renders into the `LineChartView`

## Initialize
`init(dataset: [Double],datasetName: String)` 

## Customisation/Variable Options

### Enable Features

`LineChartData.enableCirclePointVisibility`(Bool) - pass true to enable the circle point to be visible (Default = true)

`LineChartData.enableLineVisibility`(Bool) - pass true to enable the line to be visible (Default = true)

`LineChartData.enableDataPointLabel`(Bool) - pass true to enable the data point label to be visible (Default = false)

### Change Existing Parameters

`LineChartData.setLineGraphColor`(UIColor) - Set the graph color for both the circle and the line (Default = UIColor(red:0.67, green:0.92, blue:1.00, alpha:1.0))

`LineChartData.setCirclePointRadius`(CGFloat) - Set the circle point radius (Default = 5.0)

`LineChartData.setLineWidth`(CGFloat) - Set the line width (Default = 1.0)

`LineChartData.setTextLabelFontSize`(CGFloat) - Set text label font size (Default = 8.0)

`LineChartData.setTextLabelColor`(UIColor) - Set the text label color (Default = UIColor.black)

`LineChartData.setBezierCurveIntensity`(Double) - Set the intensity of the curve for bezier line mode (Default = 0.2)

### Legend

`LineChartData.setLegendShape`(legendShape) - Setting the shape of the legend for `LineChartData`. (rectangle, circle) (Default = Rectangle)

### Graph Fill Options

`LineChartData.enableGraphFill`(Bool) - Enables the graph fill for this data set. Use in conjunction with .fillType (Default = False)

`LineChartData.fillType`(fillType) - The graph fill type. Choose from (normalFill, gradientFill) (Default = normalFill)

`LineChartData.gradientFillColors`([UIColor]) - Pass in an array of colors for the gradient. Only works for gradientFill mode. (Default = [UIColor.blue, UIColor.red])

`LineChartData.setGraphFill`(UIColor) - Graph fill color for normal fill configuration (Default = UIColor.blue)

`LineChartData.setFillAlpha`(CGFloat) - The alpha of the graph fill above. Only works on graph fill normal mode (Default = 0.33)

### Animation Options

`LineChartData.setAnimationDuration`(CFTimeInterval) - When `enableAnimation` on `LineChartView` is activated then this can be used to set the duration of the animation. (Default = 3)