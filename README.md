# How to Create a Spline Chart in Blazor Chart

## Overview

This sample demonstrates how to create a spline chart using Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts). The application renders category-based sales data and visualizes the values using a spline series that connects data points with smooth curved lines.

The sample shows how to bind a collection of strongly typed C# objects to a chart series and map object properties to chart axes. By configuring the series type as [`ChartSeriesType.Spline`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeriesType.html#Syncfusion_Blazor_Charts_ChartSeriesType_Spline), the chart provides a smooth representation of trends between individual data points while preserving the underlying data values.

## Features

- **Spline Chart visualization** - Demonstrates how to create and configure a Spline Chart for displaying smooth and continuous data trends.
- **Smooth curve rendering** - Connects data points using curved lines to provide a visually appealing representation of trends.
- **Trend analysis support** - Helps identify patterns, growth, and fluctuations across sequential data points.
- **Data binding support** - Binds chart series to a data source and dynamically renders spline data points.
- **Customizable Chart appearance** - Supports configuring colors, axes, titles, legends, markers, and other visual elements.
- **Interactive data exploration** - Enhances user engagement with chart features such as tooltips, data labels, and legends.
- **Marker integration** - Highlights individual data points along the spline curve for improved visibility and analysis.
- **Responsive Chart layout** - Adapts seamlessly to different screen sizes and devices for a consistent viewing experience.
- **Syncfusion Chart integration** - Showcases the configuration and usage of the Syncfusion Blazor Chart component for rendering spline charts.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Spline.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Spline.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart Title="Sales History of Product X">

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@SalesReports" XName="X" YName="YValue" Type="ChartSeriesType.Spline"></ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
    }

    public List<ChartData> SalesReports = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 20 },
        new ChartData { X= "GBR", YValue= 27 },
        new ChartData { X= "CHN", YValue= 26 },
        new ChartData { X= "UK", YValue= 40 },
        new ChartData { X= "AUS", YValue= 26 },
        new ChartData { X= "IND", YValue= 10 },
        new ChartData { X= "DEN", YValue= 26 },
        new ChartData { X= "MEX", YValue= 35 },
    };
}

```

​The following image screenshot illustrates this.

**Output:**

![](/Spline.png)

## Conclusion

We hope you enjoyed learning how to create spline chart in Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!