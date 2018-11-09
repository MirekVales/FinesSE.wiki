### Soap_CheckSensitiveInformationDisclosure _response id_
Checks that a response does not contain a sensitive data (like a server technology) and framing is disabled

### Soap_DurationLessThan _max duration_, _response id_
Checks that a response was returned in an allocated time. Max duration is specified in a timestamp format (e.g. 00:00:05 means 5 seconds)

### Soap_ResponseContains _needle_, _response id_
Checks that a response contains a given string

### Soap_ResponseNotContains _needle_, _response id_
Checks that a response does not contain a given string

### Soap_ResponseIsSuccess _response id_
Checks that a server responded with a status code 200 OK

### Soap_StatusCodeEquals _code_, _response id_
Check that a server responded with a given status code (e.g. 200)

### Soap_XPathElementExists _xpathExpression_, _response id_
Checks that a response contains an element located by a given xpath expression

### XPathElementValueEquals _xpathExpression_, _expected value_, _response id_
Checks that a response contains an element located by a given xpath expression and having an expected value