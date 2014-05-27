





# try parse a char




__In order to__ try to get a figure instance

__As a__ library user

__I want__ to be able to try to parse a char

## parse a defined figure

* __Given__ a character I

* __When__ the char is parsed

* __Then__ the result is True

	* __And__ the figure is I

## parse an undefined figure

* __Given__ a character W

* __When__ the char is parsed

* __Then__ the result is False

	* __And__ the figure is {NULL}

## figures are unique

* __Given__ a character X

* __When__ the char is parsed

	* __And__ the char X is parsed again

* __Then__ is the same figure




# try parse a string




__In order to__ try to get a figure instance

__As a__ library user

__I want__ to be able to try to parse a string

## parse a defined figure

* __Given__ a string I

* __When__ the string is parsed

* __Then__ the result is True

	* __And__ the figure is I

## parse an undefined figure

* __Given__ a string W

* __When__ the string is parsed

* __Then__ the result is False

	* __And__ the figure is {NULL}

## figures are unique

* __Given__ a string X

* __When__ the string is parsed

	* __And__ the string X is parsed again

* __Then__ is the same figure






