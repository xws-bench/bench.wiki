# Squadron Benchmark Dev Corner

X-Wing Squadron Benchmark (XWS-bench) is an un-official online adaptation of [X-Wings Miniature](https://www.fantasyflightgames.com/en/products/x-wing/) game into a web-app.  
The web app itself is available on the page [xws-bench](http://xws-bench.github.io/bench/index.html), as github pages. 

For all matters concerning how to play, how to use it, consider leaving a message in the [blog](http://xws-benchmark.blogspot.fr/). 
This wiki is only concerned by bug reports (see Issues) and development. 

The web-app is implemented in Javascript, using HTML5 and CSS3, [Snap svg library](http://snapsvg.io/) and [jquery](http://jquery.com).

This software is free, free to use it or to send bug reports.

# Organization of the sources
The whole sources can be downloaded locally and the site can be tested through the index.html file. There is no need for a connection. The main files are the following
* `index.html`: the entry point of the web app
* `src` directory: the javascript sources of the web app
* `js` directory: contains external javascript libraries
* `png` directory: all images for units, effects, ... Not all are pngs
* `css` directory: mainly one file, `xwings.css` containing most of the style for the web app
* `ogg` directory: sound effects (different formats: wav, ogg, m4a)
* `data` directory: json files describing units, the text entries in different languages, ...

# Creating a new unit
## Basic unit creation
Assume you want to create a generic pilot of B-Wing. Here are the list of modifications you have to do in order to create it:
1. Create an entry at the end of `pilots.js`. The file consists in a large table of pilots, add one more at the end of the file. 


.. to be continued 