# The build script

The build script is a tool that optimizes your code for production use on the web.

## Why use it?

Faster page load times and happy end users :)

## What it does

* Combines and minifies javascript (via yui compressor)
* Inlines stylesheets specified using `@import` in your CSS
* Combines and minifies CSS
* Optimizes JPGs and PNGs (with jpegtran & optipng)
* Removes development only code (any remaining console.log files, profiling, test suite)
* Basic to aggressive html minification (via htmlcompressor)
* Autogenerates a cache manifest file (and links from the `html` tag) when you enable a property in the project config file.
* Revises the file names of your assets so that you can use heavy caching (1 year expires).
* Upgrades the .htaccess to use heavier caching
* Updates your HTML to reference these new hyper-optimized CSS + JS files
* Updates your HTML to use the minified jQuery instead of the development version
* Remove unneeded references from HTML (like a root folder favicon)
* Runs your JavaScript through a code quality tool (optional)

<img src="http://html5boilerplate.com/img/chart.png">

##How to Use it
* [[Wiki Quick Start Guide]]
* [[Wiki Configuration]]
* [[Wiki Configuration Cookbook]]
* [[Wiki Support for Modules]]
* [[Wiki JSHint, JSlint and CSSLint]]
* [[Wiki Inlining Imports]]
* [[Wiki Compiling LESS CSS]]
* [[Wiki Platform]]
* [[Wiki Notes]]
* [[Wiki Troubleshooting]]