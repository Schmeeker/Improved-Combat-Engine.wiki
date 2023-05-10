Welcome to the Improved Combat Engine (or ICE for short) wiki!

# ❄️
So, yeah. Documentation. Let's do it.
## Backstory
This project's predecessor, the Advanced Combat Engine, (ACE for short) was made as a school final project in a computer science class.
As such, the goals of the Improved Combat Engine are to expand and, well, _improve_ upon the foundational concepts in ACE.
## New features (Compared to ACE)
- Streamlined character files
- Improved formatting
- Generally, better code :trollface: 
- **And, most importantly, *Lua scripting!***
That last point is a big deal and the primary focus of this project.
## Lua scripting
The Improved Combat Engine uses [LuaJava](https://github.com/gudzpoz/luajava), a modern fork of the library of the same [name](https://github.com/jasonsantos/luajava). The purpose in using this library is to allow for custom scripting and seamless modification of various features of the Improved Combat Engine.
As such, the Java half of the Engine serves more as an engine, like Source or Chess (as a concept).
For example, let's say I wanted to make a revolver weapon.
In a file, located in `scripts` directory, I would make a file called `Revolver.lua`.
In the `Revolver.lua` file, I would write the following:
```
var ammo = 6;
var maxAmmo = 6;

event attack()
	if ammo>0 then
		UI:message('Bang!')
		ammo = ammo - 1
		UI:number('Ammo: %d', ammo)
	else
		UI:message('Clik!')
		UI:speak(user, 'Huh? It must be empty!')
	end
!Event
```
This code can be broken into two sections: Vars and Events.

Those of you familiar with Lua may be clawing your eyes out trying to understand the syntax. Rest assured, it's a strange Lua/Java hybrid.

The syntax is... Still in development.

But, the syntax for now is simple...ish
### Vars
Define vars with this syntax:
```
var <varName> = <value>;
```
Vars can hold any simple Lua value, like numbers and strings.

So, in the `Revolver.lua` example above, we define two vars, `ammo` and `maxAmmo`, which we'll use later.
### Events
Events are specific 'hooks' that are called by the engine. Custom code can be written and will be run automatically at certain times.

In our `Revolver.lua` example, the only event we define is the `attack()` event.
The code in the `attack()` event is simple Lua scripting:
```
if ammo>0 then
	UI:message('Bang!')
	ammo = ammo - 1
	UI:number('Ammo: %d', ammo)
else
	UI:message('Clik!')
	UI:speak(user, 'Huh? It must be empty!')
end
```
The body of the `attack()` event consists of a single if statement, checking if the `ammo` var we declared earlier is more than zero, or in other words, "does the revolver have ammo left?". If the revolver does have more than 0 ammo (1 or more), the script calls the `message()` method of the UI class. The UI class, as of this writing, contains various display methods for formatting information and displaying it to the console. **Note that the UI class and associated methods are _Java_ methods and classes and as such the translation of said methods from Lua -> Java & Java -> Lua can be _buggy_ and perform unexpectedly!**

In the `Revolver.lua` example, we call the public static `message()`, `number()`, and `speak()` methods of the UI class. These methods are (hopefully) self-explanatory in their use. 

First, we call `UI:message('Bang!')`, which simply outputs the string `Bang!` to sysout. Next, we subtract one from our variable `ammo` and finally output the remaining ammo with the `number()` method.

If the revolver is empty, or ammo is NOT greater than 0, then we output a `Clik!` sound, (that of a revolver hammer striking a spent bullet casing) and call the `speak()` method, which simply outputs the passed text formatted as dialogue from the passed Character.

If we save and link this file and call the `attack()` event seven times, the following output occurs: (dashes added for clarity)
```
Bang!
Ammo: 5
-------
Bang!
Ammo: 4
-------
Bang!
Ammo: 3
-------
Bang!
Ammo: 2
-------
Bang!
Ammo: 1
-------
Bang!
Ammo: 0
-------
Clik!
[Placeholder] "Huh? It must be empty!"
-------
```

Now you may be scratching your head and scrolling back up, wondering: "Wait, what's this `user` variable here? When did we declare that?"

You are right in questioning, because the answer is **we _didn't_**.

As of the time of this writing, the `event()` method of the Item class requires two extra parameters, `Character user` and `Character target`. `target` may not always refer to a Character targeted by something, for example, in the `defend()` event, the `target` refers to the **attacker**, not the **defender**. `user` should always refer to the user of the Item. (Often passed as `this`.)

In order to prevent inappropriate usage of `event()` with Items (in-engine), the inherited methods `event(String key)` and `eventObj(String key)` have been marked as `@Deprecated`. Additionally, there will be an error message with a generic Exception.

## Improved Character Files
Changed from ACE, Character files are stored as .chr files. (TODO: make Items .itm files)

The formatting is *much* simpler, as shown below:

```
{
  "source": "player1.chr",
  "name": "Billy",
  "HP": 15,
  "maxHP": 15,
  "strength": 2,
  "agility": 2,
  "fortitude": 1,
  "wit": 2,
  "luck": 0,
  "primary": {
    "source": "testWeapon1.wpn",
    "contents": null,
    "valid": false,
    "events": null,
    "vars": null,
    "actions": null
  },
  "secondary": null,
  "armour": {
    "source": null,
    "contents": null,
    "valid": false,
    "events": null,
    "vars": null,
    "actions": null
  },
  "traits": null,
  "tags": {}
  "actions": null,
}
```

