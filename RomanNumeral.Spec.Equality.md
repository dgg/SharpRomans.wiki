# equality to roman numeral


__In order to__ say that a numeral is equal to another numeral

__As a__ library user

__I want__ to use the equality operator against a roman numeral

## a roman numeral is compared against the same roman numeral

* __Given__ the roman numeral V

* __When__ equal to V

* __Then__ is True

## a roman numeral is compared against not the same roman numeral

* __Given__ the roman numeral V

* __When__ equal to XV

* __Then__ is False

## a roman numeral is compared against null

* __Given__ the roman numeral N

* __When__ equal to {NULL}

* __Then__ is False

## null is compared against a roman numeral

* __Given__ the roman numeral {NULL}

* __When__ equal to N

* __Then__ is False

## null is compared against null

* __Given__ the roman numeral {NULL}

* __When__ equal to {NULL}

* __Then__ is True




# equatable to roman numeral


__In order to__ say that a numeral is equal to another numeral

__As a__ library user

__I want__ to use IEquatable<RomanNumeral> methods against a roman numeral

## a roman numeral is compared against the same roman numeral

* __Given__ the roman numeral V

* __When__ compared to V

* __Then__ is True

## a roman numeral is compared against not the same roman numeral

* __Given__ the roman numeral V

* __When__ compared to XV

* __Then__ is False

## a roman numeral is compared against null

* __Given__ the roman numeral V

* __When__ compared to {NULL}

* __Then__ is False




# non generic equals


__In order to__ say that an object is equal to a roman numeral

__As a__ library user

__I want__ to use .Equals() against an object

## a roman numeral is compared against a boxed short with the same value

* __Given__ the roman numeral V

* __When__ compared to 5

* __Then__ is False

## a roman numeral is compared against a boxed short with a different value

* __Given__ the roman numeral V

* __When__ compared to 10

* __Then__ is False

## a roman numeral is compared against the same objectified numeral

* __Given__ the roman numeral V

* __When__ compared to V

* __Then__ is True

## a roman numeral is compared against another objectified numeral

* __Given__ the roman numeral V

* __When__ compared to X

* __Then__ is False

## a roman numeral is compared against the same objectified figure

* __Given__ the roman numeral V

* __When__ compared to V

* __Then__ is False

## a roman numeral is compared against another objectified figure

* __Given__ the roman numeral V

* __When__ compared to C

* __Then__ is False

## a roman numeral is compared against null

* __Given__ the roman numeral V

* __When__ compared to {NULL}

* __Then__ is False

## a roman numeral is compared against a boxed int with the same value

* __Given__ the roman numeral V

* __When__ compared to 5

* __Then__ is False




# inequality to roman numeral


__In order to__ say that a numeral is not equal to another numeral

__As a__ library user

__I want__ to use the inequality operator against a roman numeral

## a roman numeral is compared against the same roman numeral

* __Given__ the roman numeral V

* __When__ not equal to V

* __Then__ is False

## a roman numeral is compared against not the same roman numeral

* __Given__ the roman numeral V

* __When__ not equal to XV

* __Then__ is True

## a roman numeral is compared against null

* __Given__ the roman numeral V

* __When__ not equal to {NULL}

* __Then__ is True

## null is compared against a roman numeral

* __Given__ the roman numeral {NULL}

* __When__ not equal to V

* __Then__ is True

## null is compared against null

* __Given__ the roman numeral {NULL}

* __When__ not equal to {NULL}

* __Then__ is False