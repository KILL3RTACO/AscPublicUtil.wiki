# Basic Usage
The `Enum` class (and friends) can be used in either Browser or CommonJS environments.

## Browser
In the Browser environment, you must include the script in your html page:

```html
<script src='/path/to/Enum.js'></script>
```
After the script is run, the global variable Enum (window.Enum) will be set. A new instance can created with the 'new' keyword:

```js
var enum = new Enum();
```

## CommonJS/Node
In a CommonJS environment, such as Node.js, you can require it as a module:

```js
var Enum = require("/path/to/Enum.js");
```

# Adding Values
To add a value, you use the `__addValue()` function:

```js
enum.__addValue(name, value)
```
The function takes two arguments:
* `name` - The name of the element/value/entry. This is the same name that will be used to access the value. By (Java) convention, names are typically uppercase with underscores used as a spacial delimiter (e.g. `AIR_BENDER`)
* `value` - This can be anything, however values in an Enum typically all share the same object type.

## GenericEntry and GenericIdEntry
`GenericEntry` and `GenericIdEntry` are both members of the class `Enum`. They can be used to add simple values to your enum.

### GenericEntry
A `GenericEntry` is used if you want to store a name (because `RED` is not the same as `Red`):

```js
enum.__addValue("PIE", new Enum.GenericEntry("Pie"));
```

Aside from the constructor, `GenericEntry` has one function: `getName()`

```js
console.log(enum.PIE.getName());
// => "Pie"
```

### GenericIdEntry
A `GenericidEntry` is the same as a `GenericEntry`, except that it also holds an id value that you can specify. This is useful if you have certain Enum elements that you want/need to assign a numeric value (such as items in a game).

```js
enum.__addValue("SWORD_OF_JUSTICE", new Enum.GenericIdEntry(9001, "Sword of Justice"));
```

Because `GenericIdEntry` extends `GenericEntry`, it has the `getName()` function. It also has a `getId()` function to retrieve the id you set earlier:

```js
console.log("ID:   " + enum.SWORD_OF_JUSTICE.getId());
console.log("Name: " + enum.SWORD_OF_JUSTICE.getName());
// => ID:   9001
//    Name: Sword of Justice
```

## Why are there two underscores before 'addValue'?
Good question. The underscore prefix is simply a notation I tend to use to denote something as private. However, the meaning of 'private' in this case is kind of weird. Enums are created by the developer, and then those Enums are used by people who use the code. For instance, you may want to create an Enum that contains different terrain types. Anyone who uses the Enum should know not to mess with it (by adding or removing values), yet the developer still needs to add the values in the first place.

## Adding Custom Value Types
There will be times in which you need custom types for an enum. Unfortunately, this requires me to explain OOP in JavaScript, which I'm not really willing to do. I can, however, [point you in the right direction](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript).

But, if you happen to know CoffeeScript, you're in luck, because it's much shorter to write CoffeeScript.

Let's assume we need an Enum of weapons for a game. For simplicity, let's also assume that only 5 weapons exist in the game.

The first thing we need to do is create a class for the weapons:

```coffee
class Weapon extends Enum.GenericIdEntry

  constructor: (id, name, @attack, @durability) ->
    super id, name

  getAttack: -> @attack
  getDurability: -> @durability
```

Now, we create the Enum for the weapons:

```js
var weapons = new Enum();
weapons.__addValue("SWORD_OF_AWESOME", new Weapon(1, "Sword of Awesome", 9001, 100000))
weapons.__addValue("STAFF_OF_MAGICKS", new Weapon(2, "Sword of Magicks", 2000, 10000))
weapons.__addValue("DAGGER", new Weapon(3, "Dagger", 100, 20))
weapons.__addValue("STICK", new Weapon(2, "Stick", 2, 5))
weapons.__addValue("THIS_WEAPON_SUCKS", new Weapon(5, "This weapon sucks", 0, 100))
```