





# ChangeType


__In order to__ convert a roman figure to a clr type whenever possible

__As a__ library user

__I want__ Convert() to a roman figure

## supported type

* __Given__ the roman figure M

* __When__ converted to System.Int64

* __Then__ is 1000

## overflowing type

* __Given__ the roman figure M

* __When__ converted to System.Byte

* __Then__ overflows

## unsupported type

* __Given__ the roman figure M

* __When__ converted to System.TimeSpan

* __Then__ cannot cast

## unsupported type

* __Given__ the roman figure M

* __When__ converted to System.Exception

* __Then__ cannot cast

## itself

* __Given__ the roman figure M

* __When__ converted to SharpRomans.RomanFigure

* __Then__ is M




# convert to Boolean


__In order to__ convert a roman figure to boolean

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Boolean

* __Then__ is False

## one

* __Given__ the roman figure I

* __When__ converted to System.Boolean

* __Then__ is True

## more than one

* __Given__ the roman figure D

* __When__ converted to System.Boolean

* __Then__ is True

## max

* __Given__ the roman figure M

* __When__ converted to System.Boolean

* __Then__ is True




# convert to Byte


__In order to__ convert a roman figure to a byte whenever possible

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Byte

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Byte

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Byte

* __Then__ overflows




# convert to Char


__In order to__ convert a roman figure to a char

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Char

* __Then__ is N

## more than one

* __Given__ the roman figure D

* __When__ converted to System.Char

* __Then__ is D

## max

* __Given__ the roman figure M

* __When__ converted to System.Char

* __Then__ is M




# convert to DateTime


__In order to__ convert a roman figure to date-time whenever possible

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.DateTime

* __Then__ cannot cast

## less than max

* __Given__ the roman figure C

* __When__ converted to System.DateTime

* __Then__ cannot cast

## max

* __Given__ the roman figure M

* __When__ converted to System.DateTime

* __Then__ cannot cast




# convert to Decimal


__In order to__ convert a roman figure to a decimal

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Decimal

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Decimal

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Decimal

* __Then__ is 1000




# convert to Double


__In order to__ convert a roman figure to a double

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Double

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Double

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Double

* __Then__ is 1000




# convert to Float


__In order to__ convert a roman figure to a float

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Single

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Single

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Single

* __Then__ is 1000




# convert to Int


__In order to__ convert a roman figure to an int

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Int32

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Int32

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Int32

* __Then__ is 1000




# convert to Long


__In order to__ convert a roman figure to a long

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Int64

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Int64

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Int64

* __Then__ is 1000




# convert to SByte


__In order to__ convert a roman figure to a signed byte

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.SByte

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.SByte

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.SByte

* __Then__ overflows




# convert to short


__In order to__ convert a roman figure to a short

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.Int16

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.Int16

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.Int16

* __Then__ is 1000




# convert to String


__In order to__ convert a roman figure to a string

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.String

* __Then__ is N

## more than one

* __Given__ the roman figure D

* __When__ converted to System.String

* __Then__ is D

## max

* __Given__ the roman figure M

* __When__ converted to System.String

* __Then__ is M




# convert to UInt


__In order to__ convert a roman figure to an unsigned int

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.UInt32

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.UInt32

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.UInt32

* __Then__ is 1000




# convert to ULong


__In order to__ convert a roman figure to an unsigned long

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.UInt64

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.UInt64

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.UInt64

* __Then__ is 1000




# convert to UShort


__In order to__ convert a roman figure to an unsigned short

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman figure N

* __When__ converted to System.UInt16

* __Then__ is 0

## less than max

* __Given__ the roman figure C

* __When__ converted to System.UInt16

* __Then__ is 100

## max

* __Given__ the roman figure M

* __When__ converted to System.UInt16

* __Then__ is 1000






