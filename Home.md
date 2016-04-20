# MeterChart

This is a component that enables you to graphically represent your statistical data. MeterChart represent some bars that shows the consumption of bundle.

Say for example you have a case that your application user has a 2 bundles (one for minutes and the other for SMS). The user is allowed to consume this bundle in 28 days. Meter chart will propose to you 2 bars for minutes and SMS with different colors that can be configured in MeterChart Data model. MeterChart will draw bars either in animation or direct drawing according to your need. MeterChart will also display circle info for you to display the remaining amount number of days for bundle consumption. You can show/hide this circle info.

MeterChart is drawn in 3 modes:
1. Normal mode: Normal drawing of bars
2. Min mode: when one of the bars value is less than the minimum drawing value of bar
3. Zero mode: when one of the bars value is zero

## Normal Mode
![Normal Mode](https://github.com/AboElEla48/MeterChart/blob/master/Normal%20mode.PNG)

## Minimum Mode
![Min Mode](https://github.com/AboElEla48/MeterChart/blob/master/Min%20mode.PNG)

## Zero Mode
![Zero mode](https://github.com/AboElEla48/MeterChart/blob/master/Zero_Mode.PNG)

## Show Tips on toolbar
![](https://github.com/AboElEla48/MeterChart/blob/master/tooltip.PNG)