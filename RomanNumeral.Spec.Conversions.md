# change type


__In order to__ convert a roman numeral to a clr type whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## supported type

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Int64

* __Then__ is 3999

## overflowing type

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Byte

* __Then__ overflows

## unsupported type

* __Given__ the roman numeral N

* __When__ converted to System.TimeSpan

* __Then__ cannot cast

## unsupported type

* __Given__ the roman numeral N

* __When__ converted to System.Exception

* __Then__ cannot cast

## itself

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to SharpRomans.RomanNumeral

* __Then__ is MMMCMXCIX




# convert to Boolean


__In order to__ convert a roman numeral to boolean whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Boolean

* __Then__ is False

## one

* __Given__ the roman numeral I

* __When__ converted to System.Boolean

* __Then__ is True

## more than one

* __Given__ the roman numeral LI

* __When__ converted to System.Boolean

* __Then__ is True

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Boolean

* __Then__ is True




# convert to Byte


__In order to__ convert a roman numeral to a byte whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Byte

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Byte

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Byte

* __Then__ overflows




# convert to Char


__In order to__ convert a roman numeral to a char whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Char

* __Then__ is N

## single figure

* __Given__ the roman numeral D

* __When__ converted to System.Char

* __Then__ is D

## multiple figure

* __Given__ the roman numeral XI

* __When__ converted to System.Char

* __Then__ throws exception




# convert to DateTime


__In order to__ convert a roman numeral to date-time whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.DateTime

* __Then__ cannot cast

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.DateTime

* __Then__ cannot cast

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.DateTime

* __Then__ cannot cast




# convert to Decimal


__In order to__ convert a roman numeral to a decimal whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Decimal

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Decimal

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Decimal

* __Then__ is 3999




# convert to Double


__In order to__ convert a roman numeral to a double whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Double

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Double

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Double

* __Then__ is 3999




# convert to Float


__In order to__ convert a roman numeral to a float whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Single

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Single

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Single

* __Then__ is 3999




# convert to Int


__In order to__ convert a roman numeral to an int whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Int32

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Int32

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Int32

* __Then__ is 3999




# convert to Long


__In order to__ convert a roman numeral to a long whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Int64

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Int64

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Int64

* __Then__ is 3999




# convert to SByte


__In order to__ convert a roman numeral to a signed byte whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.SByte

* __Then__ is 0

## less than max

* __Given__ the roman numeral CI

* __When__ converted to System.SByte

* __Then__ is 101

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.SByte

* __Then__ overflows




# convert to short


__In order to__ convert a roman numeral to a short whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.Int16

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.Int16

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.Int16

* __Then__ is 3999




# convert to Char


__In order to__ convert a roman figure to a string

__As a__ library user

__I want__ Convert() to a roman figure

## zero

* __Given__ the roman numeral N

* __When__ converted to System.String

* __Then__ is N

## single figure

* __Given__ the roman numeral D

* __When__ converted to System.String

* __Then__ is D

## multiple figure

* __Given__ the roman numeral XI

* __When__ converted to System.String

* __Then__ is XI




# convert to UInt


__In order to__ convert a roman numeral to an unsigned int whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.UInt32

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.UInt32

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.UInt32

* __Then__ is 3999




# convert to ULong


__In order to__ convert a roman numeral to an unsigned long whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.UInt64

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.UInt64

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.UInt64

* __Then__ is 3999




# convert to UShort


__In order to__ convert a roman numeral to an unsigned short whenever possible

__As a__ library user

__I want__ Convert() to a roman numeral

## zero

* __Given__ the roman numeral N

* __When__ converted to System.UInt16

* __Then__ is 0

## less than max

* __Given__ the roman numeral C

* __When__ converted to System.UInt16

* __Then__ is 100

## max

* __Given__ the roman numeral MMMCMXCIX

* __When__ converted to System.UInt16

* __Then__ is 3999






