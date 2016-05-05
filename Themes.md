**Available in M Chart v.1.2+**

M Chart now has a themes which are default settings that you can specify per chart.

Default themes:
* Highcharts 4.x (Default)
* Color Blind Safe ([Looking for suggestions on improvements](https://github.com/methnen/m-chart/issues))
* Highcharts 3.x
* Highcharts 2.x

An M Chart theme can be added to you current WordPress theme by creating a `m-chart-highcharts-themes` directory inside of your theme directory.w

Then add a theme file to the directory (e.g. `/wp-content/themes/twentyfifteen/m-chart-highcharts-themes/limeaid.php`)

**Example theme code:**
```php
<?php

/**
 * Theme Name: Limeaid
 */

return array(
	'colors' => array(
		'#59a80f',
		'#9ed54c',
		'#c4ed68',
		'#e2ff9e',
		'#f0F2dd',
	),
);
```
[Download Example Theme](https://methnen.com/misc/m-chart/m-chart-limeaid-theme.php)

Themes can contain any Highcharts settings you might want to change the defaults on, though colors are the obvious choice and the themes that ship with M Chart are all color only themes.

See the [Highcharts API](http://api.highcharts.com/highcharts) reference for all the possibilities.