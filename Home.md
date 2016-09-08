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

This is a short tutorial on how to create new pilots. To make all tests safely, it's better to clone the repository and modify only the local files. The whole site and combat simulation can work locally. 

## Basic pilot creation
Here are the list of modifications you have to do in order to create a new simple unit:

1. Create an entry at the end of `pilots.js`. The file consists in a large table of pilots, add one more at the end of the file. Each object must have these different fields:
   * `name`: no restriction on this string. If the same name is already used for another unit, see 'ambiguous'.
   * `pilotis: a unique id
   * `faction`: either `"REBEL"`,`"SCUM"` or `"EMPIRE"`
   * `skill`: any integer value
   * `points`: idem
   * `unit`: the string corresponding to the ship, as defined in `data/ships.json`
   * `upgrade`: an array, possibly empty, of values among the predefined upgrade types.

   In addition, several fields are optional:
   * `edition`: a string, used with `ambiguous`
   * `ambiguous`: true or undefined. If true, the pilot name is used for several units. The string `name-edition` should be unique. If `edition` is not defined, one of the pilots will only be defined by `name`. This composed name will be used as an id for image file and xws encoding.
   * `done`: true or undefined. Defines if the unit has been fully implemented.
   * unique`: true or undefined. For unique units
   * `shipimg`: a string for an image file, used in the simulation. The file must be in `png/faction/shipimg`

2. Create an entry in `data/xws.json`, with the first string a shorter, simpler version of the pilot's name. Essentially, remove blanks and quotes. The second string is the pilot's name. The string made by first string with `-edition`, removing blanks, all in lower case, will be the xws encoding of the pilot. This must be unique for this pilot.
3. Add an entry in `data/strings.en.json`, if there is any special ruling. Each entry in the `pilot` table, depending on the pilot's name, defines the text of the ruling. For any foreign language, a similar file exists, such as  `data/strings.fr.json` for French. Define there the ruling in French and the translation of the pilot's name.
4. Add an image file in 'png/faction/xwsname-edition.png' or 'png/faction/xwsname.png' if there is no edition. The xws name corresponds to the first entry corresponding to the pilot in `data/xws.json`. The image should be 184x75.
 
You're done, and you can create your own generic pilots! To create a entirely new ship, create a new entry in `data/ships.json` (fairly simple).

## More complex pilots
We see now how to define specific effects and rulings for a pilot. Most of the effects are based on the following building blocks.

### Wrapping methods
All the pilots defined in `src/pilots.js` are inheriting of a `Unit` class, defined in `src/units.js`. This class defines the basic behavior of all pilots, but does not depend at all on any pilot. The special features of a pilot are defined in its initializer, through the `init()` function (no return value), written for each pilot in `src/pilots.js`. 

We will see several ways to write this special behavior. The most important one is to redefine the basic behavior of a unit. This is done through **wrappers**. All pilots are inheriting a `addtarget(t)` method for instance, adding a blue target to the pilot and a red one to the unit `t`. When you call `this.addtarget(t)`, this is the same as `Unit.prototype.addtarget.call(this,t)`, by inheritance (javascript lightweight inheritance). If you want to redefine the method for this pilot, you can do it using one of the two following methods, inside the initializer of the pilot:
* `this.wrap_after("addtarget", this, function(t,r) {..} );`
* `this.wrap_before("addtarget", this, function(t) {..} );`

Let's consider the first one, and assume the function you give as parameter is the function `f`. Then, whenever the method `this.addtarget(t)` is called, now it's `f.call(this,t,Unit.prototype.addtarget.call(this,t))`.

`f` is called after the initial method is called, creating a chain of effects. The last parameter of `f` corresponds to the return value of the wrapped function. `f` should return also some value. If we add again a wrapper on `addfocus`, then whenever `addfocus` is called, the prototype function is called, then `f` and then the new function added. For `addtarget`, no value is returned so this last parameter can be ignored. The second parameter of the wrapping call is the source of the effect, here the pilot himself (`this`). 
As an example, we could write for our pilot:

```javascript
 init: function() {
     this.wrap_after("addtarget",this,function(t) {
        this.addfocustoken();
     });
 } 
```
This pilot will have a focus token each time he targets a unit.
 
Now for the second wrapper, it's simpler, the function `f` is called **before** the initial method is called. There is no parameter transmission, no return value used. 

Plenty of functions in Unit class can be wrapped. Many functions actually do nothing, they are just placeholders, waiting to be wrapped. This is the case for instance for `endactivationphase`. Some methods however, described here, should not be wrapped (like all methods for wrappers or actions)

### Unwrapping
With wrappers, you can also unwrap. This way, you define behaviors or triggering effects only for a limited time. To remove the previous effect, just use `unwrap`:
```javascript
   this.addtarget.unwrap(this);
```
This only works for wrapped methods. The parameter of the unwrapper is an object that must be the source of the wrapper to remove. It's possible to have multiple wrappers on the same method, with different sources. This removes only wrapper of the same source. 

Sometimes you want to redefine a behavior only until another method is called. You could redefine this method (wrapping it) in order to call the `unwrap` method. Actually, this can be done in a simpler way, by calling `unwrapper`:
```javascript
   this.wrap_after("addfocus", this, function(){...}).unwrapper("endround");
```
This means that you redefine `addfocus` for this pilot, and when the method `endround` of this pilot (the same one) will be called, it will unwrap `addfocus`. The unwrapping will occur at the end of `endround`. 

### Add an action

Actions in general require some user interaction, they are therefore asynchronous. 
The main method to launch a new action is:
```javascript
this.doaction(array of actions, string, optional function)
```
* array of action: the array of action that can be executed. The user will choose only one of them. Action arrays can be created by a call to `this.newaction(function, string)`, where the function corresponds to what is done when the action is resolved, and the string is the type of (predefined) action. All predefined strings can be found in the array `AINDEX` of `units.js`. Some predefined arrays of actions can also be obtained through `this.getactionlist()`, `this.getcritactionlist()`, `this.getupgactionlist()` and `this.getactionbaractionlist()` that return respectively all actions for a pilot, only actions given by critical received, only actions provided by upgrades, or in the action bar. 
* a string: this will be printed in the console before the action is chosen. 
* the optional function: must return a boolean. If true, it says that the action can be done. Otherwise, the action is skipped. By default, the method `this.candoaction` is applied.

The method `doaction` returns a promise, that is resolved when the action has terminated. The parameter passed to `done` is null if the action was skipped by the user, a string otherwise (the same as the one used by `newaction`). For instance:
```javascript
  this.doaction([this.newaction(this.addfocustoken,"FOCUS")],"add a focus ?").done(function(type) {
     if (type!=null) log("a focus is added");
  )} 
```
This line launches an action to add a focus: the user will see a focus symbol and a "skip" button, and "add a focus?" will be printed in the console. If he chooses the focus, the type will be equal to "FOCUS", otherwise to null.

`doaction` is asynchronous, it means that it returns before the action has terminated. If multiple actions are launched with `doaction`, they are put automatically in a queue and executed in turn. 
Even if multiple `doaction` are called for the same pilot during a turn, only one action of the same type can be executed. This is restriction is checked automatically, and you can pass the same array of actions each time. 

### Define a complex action 
### Add a dice modifier
### Add an "after attack/defense" effect
..to be continued