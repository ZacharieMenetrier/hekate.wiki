# Localisation
Doc on github: https://chienbleu.github.io/hekate

# Contribute

The doc is written with LDoc.

## Install

First you need to install luarocks.

> sudo apt install luarocks

Then you can install LDoc.

> luarocks install ldoc

## How to comment

    --- Summary ends with a period.
    -- Some description, can be over several lines.
    -- @param p1 first parameter
    -- @param p2 second parameter
    -- @return a string value
    -- @see second_fun
    function mod1.first_fun(p1,p2)
    end

## How to build

Go to the _**hekate**_ directory and run

> ldoc .

