# Localisation
Doc on github: https://chienbleu.github.io/hekate


# Installation

## Doxygen

> sudo apt-get install doxygen

> sudo apt-get install doxygen-doc

> sudo apt-get install doxygen-gui

## doxygen-lua


# How to comment

The default doxygen mark is '--!'. It can be chnaged by "mark" method.

Key word:

--! @brief  : For methods

--! @param  : For methods parameter

--! @return : For methods return

# How to build

Go to the _**hekate**_ directory and run

> doxygen doc/Doxyfile

# How to automatically build the documentation

In the file **.git/hooks/pre-commit.sample** replace all line after the header comment with:

> doxygen docs/Doxyfile

> git add docs/html/\*

Rename **.git/hooks/pre-commit.sample** to **.git/hooks/pre-commit**
