## Table of contents:
- <a href="https://github.com/Hornster/ItemFig/wiki/Home/_edit#what-is-itemfig">What is Itemfig</a>
- <a href="https://github.com/Hornster/ItemFig/wiki/Home/_edit#current-features">Current Features</a>
- <a href="https://github.com/Hornster/ItemFig/wiki/Home/_edit#current-limitations">Current Limitations</a>
- <a href="https://github.com/Hornster/ItemFig/wiki/Installation">Installation</a>
- <a href="https://github.com/Hornster/ItemFig/wiki/How-To-Use">Usage</a>

## What is ItemFig
A simple library for saving and reading config for items in MC Forge with use of JSON.

## Current features:
- Reading and saving config values from and to a config file in json format.
- Auto-recreating config file from set default values if the config is deleted.
- Auto-recreating values for entire missing items in config file (i.e. when new item is added).
- Auto-recreating values for items' fields values (i.e. when you want to reset damage value of a weapon).
- Changing the location and name of the config file (extension can be only json tho).

## Current limitations
What I am aware of and can think of and can do something about in the future:
- For now everything is put in one config file.
- You cannot change the path to the config file itself. It will just land in the config folder itself.