# casting to number


__In order to__ get the value of numerals

__As a__ library user

__I want__ to be able to explicitely cast a roman numeral

## number of a numeral

* __Given__ a roman numeral N

* __When__ is casted to number

* __Then__ the number is 0

## number of a numeral

* __Given__ a roman numeral XI

* __When__ is casted to number

* __Then__ the number is 11

## number of null

* __Given__ a roman numeral {NULL}

* __When__ is casted to number

* __Then__ throws argument exception




# casting to string


__In order to__ get the figures of numerals

__As a__ library user

__I want__ to be able to explicitely cast a roman numeral

## string of a numeral

* __Given__ a roman numeral N

* __When__ is casted to string

* __Then__ the string is N

## string of a numeral

* __Given__ a roman numeral XI

* __When__ is casted to string

* __Then__ the string is XI

## string of null

* __Given__ a roman numeral {NULL}

* __When__ is casted to string

* __Then__ the string is {NULL}