## Story: explicit casting
 **As a library user**  
 **I want to be able to explicitely cast a roman numeral**  
 **So that I can get information about the numeral**  

### number of a numeral
  Given the roman numeral N  
  When is casted to number  
  Then the number is 0  

Tags: `RomanNumeral`, `Castings`, `to number`
### number of a numeral
  Given the roman numeral XI  
  When is casted to number  
  Then the number is 11  

Tags: `RomanNumeral`, `Castings`, `to number`
### number of null
  Given the roman numeral &#39;null&#39;  
  When is casted to number  
  Then throws argument exception  

Tags: `RomanNumeral`, `Castings`, `to number`
### string of a numeral
  Given the roman numeral N  
  When is casted to string  
  Then theStringIs  N  

Tags: `RomanNumeral`, `Castings`, `to number`
### string of a numeral
  Given the roman numeral XI  
  When is casted to string  
  Then theStringIs  XI  

Tags: `RomanNumeral`, `Castings`, `to number`
### string of null
  Given the roman numeral &#39;null&#39;  
  When is casted to string  
  Then theStringIs  &#39;null&#39;  

Tags: `RomanNumeral`, `Castings`, `to number`
