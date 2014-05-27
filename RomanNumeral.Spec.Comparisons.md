# compare to roman numeral


__In order to__ say that a roman numeral is greater or lower than another roman numeral

__As a__ library user

__I want__ compare a roman numeral against another roman numeral

## one numeral is greater than another

* __Given__ the roman numeral V

* __When__ compared to I

* __Then__ is greater than zero

## one numeral is less than another

* __Given__ the roman numeral I

* __When__ compared to X

* __Then__ is less than zero

## one numeral is equal to another

* __Given__ the roman numeral X

* __When__ compared to X

* __Then__ is zero

## one figure is compared to NULL

* __Given__ the roman numeral N

* __When__ compared to {NULL}

* __Then__ is greater than zero




# greater than or equal to roman numeral


__In order to__ say that a numeral is greater than or equal to another numeral

__As a__ library user

__I want__ apply a greater than or equal operator against another roman numeral

## one numeral is greater than another

* __Given__ the roman numeral V

* __When__ >= is evaluated against I

* __Then__ is True

## one numeral is less than another

* __Given__ the roman numeral I

* __When__ >= is evaluated against XI

* __Then__ is False

## one numeral is equal to another

* __Given__ the roman numeral XI

* __When__ >= is evaluated against XI

* __Then__ is True

## one numeral is compared to NULL

* __Given__ the roman numeral N

* __When__ > is evaluated against {NULL}

* __Then__ is True

## NULL is compared to a numeral

* __Given__ the roman numeral {NULL}

* __When__ >= is evaluated against N

* __Then__ is False




# greater than roman numeral


__In order to__ say that a numeral is greater than another numeral

__As a__ library user

__I want__ apply a greater than operator against another roman numeral

## one numeral is greater than another

* __Given__ the roman numeral V

* __When__ > is evaluated against I

* __Then__ is True

## one numeral is less than another

* __Given__ the roman numeral N

* __When__ > is evaluated against I

* __Then__ is False

## one numeral is equal to another

* __Given__ the roman numeral X

* __When__ > is evaluated against X

* __Then__ is False

## one numeral is compared to NULL

* __Given__ the roman numeral N

* __When__ > is evaluated against {NULL}

* __Then__ is True

## NULL is compared to a numeral

* __Given__ the roman numeral {NULL}

* __When__ > is evaluated against N

* __Then__ is False




# Lless than or equal to roman numeral


__In order to__ say that a numeral is less than or equal to another numeral

__As a__ library user

__I want__ apply a less than or equal operator against another roman numeral

## one numeral is greater than another

* __Given__ the roman numeral V

* __When__ <= is evaluated against I

* __Then__ is False

## one numeral is less than another

* __Given__ the roman numeral I

* __When__ <= is evaluated against X

* __Then__ is True

## one numeral is equal to another

* __Given__ the roman numeral X

* __When__ <= is evaluated against X

* __Then__ is True

## one numeral is compared to NULL

* __Given__ the roman numeral N

* __When__ <= is evaluated against {NULL}

* __Then__ is False

## NULL is compared to a numeral

* __Given__ the roman numeral {NULL}

* __When__ <= is evaluated against N

* __Then__ is True




# less than roman numeral


__In order to__ say that a numeral is less than another numeral

__As a__ library user

__I want__ apply a less than operator against another roman numeral

## one numeral is greater than another

* __Given__ the roman numeral V

* __When__ < is evaluated against I

* __Then__ is False

## one numeral is less than another

* __Given__ the roman numeral I

* __When__ < is evaluated against X

* __Then__ is True

## one numeral is equal to another

* __Given__ the roman numeral X

* __When__ < is evaluated against X

* __Then__ is False

## one numeral is compared to NULL

* __Given__ the roman numeral N

* __When__ < is evaluated against {NULL}

* __Then__ is False

## NULL is compared to a numeral

* __Given__ the roman numeral {NULL}

* __When__ < is evaluated against N

* __Then__ is True