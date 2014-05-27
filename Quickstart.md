# Roman Numerals

`RomanNumeral` is, probably, what is going to be used most of the time.

### From arabic to roman numeral

``` C#
var thirty = new RomanNumeral(30);
ReadOnlyCollection<RomanFigure> xxx = thirty.Figures;
string XXX = thirty.ToString();
```

### Getting an instance from a shortcut

``` C#
RomanNumeral zero = RomanNumeral.Zero;
```

### Parsing a roman representation

``` C#
RomanNumeral nineteenTwentyEight = RomanNumeral.Parse("MCMXXVIII");
bool _true = RomanNumeral.TryParse("MCMXXVIII", out nineteenTwentyEight);
ushort _1928 = nineteenTwentyEight.Value;
```

### Comparisons

``` C#
int lessThanZero = thirty.CompareTo(nineteenTwentyEight);
_true = thirty < nineteenTwentyEight;
_true = nineteenTwentyEight >= thirty;

bool _false = nineteenTwentyEight.Equals(thirty);
_false = thirty == nineteenTwentyEight;
```

### Castings

``` C#
_1928 = (ushort) nineteenTwentyEight;
XXX = (string) thirty;
```

### Conversions

``` C#
_1928 = Convert.ToUInt16(nineteenTwentyEight);
XXX = Convert.ToString(thirty);
```

### Arithmetic operations

``` C#
RomanNumeral sixty = thirty.Plus(thirty);
thirty = sixty.Minus(thirty);

sixty = thirty + thirty;
thirty = sixty - thirty;
```

# Roman Figures

`RomanFigure` might not be the most used type for _SharpRomans_, but it is a pretty complete numeric type.

### Getting an instance from a shortcut

``` C#
RomanFigure fromAccesor = RomanFigure.L;
```

### Parsing and converting instances

``` C#
// parse a char
RomanFigure ten = RomanFigure.Parse('X');
bool _true = RomanFigure.TryParse('X', out ten);
			
// parse a string
RomanFigure five = RomanFigure.Parse("V");
_true = RomanFigure.TryParse("V", out five);

// convert a number
var one = RomanFigure.Convert(1);
RomanFigure.TryConvert(1, out one);
```

### Getting information

``` C#
ushort _5 = five.Value;
char V = five.Literal;
string quinque = five.Name;
```

### Comparisons

``` C#
int lessThanZero = five.CompareTo(ten);
_true = five < ten;
_true = five >= one;

bool _false = five.Equals(ten);
_false = ten == five;
```

### Castings

``` C#
_5 = (ushort) five;
V = (char) five;		
```

### Conversions

``` C#
_5 = Convert.ToUInt16(five);
V = Convert.ToChar(five); 
```