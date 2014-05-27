





# equality to roman figure


__In order to__ say that a figure is equal to another figure

__As a__ library user

__I want__ to use the equality operator against a roman figure

## a roman figure is compared against the same roman figure

* __Given__ the roman figure V

* __When__ equal to V

* __Then__ is True

## a roman figure is compared against not the same roman figure

* __Given__ the roman figure V

* __When__ equal to X

* __Then__ is False

## a roman figure is compared against null

* __Given__ the roman figure V

* __When__ equal to {NULL}

* __Then__ is False

## null is compared against a roman figure

* __Given__ the roman figure {NULL}

* __When__ equal to X

* __Then__ is False

## null is compared against null

* __Given__ the roman figure {NULL}

* __When__ equal to {NULL}

* __Then__ is True




# equatable to roman figure


__In order to__ say that a figure is equal to another figure

__As a__ library user

__I want__ to use IEquatable<RomanFigure> methods against a roman figure

## a roman figure is compared against the same roman figure

* __Given__ the roman figure V

* __When__ compared to V

* __Then__ is True

## a roman figure is compared against not the same roman figure

* __Given__ the roman figure V

* __When__ compared to X

* __Then__ is False

## a roman figure is compared against null

* __Given__ the roman figure V

* __When__ compared to {NULL}

* __Then__ is False




# non generic equaks


__In order to__ say that an object is equal to a roman figure

__As a__ library user

__I want__ to use .Equals() against an object

## a roman figure is compared against a boxed char with the same value

* __Given__ the roman figure V

* __When__ compared to V

* __Then__ is False

## a roman figure is compared against a boxed char with a different value

* __Given__ the roman figure V

* __When__ compared to X

* __Then__ is False

## a roman figure is compared against a boxed number with the same value

* __Given__ the roman figure V

* __When__ compared to 5

* __Then__ is False

## a roman figure is compared against a boxed number with a different value

* __Given__ the roman figure V

* __When__ compared to 10

* __Then__ is False

## a roman figure is compared against the same objectified figure

* __Given__ the roman figure V

* __When__ compared to V

* __Then__ is True

## a roman figure is compared against another objectified figure

* __Given__ the roman figure V

* __When__ compared to X

* __Then__ is False

## a roman figure is compared against null

* __Given__ the roman figure V

* __When__ compared to {NULL}

* __Then__ is False

## a roman figure is compared against a boxed lowercase char with the same value

* __Given__ the roman figure V

* __When__ compared to v

* __Then__ is False

## a roman figure is compared against a boxed int with the same value

* __Given__ the roman figure V

* __When__ compared to 5

* __Then__ is False




# inequality to roman figure


__In order to__ say that a figure is not equal to another figure

__As a__ library user

__I want__ to use the inequality operator against a roman figure

## a roman figure is compared against the same roman figure

* __Given__ the roman figure V

* __When__ not equal to V

* __Then__ is False

## a roman figure is compared against not the same roman figure

* __Given__ the roman figure V

* __When__ not equal to X

* __Then__ is True

## a roman figure is compared against null

* __Given__ the roman figure V

* __When__ not equal to {NULL}

* __Then__ is True

## null is compared against a roman figure

* __Given__ the roman figure {NULL}

* __When__ not equal to X

* __Then__ is True

## null is compared against null

* __Given__ the roman figure {NULL}

* __When__ not equal to {NULL}

* __Then__ is False






