M Chart is a WordPress plugin for creating interactive charts and graphs. Data is entered through a spreadsheet-like interface directly in the WordPress admin, and charts are embedded in posts and pages using a shortcode or block UI. Charts render as interactive JavaScript by default, with an automatic fallback to a static PNG image in RSS feeds, Atom feeds, and AMP pages.

M Chart supports two charting libraries: [Chart.js](https://www.chartjs.org) (the default, MIT licensed) and [Highcharts](https://www.highcharts.com) (optional, requires a separate plugin). See [Libraries](https://github.com/methnen/m-chart/wiki/Libraries) for guidance on choosing between them.

---

## For Users

Everything you need to create, configure, and embed charts in your WordPress site.

- [Creating a chart](https://github.com/methnen/m-chart/wiki/creating-a-chart) — how to enter data, configure chart options, and preview your chart
- [Types of charts](https://github.com/methnen/m-chart/wiki/Types-of-charts) — an overview of the available chart types
- [Chart shortcode](https://github.com/methnen/m-chart/wiki/chart-shortcode) — embedding charts in posts and pages, and how the image fallback works
- [Settings](https://github.com/methnen/m-chart/wiki/Settings/) — global plugin settings including library selection, image generation, and iFrame embeds
- [Themes](https://github.com/methnen/m-chart/wiki/Themes) — applying and creating custom color themes
- [CSV importing/exporting](https://github.com/methnen/m-chart/wiki/csv-importing-exporting) — importing data from spreadsheet applications and exporting chart data
- [Example charts](https://github.com/methnen/m-chart/wiki/example-charts) — downloadable example charts to get started quickly

---

## For Developers

Resources for extending M Chart, integrating it with custom themes or plugins, and upgrading from earlier versions.

- [Libraries](https://github.com/methnen/m-chart/wiki/Libraries) — comparing Chart.js and Highcharts, licensing considerations
- [Action and filter hooks](https://github.com/methnen/m-chart/wiki/Action-and-filter-hooks) — PHP hooks for customizing chart rendering, templates, and plugin behavior
- [Javascript events](https://github.com/methnen/m-chart/wiki/javascript-events) — front-end `CustomEvent`s fired during chart rendering
- [Admin UI Javascript hooks](https://github.com/methnen/m-chart/wiki/Admin-UI-Javascript-hooks) — `wp.hooks`-based API for extending the React admin interface
- [Migrating to v2](https://github.com/methnen/m-chart/wiki/Migrating-to-v2) — breaking changes from v1.x and how to update existing integrations
