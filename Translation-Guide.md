# Translation Guide/Documentation

## General workflow:
1. Make changes to a .po file.
1. Compile a .mo file.
1. Move .mo to files/lang.
1. Startup game.

***

# Group the documentation in categories:

## Terminology/General information:

* .po/.mo/.pot
* MO file goes in files/lang folder of installation.
* PO file is found in files/lang of github source.
* A String/Key
* Currently non-English accents and characters will be replaced with white space (?)
* Current language select implementation
* Switching language using fheroes.cfg in /appdata/fheroes2

## Translation Program and Environment Setup:

Windows/Linux/Mac:
* Poedit - https://poedit.net/download

Windows:
* Cygwin64 (still needed?) – with packages: gettext -dlevel, sed, iconv, make.


Linux:

Mac:

## Translation tips:

* Staying within a certain amount of characters for UI
* E.g. Speed: Very Fast 
* Placeholder references like %{race}
* #Fuzzy comments
* Context using pipes – e.g. speed|Very Fast
* \n – newline character
* Should usually match English string.
* Usage of Poedit:
* Compile mo with poedit
* Warnings and what to ignore (e.g. strings starting with %)
* Look at other language files
* Look at other New World Computing Heroes series games.
* Ask for help in translation channel in fheroes2 Discord server

## Current limitations:

* •	Upper case for creatures E.g. The Dwarves do 15 points of damage.
* •	Noun genders - 

## Contributors for the various languages:



French:


Norwegian:

Zense - https://github.com/zenseii

Polish:


Russian:




