# Requirement Specification for Project Onslaught


## Contents

* [Customer story](#Customer-story)
* [Stakeholders and profile descriptions](#Stakeholders-and-profile-descriptions)
* [Stakeholder map](#Stakeholder-map)
* [Customer journey](#Customer-journey)
* [General requirements and restrictions](#General-requirements-and-restrictions)
* [Functional requirements](#Functional-requirements)
* [Non-functional requirements](#Non-functional-requirements)
* [Game mockup](#Game-mockup)
* [Features](#Features)
* [Release plan](#Release-plan)
* [Game architechture](#Game-architechture)
* [Testing requirements](#Testing-requirements)
* [Sources](#Documents,-standards-and-sources)

## Introduction

This document was created as a part of JAMK University of Applied Sciences Mobile Project-course (TTOW0630). It is designed to give the reader a detailed description of the project that was the core part of the course. This document is based on a sample document provided by a JAMK lecturer Marko "Narsuman" Rintamäki.  

### Game description

"Project Onslaught" is an hex-based, turn-based strategy game for Android. The main idea of the game is to build units, collect resources and fight enemies to survive for as long as possible. It uses OpenGL and is coded mainly with C++, using some Java.

### Requirement specification client

This document is intended for the course lecturer Pasi Manninen as a part of our mandatory documentation.  

### Requirement specification provider

This document is provided by the Ideal Broccoli-team, consisting of Ville Rantala and Jaakko Tammela.

## Customer story


## Customer journey

![](http://dontgodont.com/dev/images/03.png)

## General requirements and restrictions

General features that must be in the release version of the game.

| Id | Requirement description | Category | In charge |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Game must display 2D graphics | Graphics | VilRan | 
| GENREQ002 | Game must generate a map that contains resources and acts as the playable area | Gameplay | VilRan | 
| GENREQ003 | You have to be able to move the game camera | Controls | VilRan | 
| GENREQ004 | Units have to be able to fight each other | Gameplay | VilRan | 
| GENREQ005 | You have to be able to recruit more units from buildings | Gameplay | Jisti007 | 
| GENREQ006 | You have to be able save and load your game | Other | Jisti007 | 


## General Use Cases

![](http://dontgodont.com/dev/images/01.jpg)

## Functional requirements

Functional requirements describe what the program should do.

| Id | Requirement description | Category | In charge |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Non-functional requirements

Non-functional requirements describe how the system works.

### Performance

| Id | Requirement description | Category | In charge |
|:-:|:-:|:-:|:-:|
| REQ001 | Game has to run on API level 18 | Compatibility |  | 
| REQ002 | Game has to run at the very least 30 fps, target 60 | Performance |  |

### Käytettävyys


| Id | Requirement description | Category | In charge |
|:-:|:-:|:-:|:-:|
| REQ001 | Game has to be playable on different size screes | Compatibility |  |

## Game mockup

![](http://dontgodont.com/dev/images/03.png)


## Features

| Feature | Priority | Other info |
| :-: | :-: | :-: |
| [App draws 2D graphics](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/1) | P1 | |
| [Generate random hex-based maps](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/2) | P1 | |
| [Different map terrains](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/5) | P1 | |
| [Movable camera](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/13) | P1 | |
| [Texture loading](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/34) | P1 | |
| [Asset loading through XML-files](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/35) | P1 | |
| [Units can move around and fight each other](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/10) | P1 | |
| [Buildings can produce units](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/7) | P1 | |
| [Game follows a turn system, player has to finish his turn by pressing end-turn button](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/15) | P1 | |
| [You can save your game and load that game even after app has been closed](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/23) | P2 | |
| [Enemy has a simple AI that sends units to attack you](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/4) | P1 | |
| [Game has a "Survival"-gamemode](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/6) | P1 | |
| [Game has a menu to access different gamemodes](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/37) | P1 | |
| [Game has a UI that gives info about the happenings of the game](https://github.com/Jisti007/Mobile-Project-ideal-broccoli/issues/14) | P1 | |

# Game architechture 

### Deployment diagram

![](http://dontgodont.com/dev/images/03.png)


# Requirements relating to architechture/technologies

### Maintenance

| Id | Requirement description | Category | In charge |
|:-:|:-:|:-:|:-:|
| REQ001 | Fix gamebreaking bugs | Upkeep |  | 

<!-- ### Yleinen tietokantakuvaus (Database ER-diagram)
ER-kaavio
![](http://dontgodont.com/dev/images/04.jpg)
-->

### Documents, standards and sources

*Sources*

| ID | Source | Description | Link | 
|:-:|:-:|:-:|:-:| 
| Id0 | Narsuman | Requirement specification example | https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/esimerkki-vaatimusmaarittely.md |