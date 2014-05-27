# roman numerals boundaries


__In order to__ verify whether an arabic numeral can be converted into a roman numeral

__As a__ library user

__I want__ to be able to invoke methods taking the arabic number a argument

## check a number in range

* __Given__ an arabic numeral 20

* __When__ the numeral is checked

* __Then__ the result is True

## check a negative number

* __Given__ an arabic numeral -1

* __When__ the numeral is checked

* __Then__ the result is False

## check an overflowing number

* __Given__ an arabic numeral 4001

* __When__ the numeral is checked

* __Then__ the result is False

## assert a number in range

* __Given__ an arabic numeral 20

* __When__ the numeral is asserted

* __Then__ no exception is raised

## assert a negative number

* __Given__ an arabic numeral -1

* __When__ the numeral is asserted

* __Then__ a range exception is thrown

## assert an overflowing number

* __Given__ an arabic numeral 4001

* __When__ the numeral is asserted

* __Then__ a range exception is thrown