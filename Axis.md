xAxis/yAxis are the class that handles any customisation for the X/Y axis for all the graphs. Just call `___.xAxis` or `___.yAxis` to access the xAxis/yAxis. It works for Line, Bar and Combined. 

# xAxis

## Line Chart/Vertical Bar Chart/Combined Chart Options
`Line/Bar/CombineChartView.topXAxisVisiblity`(Bool) - X axis top labels visibility (Default = true)

`Line/Bar/CombineChartView.bottomXAxisVisiblity`(Bool) - X axis bottom labels visibility (Default = true)

`Line/Bar/CombineChartView.setGridlineCount`(Double) - number of X gridlines (Default = 6.0)

`Bar/CombineChartView.setXAxisLabel`([String]) - Accepts an array of string which will be used for the X axis label. Does not apply to horizontal bar graph (Default = [])

## Horizontal Bar Chart Options
`BarChartView.setXAxisMaximumValue`(Double) - (Only works on horizontal bar graph) If you want to just set a custom maximum value then use this variable along with the gridline count to set the preferred number of gridline. (Default = 0.0)

`BarChartView.setXAxisMinimumValue`(Double) - (Only works on horizontal bar graph) Set this along with maximum to provide a custom X axis label (Default = 0.0)

# yAxis

## Line Chart/Vertical Bar Chart/Combined Chart Options

`BarChartView.leftYAxisVisibility`(Bool) - Make the left Y axis visible (Default = true)

`BarChartView.rightYAxisVisibility`(Bool) - Make the right Y axis visible (Default = true)

`BarChartView.setYAxisMaximumValue`(Double) - If you want to just set a custom maximum value then use this variable along with the gridline count to set the preferred number of gridline. (Default = 0.0)

`BarChartView.setYAxisMinimumValue`(Double) - Set this along with maximum to provide a custom Y axis label (Default = 0.0)

`BarChartView.enableYAxisInverse`(Double) - Make the Y axis inverted (Default = false)

`BarChartView.setGridlineCount`(Double) - number of Y gridlines (Default = 6.0)

## Horizontal Bar Chart Options

`BarChartView.setYAxisLabel`([String]) - Accepts an array of string which will be used for the y axis label. Only works on horizontal bar graph (Default = [])