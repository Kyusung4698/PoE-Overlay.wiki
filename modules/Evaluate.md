The evaluate module provides a game look-alike ui for the evaluation of items. Using the data of [official trade site](https://www.pathofexile.com/trade) and [poe ninja](https://poe.ninja/).

<!-- TOC -->
- [Features](#features)
  * [Evaluate](#evaluate)
    + [Properties](#properties)
    + [Sockets](#sockets)
    + [Stats](#stats)
    + [States](#states)
    + [Exchange Rate](#exchange-rate)
    + [Figures](#figures)
    + [Graph](#graph)
    + [List](#list)
    + [Fast-Tagging](#fast-tagging)
  * [Evaluate Translate](#evaluate-translate)
- [Settings](#settings)
<!-- /TOC -->

## Features

### Evaluate

#### Properties

[[/img/evaluate_props.png]]

##### DPS

DPS values are calculated and displayed.

* DPS
* Physical DPS
* Elemental DPS

##### Item Level

[[/img/evaluate_props_lvl.png]]<br>

The item level is filterable by range which can be changed by scrolling while hovering ([Won't work in Win7](https://github.com/Kyusung4698/PoE-Overlay/issues/319#issuecomment-600262827)). This can also be added by default param in the settings.

##### Gem-Level, Quality and Map-Tier 

The Gem-Level and Quality are filterable by range. Map-Tier uses the exact value. Also those can be added by default.

##### Additional

All additional properties are displayed and are filterable with the exact value on click.

#### Sockets

[[/img/evaluate_sockets.png]]<br>

Sockets can be added as filter by clicking on the socket. To select all at once you can hold `Shift` while clicking. The same applies to links. Also both can be added by defaults as well.

#### Stats

[[/img/evaluate_mod_range.gif]]<br>

* In order to modify the range you scroll ([Won't work in Win7](https://github.com/Kyusung4698/PoE-Overlay/issues/319#issuecomment-600262827)) while hovering. 
    * Holding `Alt` will change the step size to 0.1
    * Holding `Shift` will change the step size to 5
* Value can be enable by `Right Click`
* Value can be reseted by `Wheel Click`

##### Pseudo

These are grouped stats from different types. As they do not exist as game data they are manually mapped. Therefore not all are support for now.

#### States

[[/img/evaluate_veiled.gif]]<br>

Veiled, Influences and Corrupted are added by default.

#### Exchange Rate

[[/img/evaluate_exchange_rate.png]]<br>
The exchange rate is displayed by using data of the last 7 days.

[[/img/evaluate_exchange_rate_switch.png]]<br>
The amount can be switched by clicking the arrow icon.

##### Currency

[[/img/evaluate_exchange_rate_exa.png]]<br>
On high-priced items the exalted value is displayed

[[/img/evaluate_exchange_rate_chaos.png]]<br>
...but you can switch the displayed currency by scrolling while hovering the currency icon.

#### Figures

[[/img/evaluate_figures.png]]

* Mean - The average value.
* Median - The centered value of all values.
* Mode - The most common value.

Clicking the currency icon will open the search in an in-game browser. Holding `Ctrl` while clicking opens the default browser instead.

[[/img/evaluate_figures_exa.png]]<br>
Also you can switch the displayed currency by scrolling while hovering the currency icon.

#### Graph

[[/img/evaluate_graph.png]]

* x-axis currency amount
* y-axis item count per currency amount
* hovering the bar will display the total amount

#### List

[[/img/evaluate_list.png]]

#### Fast-Tagging

[[/img/evaluate_tagging.gif]]<br>

Items inside a premium stash tab can be fast tagged by clicking on the desired bar.

### Evaluate Translate

Same features as above but the item is translated.

[[/img/evaluate_translate.png]]<br>

## Settings

// TODO