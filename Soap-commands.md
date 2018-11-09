### Soap_AddHeader _name_, _value_
Configures a header to send when invoking a SOAP service

### Soap_GetMessage _envelope id_, _message id_
Returns a full SOAP message constructed using a given envelope and payload

### Soap_GetResponse _response id_
Returns a full response

### Soap_GetResponseDuration _response id_
Returns a response duration

### Soap_GetResponseSize _response id_
Returns a total response size in bytes

### Soap_GetResponseStatusCode _response id_
Returns a response code

### Soap_Send _url_, _soap action_, _envelope id_, _message id_
Constructs a SOAP message and invokes an action at an endpoint at given url

### Soap_SetCredentials _username_, _password_, _domain_
Configures credentials to use when sending a SOAP request

### Soap_SetEncoding _encoding_
Configures an encoding to use

### Soap_SetEnvelope _envelope XML_, _envelope id_
Defines an envelope with a given id and a given XML content (an expression ${=content} is used to specify a place where a message is placed when constructin a complete SOAP message)

### Soap_SetMessage _message XML_, _message id_
Defines a message with a given id and a given XML content

### Soap_SetUserAgent _user agent string_
Configures a chosen user agent string to use