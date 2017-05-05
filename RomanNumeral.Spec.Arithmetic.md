## Story: try parse a string
 **As a library user**  
 **I want use methods and operands on roman numeral instances**  
 **So that I can perform simple arithmetic operations**  

### adding not NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When added  V  
  Then the result is V  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding not NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When added  XIII  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL
  Given the roman numeral XIII  
  When plus &#39;null&#39;  
  Then the result is the same as XIII  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL
  Given the roman numeral XIII  
  When plus &#39;null&#39;  
  Then the result is the same as XIII  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL to not NULL
  Given the roman numeral XIII  
  When added  &#39;null&#39;  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL to not NULL
  Given the roman numeral XIII  
  When added  &#39;null&#39;  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When added  &#39;null&#39;  
  Then the result is &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### adding NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When added  &#39;null&#39;  
  Then the result is &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When added  V  
  Then the result is XXV  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When added  XI  
  Then the result is XXXI  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When substracted XI  
  Then the result is IX  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When substracted V  
  Then the result is XV  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When plus XI  
  Then the result is XXXI  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When minus V  
  Then the result is XV  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When plus V  
  Then the result is XXV  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### bounded operation
  Given the roman numeral XX  
  When minus XI  
  Then the result is IX  
  And is not destructive  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral MMMCMXCIX  
  When added  I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral MMMCMXCIX  
  When added  I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral N  
  When substracted I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral N  
  When substracted I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral MMMCMXCIX  
  When plus I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral N  
  When minus I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral MMMCMXCIX  
  When plus I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### overflowing operation
  Given the roman numeral N  
  When minus I  
  Then the result overflows  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting not NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When substracted XIII  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting not NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When substracted V  
  Then the result is V  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL
  Given the roman numeral XIII  
  When minus &#39;null&#39;  
  Then the result is the same as XIII  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL
  Given the roman numeral XIII  
  When minus &#39;null&#39;  
  Then the result is the same as XIII  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL from not NULL
  Given the roman numeral XIII  
  When substracted &#39;null&#39;  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL to not NULL
  Given the roman numeral XIII  
  When substracted &#39;null&#39;  
  Then the result is the same as &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When substracted &#39;null&#39;  
  Then the result is &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
### substracting NULL to NULL
  Given the roman numeral &#39;null&#39;  
  When substracted &#39;null&#39;  
  Then the result is &#39;null&#39;  

Tags: `RomanNumeral`, `Arithmetic`, `Addition`, `add figure`
