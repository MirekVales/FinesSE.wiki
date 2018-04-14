Following commands allow to integrate FinesSE with test suites defined in SoapUI. Test results are automatically appended to the test report that may be enabled optionally. 

### GetSoapUICaseResponse _a suite name_, _a case name_
Returns a received xml result for an executed case from a suite. The execution must be run before, otherwise the result is not found  

### GetSoapUICaseRequest _a suite name_, _a case name_
Returns a request xml for a case from a suite. The execution must be run before, otherwise the request is not found  

### RunSoapUISuite _a path to SoapUI project file_, _a suite name_
Executes a SoapUI test suite

### VerifySoapUISuite _a path to SoapUI project file_, _a suite name_
Executes a SoapUI test suite, also throws an exception if some of test cases fails