**Available in M Chart v.2.0+**

There are two front-end Javascript events that occur when a chart is rendering. One occurs immediately before the chart renders and one immediately after. These are native browser `CustomEvent`s dispatched on `.m-chart` elements.

> **Upgrading from v1.x?** Events previously used jQuery's custom events API. See [Migrating to v2](https://github.com/methnen/m-chart/wiki/Migrating-to-v2) for details on updating your code.

## Front-end Events

### `render_start` ###

`render_start` is dispatched immediately before a chart starts rendering.

The event's `detail` object has the chart's WordPress post ID and instance values, which allow you to manipulate the container divs that the chart will render inside of.

Example:

```js
document.querySelectorAll( '.m-chart' ).forEach( function( el ) {
	el.addEventListener( 'render_start', function( event ) {
		document.querySelector( '.m-chart-container-' + event.detail.post_id + '-' + event.detail.instance ).classList.add( 'awesome-chart' );
	});
});
```

### `render_done` ###

`render_done` is dispatched immediately after a chart has finished rendering.

The event's `detail` object has the chart's WordPress post ID and instance values. When using the Highcharts library, `event.detail.chart` contains the Highcharts chart instance.

Example:

```js
document.querySelectorAll( '.m-chart' ).forEach( function( el ) {
	el.addEventListener( 'render_done', function( event ) {
		console.log( 'Chart ' + event.detail.post_id + ' rendered' );
	});
});
```

Highcharts example (accessing the chart instance):

```js
document.querySelectorAll( '.m-chart' ).forEach( function( el ) {
	el.addEventListener( 'render_done', function( event ) {
		if ( event.detail.chart ) {
			event.detail.chart.addSeries({
				data: [194.1, 95.6, 54.4, 29.9, 71.5, 106.4]
			});
		}
	});
});
```

## Admin UI JavaScript Hooks

**Available in M Chart v.2.0+**

The M Chart admin interface uses the WordPress `wp.hooks` API (`@wordpress/hooks`) for JavaScript integration points. These allow library plugins and third-party code to extend the admin UI.

### `m_chart.render_chart` (filter) ###

Filters the chart renderer used in the admin preview. A library plugin can hook into this to render its own chart (e.g. Highcharts) instead of the default Chart.js renderer.

Return a chart instance from your handler to take over rendering, or return `false` to fall through to the default renderer.

- Arguments
	- `instance` — `false` by default; return your chart instance to claim rendering
	- `canvas` — the HTML canvas element
	- `chartArgs` — the full chart configuration object
	- `onComplete` — callback to invoke when rendering is complete
	- `existingInstance` — previous chart instance if re-rendering

### `m_chart.settings_component` (filter) ###

Filters the React component used to render the chart settings panel in the admin. A library plugin can replace the entire settings UI with its own component.

- Arguments
	- `DefaultSettings` — the default React settings component

### `m_chart.multi_sheet_types` (filter) ###

Filters the list of chart types that support multiple data sheets.

- Arguments
	- `types` — default: `['scatter', 'bubble', 'radar', 'radar-area']`

### `m_chart.render_done` (action) ###

Fires in the admin after a chart has finished rendering in the preview panel.

- Arguments
	- `postId` — the WordPress post ID
	- `instance` — the chart instance number
	- `chartInstance` — the chart library instance object

### `m_chart.chart_args_success` (action) ###

Fires in the admin after an AJAX request has successfully returned updated chart args.

- Arguments
	- `data` — the chart args data returned from the server
	- `postId` — the WordPress post ID

See [Highcharts Javascript Events](https://github.com/methnen/m-chart/wiki/Highcharts-Javascript-events) for Highcharts-specific admin JavaScript integration.
