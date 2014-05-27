





# compare to roman figure


__In order to__ say that a figure is greater or lower than another figure

__As a__ library user

__I want__ compare a roman figure against another roman figure

## one figure is greater than another

* __Given__ the roman figure V

* __When__ compared to I

* __Then__ the result is greater than zero

## one figure is less than another

* __Given__ the roman figure I

* __When__ compared to X

* __Then__ the result is less than zero

## one figure is equal to another

* __Given__ the roman figure X

* __When__ compared to X

* __Then__ the result is zero

## one figure is compared to NULL

* __Given__ the roman figure X

* __When__ compared to {NULL}

* __Then__ the result is greater than zero




# greater than or equal to roman figure


__In order to__ say that a figure is greater than or equal to another figure

__As a__ library user

__I want__ apply a greater than or equal operator against another roman figure

## one figure is greater than another

* __Given__ the roman figure V

* __When__ >= is evaluated against I

* __Then__ is True

## one figure is less than another

* __Given__ the roman figure I

* __When__ >= is evaluated against X

* __Then__ is False

## one figure is equal to another

* __Given__ the roman figure X

* __When__ >= is evaluated against X

* __Then__ is True

## one figure is compared to NULL

* __Given__ the roman figure N

* __When__ >= is evaluated against {NULL}

* __Then__ is True

## NULL is compared to a figure

* __Given__ the roman figure {NULL}

* __When__ >= is evaluated against N

* __Then__ is False




# greater than roman figure


__In order to__ say that a figure is greater than another figure

__As a__ library user

__I want__ apply a greater than operator against another roman figure

## one figure is greater than another

* __Given__ the roman figure V

* __When__ > is evaluated against I

* __Then__ is True

## one figure is less than another

* __Given__ the roman figure I

* __When__ > is evaluated against X

* __Then__ is False

## one figure is equal to another

* __Given__ the roman figure X

* __When__ > is evaluated against X

* __Then__ is False

## one figure is compared to NULL

* __Given__ the roman figure N

* __When__ > is evaluated against {NULL}

* __Then__ is True

## NULL is compared to a figure

* __Given__ the roman figure {NULL}

* __When__ > is evaluated against N

* __Then__ is False




# less than or equal to roman figure


__In order to__ say that a figure is less than or equal to another figure

__As a__ library user

__I want__ apply a less than or equal operator against another roman figure

## one figure is greater than another

* __Given__ the roman figure V

* __When__ <= is evaluated against I

* __Then__ is False

## one figure is less than another

* __Given__ the roman figure I

* __When__ <= is evaluated against X

* __Then__ is True

## one figure is equal to another

* __Given__ the roman figure X

* __When__ <= is evaluated against X

* __Then__ is True

## one figure is compared to NULL

* __Given__ the roman figure N

* __When__ <= is evaluated against {NULL}

* __Then__ is False

## NULL is compared to a figure

* __Given__ the roman figure {NULL}

* __When__ <= is evaluated against N

* __Then__ is True




# less than roman figure


__In order to__ say that a figure is less than another figure

__As a__ library user

__I want__ apply a less than operator against another roman figure

## one figure is greater than another

* __Given__ the roman figure V

* __When__ < is evaluated against I

* __Then__ is False

## one figure is greater than another

* __Given__ the roman figure V

* __When__ < is evaluated against I

* __Then__ is False

## one figure is less than another

* __Given__ the roman figure I

* __When__ < is evaluated against X

* __Then__ is True

## one figure is equal to another

* __Given__ the roman figure X

* __When__ < is evaluated against X

* __Then__ is False

## one figure is compared to NULL

* __Given__ the roman figure N

* __When__ < is evaluated against {NULL}

* __Then__ is False

## NULL is compared to a figure

* __Given__ the roman figure {NULL}

* __When__ < is evaluated against N

* __Then__ is True






