# arithmetic addition


__In order to__ calculate the value of adding one roman numeral to another roman numeral

__As a__ library user

__I want__ to use an instance method on a roman numeral

## bounded operation

* __Given__ the roman numeral XX

* __When__ plus XI

* __Then__ the result is XXXI

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral MMMCMXCIX

* __When__ plus I

* __Then__ the result overflows

## adding NULL

* __Given__ the roman numeral XIII

* __When__ plus {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.RomanNumeral]




# arithmetic addition


__In order to__ calculate the value of adding one roman numeral to another roman numeral

__As a__ library user

__I want__ to use an operator

## bounded operation

* __Given__ the roman numeral XX

* __When__ added XI

* __Then__ the result is XXXI

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral MMMCMXCIX

* __When__ added I

* __Then__ the result overflows

## adding NULL to not NULL

* __Given__ the roman numeral XIII

* __When__ added {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]

## adding not NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ added XIII

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]

## adding NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ added {NULL}

* __Then__ the result is {NULL}




# arithmetic addition


__In order to__ calculate the value of adding a roman figure to a roman numeral

__As a__ library user

__I want__ to use an instance method on a roman numeral

## bounded operation

* __Given__ the roman numeral XX

* __When__ plus V

* __Then__ the result is XXV

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral MMMCMXCIX

* __When__ plus I

* __Then__ the result overflows

## adding NULL

* __Given__ the roman numeral XIII

* __When__ plus {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.RomanNumeral]




# arithmetic addition


__In order to__ calculate the value of adding a roman figure to a roman numeral

__As a__ library user

__I want__ to use an operator

## bounded operation

* __Given__ the roman numeral XX

* __When__ added V

* __Then__ the result is XXV

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral MMMCMXCIX

* __When__ added I

* __Then__ the result overflows

## adding NULL to not NULL

* __Given__ the roman numeral XIII

* __When__ added {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.RomanNumeral]

## adding not NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ added V

* __Then__ the result is V

## adding NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ added {NULL}

* __Then__ the result is {NULL}




# arithmetic addition


__In order to__ calculate the value of substracting a roman figure from a roman numeral

__As a__ library user

__I want__ to use an instance method on a roman numeral

## bounded operation

* __Given__ the roman numeral XX

* __When__ minus V

* __Then__ the result is XV

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral N

* __When__ minus I

* __Then__ the result overflows

## substracting NULL

* __Given__ the roman numeral XIII

* __When__ minus {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]




# arithmetic addition


__In order to__ calculate the value of substracting a roman figure from a roman numeral

__As a__ library user

__I want__ to use an operator

## bounded operation

* __Given__ the roman numeral XX

* __When__ substracted V

* __Then__ the result is XV

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral N

* __When__ substracted I

* __Then__ the result overflows

## substracting NULL from not NULL

* __Given__ the roman numeral XIII

* __When__ substracted {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]

## substracting not NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ substracted V

* __Then__ the result is V

## substracting NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ substracted {NULL}

* __Then__ the result is {NULL}




# arithmetic substraction


__In order to__ calculate the value of substracting one roman numeral from another roman numeral

__As a__ library user

__I want__ to use an instance method on a roman numeral

## bounded operation

* __Given__ the roman numeral XX

* __When__ minus XI

* __Then__ the result is IX

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral N

* __When__ minus I

* __Then__ the result overflows

## substracting NULL

* __Given__ the roman numeral XIII

* __When__ minus {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.RomanNumeral]




# arithmetic substraction


__In order to__ calculate the value of substracting one roman numeral from another roman numeral

__As a__ library user

__I want__ to use an operator

## bounded operation

* __Given__ the roman numeral XX

* __When__ substracted XI

* __Then__ the result is IX

	* __And__ is not destructive

## overflowing operation

* __Given__ the roman numeral N

* __When__ substracted I

* __Then__ the result overflows

## substracting NULL to not NULL

* __Given__ the roman numeral XIII

* __When__ substracted {NULL}

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]

## substracting not NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ substracted XIII

* __Then__ the result is the same as System.Func`1[SharpRomans.IValuable]

## substracting NULL to NULL

* __Given__ the roman numeral {NULL}

* __When__ substracted {NULL}

* __Then__ the result is {NULL}