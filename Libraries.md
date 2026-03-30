Starting with **Version 1.7** M Chart supports two graphing libraries.

### Chart.js

[Chart.js](https://www.chartjs.org) is the default library and is fully GPL compatible and licensed under an [MIT](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md) license which is the same license M Chart is licensed under.

### Highcharts

[Highcharts](https://www.highcharts.com) is an optional library you can activate by installing the [M Chart Highcharts Library](https://github.com/methnen/m-chart-highcharts-library/) plugin.

Highcharts was the original default library and thus anyone with previous charts will need to install it in order for their old charts to continue working.

**Note:** Highcharts is licensed under the CC Attribution-NonCommercial 3.0 Unported (CC BY-NC 3.0) Creative Commons license. Essenetially this means it's free to use for non commercial purposes. Otherwise it requries you to [purchase a license](https://shop.highsoft.com/highcharts) from [Highsoft](https://www.highcharts.com/about).

### Chart.js vs. Highcharts

The Chart.js support in M Chart starting with version 1.8 supports all of the same chart types that are supported in Highcharts.

Further, as of version 1.9 M Chart now supports all of the same features as Highcharts does inside of M Chart with the sole exception being the source/attribution fields.

Big strides have been made to Chart.js since it was released and in more recent versions many of the limitations it had, including performance with large data sets, are now gone.

Going forwards I cannot promise to support all new M Chart features in the Highcharts library though I do plan to do my best to keep the Highcharts library at least functional in new versions of the core plugin.

However, Highcharts remains a more mature charting library and might make sense for some users.

The main issue with Highcharts is the [licensing](https://www.highcharts.com/blog/download/) which depending on your use case can require a fairly expensive yearly license fee.