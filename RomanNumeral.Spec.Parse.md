# parse zero roman numeral


__In order to__ obtain the valid roman numeral from a string

__As a__ library user

__I want__ parse strings that contain lower figures to the right of bigger figures.

## six

* __Given__ the input VI

* __When__ the input is parsed

* __Then__ the numeral 6 is obtained

## 1661

* __Given__ the input MDCLXI

* __When__ the input is parsed

* __Then__ the numeral 1661 is obtained




# parse no string as roman numeral


__In order to__ not be surprised with unexpected results

__As a__ library user

__I want__ unparseable strings to throw.

## null

* __Given__ the input {NULL}

* __When__ the input is parsing

* __Then__ an exception is thrown

## empty

* __Given__ the input ""

* __When__ the input is parsing

* __Then__ an exception is thrown

## only spaces

* __Given__ the input " "

* __When__ the input is parsing

* __Then__ an exception is thrown




# parse zero roman numeral


__In order to__ obtain the valid roman numeral from a string

__As a__ library user

__I want__ parse strings that numbers increase from left to right.

## ninteen

* __Given__ the input XIX

* __When__ the input is parsed

* __Then__ the numeral 19 is obtained

## wrong 899

* __Given__ the input XIM

* __When__ the input is parsing

* __Then__ an exception is thrown

## wrong 3

* __Given__ the input IIV

* __When__ the input is parsing

* __Then__ an exception is thrown




# parse zero roman numeral


__In order to__ prevent invalid roman numeral to be parsed

__As a__ library user

__I want__ unparseable strings to throw.

## too many V

* __Given__ the input VIV

* __When__ the input is parsing

* __Then__ an exception is thrown

## too many L

* __Given__ the input LXL

* __When__ the input is parsing

* __Then__ an exception is thrown

## too many D

* __Given__ the input DDII

* __When__ the input is parsing

* __Then__ an exception is thrown




# parse zero roman numeral


__In order to__ prevent invalid roman numeral to be parsed

__As a__ library user

__I want__ unparseable strings to throw.

## too many I

* __Given__ the input IIII

* __When__ the input is parsing

* __Then__ an exception is thrown

## too many X

* __Given__ the input XXXX

* __When__ the input is parsing

* __Then__ an exception is thrown

## too many C

* __Given__ the input CCCC

* __When__ the input is parsing

* __Then__ an exception is thrown

## too many M

* __Given__ the input MMMM

* __When__ the input is parsing

* __Then__ an exception is thrown

## interleaved offenders

* __Given__ the input CCCXXXXV

* __When__ the input is parsing

* __Then__ an exception is thrown




# parse zero roman numeral


__In order to__ obtain the valid roman numeral from a string

__As a__ library user

__I want__ parse strings that numbers increase from left to right.

## 1928

* __Given__ the input MCMXXVIII

* __When__ the input is parsed

* __Then__ the numeral 1928 is obtained

## 2009

* __Given__ the input MMIX

* __When__ the input is parsed

* __Then__ the numeral 2009 is obtained

## 1990

* __Given__ the input MCMXC

* __When__ the input is parsed

* __Then__ the numeral 1990 is obtained

## 1666

* __Given__ the input MDCLXVI

* __When__ the input is parsed

* __Then__ the numeral 1666 is obtained




# parse zero roman numeral


__In order to__ obtain the valid roman numeral from a string

__As a__ library user

__I want__ parse strings that contain lower figures to the left of bigger figures.

## four

* __Given__ the input IV

* __When__ the input is parsed

* __Then__ the numeral 4 is obtained

## nine

* __Given__ the input IX

* __When__ the input is parsed

* __Then__ the numeral 9 is obtained

## ninety-nine

* __Given__ the input XCIX

* __When__ the input is parsed

* __Then__ the numeral 99 is obtained

## substract once

* __Given__ the input MCMD

* __When__ the input is parsing

* __Then__ an exception is thrown

## substract once

* __Given__ the input CMC

* __When__ the input is parsing

* __Then__ an exception is thrown




# parse zero roman numeral


__In order to__ obtain the zero roman numeral from a string

__As a__ library user

__I want__ parse the zero string.

## uppercase zero

* __Given__ the input N

* __When__ the input is parsed

* __Then__ the numeral N is obtained

## lowercase zero

* __Given__ the input n

* __When__ the input is parsed

* __Then__ the numeral N is obtained

## zero repeated

* __Given__ the input NN

* __When__ the input is parsing

* __Then__ an exception is thrown