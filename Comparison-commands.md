Following commands allow to make assertions on numeric values. Their output may be written automatically into a test report. 

### Contains _needle_, _haystack_
Asserts a string (needle) is a part of a string (haystack)

### NotContains _needle_, _haystack_
Asserts a string (needle) is not a part of a string (haystack)

### Equals _value1_, _value2_
Asserts both values are equal

### NotEquals _value1_, _value2_
Asserts both values are not equal

### GreaterThan _value1_, _value2_
Asserts the value 1 is greater than the value 2

### GreaterThanOrEqual _value1_, _value2_
Asserts the value 1 is greater than or equal the value 2

### RegexMatches _pattern_, _text_
Asserts a text matches a Regex pattern

### SmallerThan _value1_, _value2_
Asserts the value 1 is smaller than the value 2

### SmallerThanOrEqual _value1_, _value2_
Asserts the value 1 is smaller than or equal the value 2

### XPathElementValueEquals _xml_, _XPath_, _value_
Asserts the value is equal to a value of element located by an XPath in an xml  

### XPathElementValueNotEquals _xml_, _XPath_, _value_
Asserts the value is not equal to a value of element located by an XPath in an xml  