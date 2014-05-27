





# try convert a number




__In order to__ try to get a figure instance

__As a__ library user

__I want__ to be able to try to convert a number

## convert a defined figure

* __Given__ a number 10

* __When__ the number is converted

* __Then__ the result is True

	* __And__ the figure is X

## convert an undefined figure

* __Given__ a number 11

* __When__ the number is converted

* __Then__ the result is False

	* __And__ the figure is {NULL}

## figures are unique

* __Given__ a number 10

* __When__ the number is converted

	* __And__ the number 10 is converted again

* __Then__ is the same figure






