
# Contents

- [Roadmap](#roadmap)
  - [V1a - Released](#v1a---released)
  - [V2a](#v2a)
  - [V3a](#v3a)
- [Features](#features)
  - [Basic Features](#basic-features)
    - [Comments](#comments)
    - [Groups](#groups)
    - [Groups Entries](#groups-entries)
    - [Group Calls](#group-calls)
    - [Expressions](#expressions)
    - [Functions Feature](#functions-feature)
  - [Advanced Features](#advanced-features)
    - [Variables](#variables)
    - [Advanced Group Features](#advanced-group-features)
    - [Parameters](#parameters)
    - [Directives](#directives)
    - [Miscellaneous](#miscellaneous)
  - [Functions](#functions)
    - [Conditionals](#conditionals)
    - [Datasets](#datasets)
    - [Formatting & Layout](#formatting--layout)
    - [Groups & Tables](#groups--tables)
    - [Interface](#interface)
    - [Logical](#logical)
    - [Mathematical](#mathematical)
    - [Miscellaneous](#miscellaneous)

>Please note that all of these features and syntax are very likely and subject to change as the alpha progresses to a more stable program.

# Roadmap

## V1a - Released

Proof of concept realease to outline some of the simplest features of alchemy.

 - [x] [Comments](#Comments)
	 - [x] Line Comments
	 - [x] Block Comments
 - [x] [Basic Group Calls](#Group-Calls)
 - [x] [Group Headings](#Groups)
	 - [x] Sequential Group
	 - [x] Probability Group
 - [x] [Lines Roll](#Group-Entries)
	 - [x] Equal Share
	 - [x] Single Share
	 - [x] Range Share
 - [x] [Multiline](#Group-Entries)
 - [x] [Maths Expressions with order of precedence](#Expressions)
	 - [x] Addition
	 - [x] Subtraction
	 - [x] Multiplication
	 - [x] Division
 - [x] [Sample Functions](#Functions-Feature)
	 - [x] Syntax:<x~param>
	 - [x] Cap
	 - [x] Dice

## V2a

***TBA***
 - [ ] Convert to JS
 - [ ] Reroll button
 - [ ] Variables
	 - [ ] Variable Definition
	 - [ ] Variable Assignment
 - [ ] Group Call Repeats
 - [ ] No Repeat Groups
 - [ ] Group Defaults
 - [ ] Reroll group call
 - [ ] Other Table Groups
 - [ ] Lines Roll
 - [ ] Functions
	 - *TBA*

## V3a

***TBA***
 - [ ] Lines Roll Conditionals
 - [ ] Lines Output Conditionals
 - [ ] Security Updates
 - [ ] Functions
	 - *TBA*

# Features

## Basic Features

 - [Comments](#Comments)
 - [Groups](#Groups)
 - [Group Entries](#Group-Entries)
 - [Group Calls](#Group-Calls)
 - [Expressions](#Expressions)
 - [Functions](#Functions-Feature)

### Comments

```diff
+ Added in V1a
```

Comments are bits of information added to elaborate on certain aspects of a script like what it may be doin in that particular section or extra information about this particular script like the Author name or even which other scripts it may link to.

Comments can come in two different types:
```php
# A line comment where the whole line will not be evaluated by the application

/*
	A block comment will not be evaluated with everything typed between the block symbols
	and can run over multiple lines
*/
```

### Groups

```diff
+ Added in V1a
```

Groups are a collection of entries where a random number is generated and a corresponding entry  in the group is picked and added to the output.

A program will always try to begin with the ***Start*** group and calculate the output from there as a starting point using group calls and other expressions /  functions to continue the output.

A group can come in 3 type - **Sequantial**, **Probability** and **Equal**

An **Sequantial group** is where the entry numbers will always go up by one or more and can be in a range e.g. 5-10 so long as no numbers are skipped in sequence.
An **Probability group** is more based off of chance and you do this by assigning an entry a share e.g. where all entries have a share of one to double that for one entry just give it a share of 2.
An **Equal group** is based on all entries having an equal share

```
:SequantialGroup {}
;ProbabilityGroup {}
|EqualGroup {}
```

Group entries are enclosed inside the curley braces on a new line

### Groups Entries

```diff
+ Added in V1a
```

Group entries are contained inside the curly braces of a group identifier. an entry is specifically denoted as **X:Y** where X is the entry number and Y is the entry content. X can be silent in the case of an Equal group.

The simplest format and entry can take following the X:Y format is

> 1:Hello World!

If this input was to be selected the group would add '*Hello World!*' to the output. There are a number of different ways for these groups to be presented, see below for some quick examples of this within the start group.

```html
:Start {
  1:Sequantial 1
  2-4:Sequantial 2
  -------------
  2:Probability 1
  5:Probability 2
  -------------
  :Equal 1
  :Equal 2
}
```

> This won't work in alchemy because I am mixing different group and entry types.

 - Sequantial 1 - 25%
 - Sequantial 2 - 75%
 - Probability 1 - 40%
 - Probability 2 - 60%
 - Equal 1 - 50%
 - Equal 1 - 50%

### Group Calls

```diff
+ Added in V1a
```

Group calls are a way to go from one group to the next compartmentalising the information you are creating into reasonable *(or not)* sections.

Because each group has a unique name making a call to that groups output is easy calling a group follows the format of [**X**] where X is the group name e.g. [GroupName].

This functionality is planned to be expanded with modifiers to that groups random roll and calling on groups from other scripts.

```html
:Start {
  1:Go to [Group1]
  2:Go to [Group2]
}

:Group1 {
  1:This is Group1
}

:Group2 {
  1:This is Group2
}
```

### Expressions

```diff
+ Added in V1a
```

Expressions are a way to calculate things in an entry and will be further supported as more features become available. The primary purpose of an expression is for basic maths equations. Only expressions of hard coded numbers are supported as of version *V1a*. Supports opporator precedence. No expression nesting, yet.

```js
(1+2-3*4/5^6)
```

Operators

```diff
+ Addition (+)
+ Subtraction (-)
+ Multiplication(*)
+ Division
- Power (^)
```

> Some other operators may present as functions in the future - needs to be finalised

### Functions Feature

```diff
+ Added in V1a
```

Functions are a custom command to perform a specific action based on the parameters passed to the function. A function follows this basic format <**X**~**Y1**,**Y2**,**Y3**,etc...> X is the functions name and Y1, 2 or 3 are the parameters. As it stands only 1 parameter is supported with any function. This is likely to change for more complex functions.

```html
<Dice~1d6> - <Dice~d20>
```


## Advanced Features

TBD

 - [Variables](#Variables)
 - [Advanced Group Features](#AdvancedGroupFeatures)
 - [Parameters](#Parameters)
 - [Directives](#Directives)
 - [[Miscellaneous]](#Miscellaneous)

### Variables
### Advanced Group Features
### Parameters
### Directives
### Miscellaneous


## Functions

TBD

 - [Conditionals](#Conditionals)
 - [Datasets](#Datasets)
 - [Formatting & Layout](#Formatting&Layout)
 - [Groups & Tables](#Groups&Tables)
 - [Interface](#Interface)
 - [Logical](#Logical)
 - [Mathematical](#Mathematical)
 - [Miscellaneous](#Miscellaneous)

### Conditionals
### Datasets
### Formatting & Layout
### Groups & Tables
### Interface
### Logical
### Mathematical
### Miscellaneous