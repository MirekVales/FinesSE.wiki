### Do _javascript code_
Runs a custom javascript code 

### If _javascript condition_
Begins an if block. Further commands are executed only if the javascript condition is true. Otherwise all following commands return an empty value 

### Endif
Marks an end of if block 

### Run _path to executable_, _arguments_
Starts a process with specified arguments. Waits till the end of process and returns the output

### Import _path to javascript file_
Executes a specified javascript file. This allows (besides other purposes) to define a bunch of variables in an extra file. Variables may be used later on with the interpolation expression (e.g. #{variableName}) 