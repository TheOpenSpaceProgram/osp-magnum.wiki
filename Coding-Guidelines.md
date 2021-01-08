# Style

The coding style is written on this google doc. This isn't quite done yet, and is kind of an open issue:

https://docs.google.com/document/d/1dJW-E6SN41XQuvidHRhp41O_1mJmP90bar1egZ31c10/edit?usp=sharing

* Put curly braces on new lines
* Always include curly braces for flow control. Do not do `if (condition) foo(); else bar();`

## Name things with noun first
Prefer to name things by what they are first. This should make it easier to read (and also sort) sequences of variables. 

ie: this is kind of hard to read:
* RedCar
* YellowCar
* GreenCar

compared to this:
* CarRed
* CarYellow
* CarGreen

## What to name the function?

The name of the function should hint what it's doing. There's a few very common prefixes that get thrown around often, and it would be great if their meanings are consistent:

* `get_` - Gets a value and returns it with almost no other operations except for checks
* `set_` - Sets a value to an argument with almost no other operations except for checks
* `calc_` - Calculates a value and returns it or sets a member
* `find_` - Performs a search function, such as access a map or search through an array.

## osp-magnum specific Prefixes

* `UComp` Component struct for Satellites in the universe. ie. `UCompType` determines if a satellite is a planet, vehicle, etc...
* `AComp` Component struct for ActiveEnt in the game engine. ie. `ACompCamera` represents a camera used for rendering

# Code

## Data-Oriented Design (DOD)

OSP is built with Data-Oriented Design in mind. This includes the [Entity Component System](Using-the-Entity-Component-System) architectures used. The program is not 'Pure DOD', but it will still really help to get familiar with it. 

In this decade, many game developers using Object Oriented Programming have realized they've made an oops. At least for games, code that behaves like real-world objects is hard to maintain, and leads to bad performance for both the computers and the programmers.

Instead of thinking about black boxed objects passing messages to each other, DOD would be to think about how the program 'transforms' data from one form to another. All programs are data transforming input/output machines at the end. Designing around this idea reduces problems caused entirely by abstractions, as well as optimize memory layout and reads/writes. This leads to simpler and more maintainable code, as well as reduced cache-misses and substantial speed-ups for modern CPUs.

A simple platform game for example, has an internal game state and responds to user input. Ideally, the game state is represented entirely in raw data. Things like the player, enemies, and obstacles must not be thought of as independent objects; they are just raw data with no functions (position, velocity, health, etc...). Each frame, think about how the game will transform together it's current state and user input, into its next state. Ask the program "This is the current state of the world, what will the world look like next?"

Some nice resources on Data Oriented Design: https://github.com/dbartolini/data-oriented-design (I'd recommend watching OOP is dead, and the overwatch one.)


<details>
  <summary>Personal note from Capital-Asterisk. Warning: A rant about OOP. (Click to open)</summary>
  
  _My first real programming language was Java. As a result, OOP was just my go-to solution to structuring every program. Most of the major personal projects I worked on never reached completion, as complexity gets too high and the project has to be redone. The only games I got to releasing usually contain what I previously called lazy methods (aka: functional programming) that I considered wrong and should be shameful of._
  
  _After 10 years of (non-professional) programming, only now (mid 2020) have I realized that there was more than just OOP for large-scale programs: DOD and Functional Programming that didn't involve a mess of hidden states. Where was I? What the f*ck was I up to? How could I have not known about this earlier? I thought I was a good programmer. Neither did I understand the performance impact of cache misses and pointer indirection. This new way of thinking just made everything so much simpler. All those hours and days I spent drawing webs of classes just felt like wasted time._
  
  _I'm honestly pissed at OOP, and how it's so commonly used. How many other people have had their time wasted. What pisses me off even more is that this is taught to beginners as the correct way to create programs. Also, many bugs and bad performance in games or normal software can be blamed on being built on OOP._
  
</details>

## Classes should have a single responsibility

_The Package stores various datatypes. UserInputHandler handles user input. SysFFGravity updates gravity force fields._

If a class has too many responsibilities, then separate them. Make sure they don't depend on each other; no circular dependency.

## Try not to nest too many structures

For example, a vector of structs, and each of those structs contains another vector of structs. This leads to a headache.

## Include only what's needed

## Put Code where it belongs

The directory a source/header file is located in should be a strong hint what the contents do.

Folders in src:
* `osp` is for core functionalities
* `adera` various optional game-specific things
* `planet-a` adds planets
* `test_application` Simple console application for running demos

Common subfolder names:
* `Resource` File loading and data classes
* `Active` Game engine-related ECS stuff for ActiveScene
* `Machines` Machines used for vehicle parts (usually in Active)
* `Satellite` Satellite components for the universe
* `Trajectories` Trajectory system classes for the universe

## Easily configurable from code

Try not to restrict parts of that code, where only loaded files can access and change them. Everything a config file can do is equivalent to a series of public function calls.

## Address loaded resources with DependRes, not strings

There's no point in passing around resource names and file paths internally. Resources are reference counted and are safer to use with DependRes.

## Temporary debug code

Try to keep 'raw OSP' clean from temporary debug code. Try to move test code and magic numbers into the test application. If not possible, then add a comment to indicate that something is temporary.

There is an exception for files that have "Debug" in the name; go ahead and mess up those files.

## Have Fun

This is an open source project. Work on whatever you like to add. If you enjoy what you're working on, then more progress gets done in total. The API will evolve around requirements. Go ahead and write silly comments and use weird names as long as it doesn't confuse anybody.