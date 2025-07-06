# Welcome to Intelligent System Design Language!

Intelligent System Design Language (ISDL) is a custom programming language that enables you to make Virtual Tabletop Systems in hours, not months. It currently generates Foundry systems compatible with Foundry V12.

ISDL provides a fully featured VS Code extension for development, complete with syntax highlighting, validation, and suggestions.

## Features

* Vue Powered Application V2 sheets for immediate and smooth reactive sheets
* An enhanced Active Effects system where you don't need to learn system paths
* Feature rich Datatables for displaying lists of embedded Items and Effects, with search, filter, and controls built-in. They also pop-out for ease of use!
* A slimmed Chatlog experience where previous messages collapse automatically to save space
* A powerful Visibility system for fields, allowing fields to be conditionally made `readonly`, `locked`, `hidden`, etc. Only show a Ki tracker for Monks and more!
* An enhanced Roll system that shows the breakdown of a Roll's parts with labels on where it came from
* "Edit" versus "Play" mode for clarity on what your character's base stats are

## Goals

### 1: Programming made easy, but still light programming

Systems like Simple World Building, Custom System Builder, and Sandbox all offer a no-code click based way to build out small lightweight systems.

ISDL is not nearly as complicated as developing a full Foundry system from scratch, but it is still a programming language. Basic familiarity with scripting languages as Javascript will be useful.

### 2: Do what makes sense

There are a lot of options and customization available, but if you use the default syntax it should provide a reasonable default.

When working with Datatypes like a list of Die size choices, most languages would reject `self.DieSize += 1` - adding `1` to a string doesn't make sense for most languages. For ISDL, we raise the value to the next die size, because that's what makes sense for Tabletop games. Multiply a d4 by 2? Now you have a d8.

### 3: Just enough Typing

Some programming languages have no typing, meaning you can pass a number to something that expects a string and the function will have to deal with it - or error. Even simple typos can error.

Other languages provide fully enforced typing which protects you from these mistakes, but can add a lot of extra work doing type conversions and checks.

ISDL provides just enough typing to protect yourself from things like typos and errors, without requiring a ton of extra work.

## Let's go!

Check out the [Getting Started](https://github.com/cswendrowski/intelligent-system-design-language/wiki/Getting-Started) guide