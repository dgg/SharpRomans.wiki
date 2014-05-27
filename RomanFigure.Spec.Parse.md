





# parse a char


__In order to__ get a figure instance

__As a__ library user

__I want__ to be able to parse a char

## parse a defined figure

* __Given__ a character I

* __When__ the char is parsed

* __Then__ the figure is I

## parse an undefined figure

* __Given__ a character W

* __When__ the char is parsed

* __Then__ throws argument exception

## figures are unique

* __Given__ a character X

* __When__ the char X is parsed again

* __Then__ is the same figure




# parse a string


__In order to__ get a figure instance

__As a__ library user

__I want__ to be able to parse a string

## parse a defined figure

* __Given__ a string I

* __When__ the string is parsed

* __Then__ the figure is I

## parse an undefined figure

* __Given__ a string W

* __When__ the string is parsed

* __Then__ throws argument exception

## parse a multiple character string

* __Given__ a string XI

* __When__ the string is parsed

* __Then__ throws format exception

## figures are unique

* __Given__ a string X

* __When__ the string X is parsed again

* __Then__ is the same figure






