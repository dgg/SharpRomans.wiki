# roman numerals instances


__In order to__ have easy access to peculiar roman numerals

__As a__ library user

__I want__ to be able to obtain instances from the roman numeral itself

## zero

* __Given__ the Zero roman numeral

* __When__ it is accessed

* __Then__ is a roman numeral with value 0

## min

* __Given__ the Min roman numeral

* __When__ it is accessed

* __Then__ is a roman numeral with value 0

## max

* __Given__ the Max roman numeral

* __When__ it is accessed

* __Then__ is a roman numeral with value 3999




# roman numerals creation


__In order to__ convert an arabic numeral to a roman numeral

__As a__ library user

__I want__ to be able to create an instance of a roman numeral from an arabic number

## negative number

* __Given__ an arabic numeral -20

* __When__ the roman numeral is instantiating

* __Then__ a range exception is thrown

## overflowing number

* __Given__ an arabic numeral 4001

* __When__ the roman numeral is instantiating

* __Then__ a range exception is thrown

## zero

* __Given__ an arabic numeral 0

* __When__ the roman numeral is instantiated

* __Then__ is a roman numeral with value 0

## single-figure

* __Given__ an arabic numeral 50

* __When__ the roman numeral is instantiated

* __Then__ is a roman numeral with value 50

## multiple-figures

* __Given__ an arabic numeral 75

* __When__ the roman numeral is instantiated

* __Then__ is a roman numeral with value 75






